# Lab M8.06 - Secrets Management with Vault (Alternative)

## Objective

This lab demonstrates how to deploy **HashiCorp Vault** and **PostgreSQL** with Docker, store a static secret, configure Vault's database secrets engine, generate short-lived PostgreSQL credentials dynamically, and compare Vault with AWS Secrets Manager.

> **Important:** Vault is running in **development mode** in this lab. The root token and example passwords are intentionally simple and must not be used in production.

---

## Step 1 - Run Vault and PostgreSQL in Docker

Create a dedicated Docker network so that Vault can communicate with PostgreSQL by container name.

```bash
docker network create vault-lab
```

Start PostgreSQL. The container must be named `postgres` because Vault uses `postgres` as the hostname in the database connection string.

```bash
docker run -d --name=postgres --network=vault-lab \
  -e POSTGRES_USER=vault \
  -e POSTGRES_PASSWORD=vault-password \
  -e POSTGRES_DB=mydb \
  postgres:16
```

Start Vault in development mode on the same Docker network.

```bash
docker run --cap-add=IPC_LOCK -d --name=vault \
  --network=vault-lab \
  -p 8200:8200 \
  -e 'VAULT_DEV_ROOT_TOKEN_ID=myroot' \
  hashicorp/vault:latest
```

Set the Vault address and root token in the shell.

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='myroot'
```

Verify the containers:

```bash
docker ps
```

Both `vault` and `postgres` should show a status of `Up`.

### Vault UI

Open:

```text
http://127.0.0.1:8200/ui
```

Log in using the token:

```text
myroot
```

The Vault dashboard confirms that the Vault server is running and the `secret/` KV secrets engine is available.

![Vault UI](screenshots/vault-ui.png)

### Evidence

The Docker images were downloaded and the containers were created successfully.

![Run Vault in Docker](screenshots/01-run-vault-in-docker.png)

---

## Step 2 - Store and Retrieve a Static Secret

The local machine did not have the `vault` CLI installed, so the Vault CLI inside the running Docker container was used with `docker exec`.

The `VAULT_ADDR` variable also needs to be passed into the container. Otherwise, the CLI may attempt to connect to `https://127.0.0.1:8200` while the development Vault server is listening on HTTP.

### Store the database credentials

```bash
docker exec \
  -e VAULT_ADDR=http://127.0.0.1:8200 \
  -e VAULT_TOKEN=myroot \
  vault \
  vault kv put secret/prod/db \
  username=dbadmin \
  password='SecretPassword123!'
```

Vault stored the secret at:

```text
secret/data/prod/db
```

### Retrieve the secret

```bash
docker exec \
  -e VAULT_ADDR=http://127.0.0.1:8200 \
  -e VAULT_TOKEN=myroot \
  vault \
  vault kv get secret/prod/db
```

The returned data confirmed that the stored values were successfully retrieved:

```text
Key         Value
---         -----
password    SecretPassword123!
username    dbadmin
```

### Evidence

![Store and Retrieve Static Secret](screenshots/02-store-static-secret.png)

### Result

- Static database credentials were stored in Vault.
- The same credentials were successfully retrieved from the KV secrets engine.
- The secret was stored under `secret/prod/db` using KV version 2.

---

## Step 3 - Configure Dynamic PostgreSQL Credentials

Vault's **database secrets engine** was used to create temporary PostgreSQL users dynamically.

### 3.1 Enable the database secrets engine

```bash
docker exec \
  -e VAULT_ADDR=http://127.0.0.1:8200 \
  -e VAULT_TOKEN=myroot \
  vault \
  vault secrets enable database
```

Expected result:

```text
Success! Enabled the database secrets engine at: database/
```

If the database secrets engine has already been enabled, Vault may report that the path is already in use. In that case, continue to the next step.

### 3.2 Configure the PostgreSQL connection

```bash
docker exec \
  -e VAULT_ADDR=http://127.0.0.1:8200 \
  -e VAULT_TOKEN=myroot \
  vault \
  vault write database/config/postgresql \
  plugin_name=postgresql-database-plugin \
  connection_url='postgresql://{{username}}:{{password}}@postgres:5432/mydb' \
  allowed_roles='readonly' \
  username='vault' \
  password='vault-password'
```

Successful output:

```text
Success! Data written to: database/config/postgresql
```

The hostname `postgres` works because both containers are connected to the `vault-lab` Docker network.

### 3.3 Create the `readonly` role

```bash
docker exec \
  -e VAULT_ADDR=http://127.0.0.1:8200 \
  -e VAULT_TOKEN=myroot \
  vault \
  vault write database/roles/readonly \
  db_name=postgresql \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
  default_ttl='1h' \
  max_ttl='24h'
```

Successful output:

```text
Success! Data written to: database/roles/readonly
```

This role instructs Vault to create PostgreSQL login roles dynamically and grant them `SELECT` permissions on tables in the `public` schema.

### 3.4 Generate dynamic credentials

```bash
docker exec \
  -e VAULT_ADDR=http://127.0.0.1:8200 \
  -e VAULT_TOKEN=myroot \
  vault \
  vault read database/creds/readonly
```

Vault generated a new username and password with a one-hour lease:

```text
Key                Value
---                -----
lease_id           database/creds/readonly/...
lease_duration     1h
lease_renewable    true
password           <dynamically-generated-password>
username           v-token-readonly-...
```

The generated username and password are different each time the endpoint is read.

### Evidence

![Configure Dynamic Database Credentials](screenshots/03-configure-dynamic-database-credentials.png)

### Result

- PostgreSQL database secrets engine enabled.
- PostgreSQL connection successfully configured.
- `readonly` Vault database role created.
- Temporary PostgreSQL credentials generated successfully.
- Generated credentials have a default TTL of **1 hour** and a maximum TTL of **24 hours**.

### Why dynamic credentials are useful

Unlike a static database password, dynamic credentials are created only when requested. Vault assigns them a lease and can automatically expire or revoke them. This reduces the risk associated with long-lived credentials and decreases the need to distribute permanent database passwords.

---

## Step 4 - Compare AWS Secrets Manager and HashiCorp Vault

The required `comparison.md` file was created with the following analysis:

```markdown
# Secrets Manager vs Vault Comparison

| Feature | AWS Secrets Manager | HashiCorp Vault |
|---------|---------------------|-----------------|
| **Cost** | $0.40/secret/month | Free (self-hosted) |
| **Automatic Rotation** | ✅ RDS, Redshift | ✅ Dynamic secrets |
| **Dynamic Secrets** | ❌ | ✅ |
| **Multi-Cloud** | AWS only | ✅ AWS, Azure, GCP |
| **Encryption** | AWS KMS | Built-in |
| **Audit Logging** | CloudTrail | Built-in audit log |
| **Management** | Fully managed | Self-managed |

## Recommendation

- **AWS Secrets Manager:** Best suited to AWS-centric workloads where fully managed secret storage and integration with services such as RDS are priorities.
- **HashiCorp Vault:** Better suited to multi-cloud or hybrid environments that require dynamic credentials, flexible secret engines, and centralized secret management across different platforms.
```

### Evidence

![Secrets Manager vs Vault Comparison](screenshots/04-comparison-table.png)

### Analysis

AWS Secrets Manager is easier to operate because AWS manages the underlying infrastructure, availability, patching, and service integration. It is therefore a strong choice for applications that already run primarily on AWS.

HashiCorp Vault provides greater flexibility, particularly for dynamic secrets. In this lab, Vault did not simply return an existing PostgreSQL password. Instead, it created a temporary PostgreSQL role and password on demand and associated the credentials with a lease. This model reduces reliance on long-lived credentials.

The trade-off is operational responsibility. A self-hosted Vault deployment requires the organization to manage availability, storage, backups, upgrades, TLS, authentication, policies, auditing, and disaster recovery. Therefore, the appropriate choice depends on the environment and operational requirements rather than one product being universally superior.

---

## Verification

The lab requirements were successfully completed:

- [x] Vault deployed and accessible
- [x] PostgreSQL deployed on the same Docker network
- [x] Vault UI accessible on port `8200`
- [x] Static secret stored in Vault
- [x] Static secret successfully retrieved
- [x] Database secrets engine enabled
- [x] PostgreSQL connection configured
- [x] `readonly` database role created
- [x] Dynamic database credentials generated
- [x] Dynamic credential lease duration verified as `1h`
- [x] `comparison.md` completed

---

## Cleanup

After collecting all required screenshots and completing the submission, remove the containers and Docker network:

```bash
docker rm -f vault postgres
```

```bash
docker network rm vault-lab
```

Optional verification:

```bash
docker ps -a
```

```bash
docker network ls
```

---

## Conclusion

This lab demonstrated two different secret-management patterns in HashiCorp Vault. A traditional static secret was stored in the KV secrets engine, while the PostgreSQL database secrets engine was used to generate temporary credentials dynamically. The dynamic credential workflow provides a security advantage by limiting credential lifetime and reducing dependence on permanent database passwords.

For AWS-only environments, AWS Secrets Manager provides a simpler fully managed experience. Vault becomes particularly valuable when dynamic secrets, cross-cloud support, or centralized secret management across heterogeneous infrastructure are required.
