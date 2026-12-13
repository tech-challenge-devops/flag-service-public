# flag-service (Python)

Este é o serviço de CRUD (Create, Read, Update, Delete) do projeto ToggleMaster. Ele é responsável por gerenciar as *definições* das feature flags.

**IMPORTANTE:** Este serviço é protegido e depende que o `auth-service` esteja rodando. Todas as requisições (exceto `/health`) exigem um header `Authorization: Bearer <sua-chave-api>`.

## 📦 Pré-requisitos (Local)

* [Python](https://www.python.org/) (versão 3.9 ou superior)
* [PostgreSQL](https://www.postgresql.org/download/) (rodando localmente ou em um contêiner Docker)
* O `auth-service` deve estar rodando (localmente na porta `8001`).

## 🚀 Rodando Localmente

1.  **Clone o repositório** e entre na pasta `flag-service`.

2.  **Prepare o Banco de Dados:**
    * Crie um banco de dados no seu PostgreSQL (ex: `flags_db`).
    * Execute o script `db/init.sql` para criar a tabela `flags`:
        ```bash
        psql -U seu_usuario -d flags_db -f db/init.sql
        ```

3.  **Configure as Variáveis de Ambiente:**
    Crie um arquivo chamado `.env` na raiz desta pasta (`flag-service/`) com o seguinte conteúdo:
    ```.env
    # String de conexão do seu banco de dados PostgreSQL
    DATABASE_URL="postgres://SEU_USUARIO:SUA_SENHA@localhost:5432/flags_db"
    
    # Porta que este serviço (flag-service) irá rodar
    PORT="8002"
    
    # URL do auth-service (que deve estar rodando na porta 8001)
    AUTH_SERVICE_URL="http://localhost:8001"
    ```

4.  **Instale as Dependências:**
    ```bash
    pip install -r requirements.txt
    ```

5.  **Inicie o Serviço:**
    ```bash
    gunicorn --bind 0.0.0.0:8002 app:app
    ```
    O servidor estará rodando em `http://localhost:8002`.

## 🧪 Testando os Endpoints

**Primeiro, você precisa de uma chave de API válida!**

1.  Vá até o terminal do `auth-service` (que deve estar rodando) e crie uma chave:
    ```bash
    curl -X POST http://localhost:8001/admin/keys \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer admin-secreto-123" \
    -d '{"name": "admin-para-flag-service"}'
    ```
2.  Copie a chave retornada (ex: `tm_key_...`). Vamos chamá-la de `SUA_CHAVE_API` no resto dos exemplos.

---

**Agora, teste o `flag-service`:**

**1. Verifique a Saúde (Health Check):**
```bash
curl http://localhost:8002/health
```

Saída esperada: `{"status":"ok"}`

**2. Tente Acessar um Endpoint Protegido (Sem Chave):**
```bash
curl http://localhost:8002/flags
```

Saída esperada: `{"error":"Authorization header obrigatório"}`

**3. Crie uma nova Flag (Com a Chave Correta):**
```bash
curl -X POST http://localhost:8002/flags \
-H "Content-Type: application/json" \
-H "Authorization: Bearer SUA_CHAVE_API" \
-d '{
    "name": "enable-new-dashboard",
    "description": "Ativa o novo dashboard para usuários",
    "is_enabled": true
}'
```
Saída esperada: (Um JSON com os dados da flag criada).

**4. Liste todas as Flags:**
```bash
curl http://localhost:8002/flags \
-H "Authorization: Bearer SUA_CHAVE_API"
```
Saída esperada: (Uma lista `[]` contendo a flag que você criou).

**5. Desative a Flag (PUT):**
```bash
curl -X PUT http://localhost:8002/flags/enable-new-dashboard \
-H "Content-Type: application/json" \
-H "Authorization: Bearer SUA_CHAVE_API" \
-d '{"is_enabled": false}'
```
Saída esperada: (O JSON da flag atualizada, com `"is_enabled": false`).

## Kubernetes (`k8s/`)

Manifestos para implantar o `flag-service` no EKS:

| Arquivo | Conteúdo |
|---|---|
| `namespace.yaml` | Namespace `flag` |
| `serviceaccount.yaml` | ServiceAccount do pod |
| `configmap.yaml` | Variáveis não sensíveis (`PORT`, `AUTH_SERVICE_URL`) |
| `deployment.yaml` | Deployment com imagem do ECR, requests/limits e probes em `/health` |
| `service.yaml` | Service `ClusterIP` na porta 8002 |
| `ingress.yaml` | Rota `/flags` no Nginx Ingress |
| `kustomization.yaml` | Aplica tudo de uma vez |

Antes de aplicar:

1. Troque `123456789012` pelo ID da sua conta AWS na imagem (`deployment.yaml`).
2. Não há Secret: o serviço e o Job `db-init` entram no banco pela role IRSA (token IAM).

```bash
kubectl apply -k k8s/overlays/dev
kubectl -n flag get pods,svc,ingress
```

## 🐳 Docker

Imagem multi-stage (compilação separada da execução), rodando como usuário sem
privilégios (UID 10001) e com `HEALTHCHECK` em `/health`.

```bash
docker build -t flag-service .
docker run --rm -p 8002:8002 --env-file .env flag-service
```

Para subir o ecossistema inteiro (5 serviços + bancos), use o `docker-compose.yml`
do repositório raiz do projeto.

## ☸️ Kubernetes

Os manifestos usam Kustomize com **base + overlays por ambiente** (namespace `flag`):

```
k8s/
  base/                  manifestos comuns a todos os ambientes
  overlays/dev|hml|prd/  o que muda por ambiente: role IRSA, filas/hosts e tag da imagem
```

```bash
# troque a tag da imagem no overlay (newTag) e aplique o ambiente desejado
kubectl apply -k k8s/overlays/dev   # ou hml / prd
```

Para ver o resultado sem aplicar: `kubectl kustomize k8s/overlays/hml`. Nos
overlays `hml` e `prd`, confira os hosts do banco/Redis (o sufixo gerado pela
AWS vem do `terraform output` de cada ambiente). Não faça commit de segredos reais.

O `db-init-job.yaml` roda o `db/init.sql` no RDS (o banco fica em subnet
privada, então o script roda de dentro do cluster).

## Deploy e destroy pelo GitHub Actions

`.github/workflows/k8s-deploy.yml` roda manualmente (Actions → *Kubernetes
(deploy / destroy)*), escolhendo o ambiente (`dev`, `hml`, `prd`) e a ação:

- **deploy**: aplica o overlay `k8s/overlays/<ambiente>`, ajustando a imagem para a do ECR da conta (tag
  escolhida, `latest` por padrão) e a role IRSA pela do ambiente, roda
  `kubectl apply -k`, esperando o rollout.
- **destroy**: exige a confirmação `destroy-<ambiente>` e roda
  `kubectl delete -k`, apagando também o namespace `flag`.

Cadastre no repositório `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY` (e
`AWS_SESSION_TOKEN` no AWS Academy) e, em *Settings → Environments* de cada
ambiente, opcionalmente a variável `K8S_CONFIG_ENV` (substitui o
ConfigMap) e `EKS_CLUSTER_NAME` (padrão `tech-challenge-eks-<ambiente>`). Sem
Não é preciso `K8S_SECRET_ENV`: o serviço não usa Secret.

Com o domínio do `terraform-eks-infra`, o serviço responde em
`https://api.<ambiente>.techchallenge.cloud` (em prd,
`https://api.techchallenge.cloud`), no mesmo caminho do Ingress.

Pela linha de comando:

```bash
kubectl delete -k k8s/overlays/dev
```

## Banco por role (IAM)

O serviço e o Job `db-init` entram no PostgreSQL com um token IAM gerado pela role do pod (IRSA), sem senha:
`DB_IAM_AUTH=true`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` e `AWS_REGION` ficam no ConfigMap. O usuário
`flag_app` é criado pelo Terraform (terraform-eks-infra, Job `rds-iam-user`) com `GRANT rds_iam`, e a role
`togglemaster-<ambiente>-flag-service` tem `rds-db:connect` só nele. Local, sem IAM: defina `DATABASE_URL`.
