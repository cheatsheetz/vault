# HashiCorp Vault Cheat Sheet

## Installation
```bash
# Download and install
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt-get update && sudo apt-get install vault

# Docker
docker run --cap-add=IPC_LOCK -d --name=vault -p 8200:8200 vault:latest

# Start dev server
vault server -dev -dev-listen-address="0.0.0.0:8200"
```

## Basic Operations
```bash
# Set environment
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='dev-token'

# Initialize vault (production)
vault operator init

# Unseal vault
vault operator unseal <key1>
vault operator unseal <key2>
vault operator unseal <key3>

# Check status
vault status

# Authenticate
vault auth -method=userpass username=myuser
vault auth <token>
```

## Secret Engines
```bash
# Enable secret engines
vault secrets enable -path=secret kv-v2
vault secrets enable -path=database database
vault secrets enable pki
vault secrets enable aws

# List secret engines
vault secrets list

# Disable secret engine
vault secrets disable secret/

# Move secret engine
vault secrets move secret/ newsecret/
```

## Key-Value Secrets
```bash
# Put secrets (KV v2)
vault kv put secret/myapp username=admin password=secret123
vault kv put secret/database host=db.example.com port=5432

# Get secrets
vault kv get secret/myapp
vault kv get -field=password secret/myapp
vault kv get -format=json secret/myapp

# List secrets
vault kv list secret/

# Delete secrets
vault kv delete secret/myapp
vault kv destroy -versions=1,2 secret/myapp
vault kv undelete -versions=1 secret/myapp

# Metadata operations
vault kv metadata get secret/myapp
vault kv metadata delete secret/myapp
```

## Database Secrets
```bash
# Configure database connection
vault write database/config/postgres \
    plugin_name=postgresql-database-plugin \
    connection_url="postgresql://{{username}}:{{password}}@localhost:5432/postgres?sslmode=disable" \
    allowed_roles="readonly,readwrite" \
    username="vault" \
    password="vaultpass"

# Create database role
vault write database/roles/readonly \
    db_name=postgres \
    creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
    default_ttl="1h" \
    max_ttl="24h"

# Generate dynamic credentials
vault read database/creds/readonly

# Revoke credentials
vault lease revoke database/creds/readonly/abc123
```

## Authentication Methods
```bash
# Enable auth methods
vault auth enable userpass
vault auth enable ldap
vault auth enable aws
vault auth enable kubernetes

# Create users (userpass)
vault write auth/userpass/users/alice password=password policies=alice-policy

# Configure LDAP
vault write auth/ldap/config \
    url="ldap://ldap.example.com" \
    userattr="uid" \
    userdn="ou=people,dc=example,dc=com" \
    groupdn="ou=groups,dc=example,dc=com" \
    groupattr="cn"

# Configure AWS auth
vault write auth/aws/config/client \
    access_key=<access_key> \
    secret_key=<secret_key>

# Login methods
vault auth -method=userpass username=alice
vault write auth/aws/login role=dev-role pkcs7=<pkcs7>
```

## Policies
```bash
# Create policy
vault policy write alice-policy - << EOF
path "secret/data/alice/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "secret/data/shared/*" {
  capabilities = ["read", "list"]
}

path "database/creds/readonly" {
  capabilities = ["read"]
}
EOF

# List policies
vault policy list

# Read policy
vault policy read alice-policy

# Delete policy
vault policy delete alice-policy

# Associate policy with user
vault write auth/userpass/users/alice policies="alice-policy,default"
```

## Tokens
```bash
# Create tokens
vault token create -policy=alice-policy -ttl=1h
vault token create -role=dev-role -period=24h

# Token info
vault token lookup
vault token lookup <token>

# Renew token
vault token renew
vault token renew <token>

# Revoke token
vault token revoke <token>
vault token revoke -self

# Create periodic token
vault token create -period=24h -policy=dev-policy
```

## PKI Secrets Engine
```bash
# Configure PKI
vault secrets enable pki
vault secrets tune -max-lease-ttl=87600h pki

# Generate root CA
vault write pki/root/generate/internal \
    common_name="example.com" \
    ttl=87600h

# Configure URLs
vault write pki/config/urls \
    issuing_certificates="http://127.0.0.1:8200/v1/pki/ca" \
    crl_distribution_points="http://127.0.0.1:8200/v1/pki/crl"

# Create role
vault write pki/roles/example-dot-com \
    allowed_domains="example.com" \
    allow_subdomains=true \
    max_ttl="720h"

# Generate certificate
vault write pki/issue/example-dot-com \
    common_name="test.example.com" \
    ttl="24h"
```

## AWS Secrets Engine
```bash
# Configure AWS secrets engine
vault write aws/config/root \
    access_key=<access_key> \
    secret_key=<secret_key> \
    region=us-east-1

# Create role
vault write aws/roles/my-role \
    credential_type=iam_user \
    policy_document=-<<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "*"
    }
  ]
}
EOF

# Generate AWS credentials
vault read aws/creds/my-role
```

## Vault Agent
```hcl
# vault-agent.hcl
pid_file = "/tmp/vault-agent.pid"

vault {
  address = "http://127.0.0.1:8200"
}

auto_auth {
  method "aws" {
    mount_path = "auth/aws"
    config = {
      type = "iam"
      role = "dev-role"
    }
  }

  sink "file" {
    config = {
      path = "/tmp/vault-token"
    }
  }
}

template {
  source      = "/etc/vault/templates/database.tpl"
  destination = "/etc/myapp/database.conf"
  command     = "systemctl restart myapp"
}
```

## Monitoring and Audit
```bash
# Enable audit logging
vault audit enable file file_path=/var/log/vault/audit.log

# List audit devices
vault audit list

# Disable audit device
vault audit disable file/

# Enable telemetry
vault write sys/config/auditing/request-headers/X-Forwarded-For value=true

# Health check
curl http://127.0.0.1:8200/v1/sys/health

# Metrics
curl http://127.0.0.1:8200/v1/sys/metrics
```

## Configuration
```hcl
# vault.hcl
storage "file" {
  path = "/opt/vault/data"
}

listener "tcp" {
  address = "127.0.0.1:8200"
  tls_disable = 1
}

# Cluster configuration
storage "consul" {
  address = "127.0.0.1:8500"
  path    = "vault/"
}

listener "tcp" {
  address = "0.0.0.0:8200"
  cluster_address = "0.0.0.0:8201"
  tls_cert_file = "/opt/vault/tls/vault.crt"
  tls_key_file = "/opt/vault/tls/vault.key"
}

api_addr = "http://127.0.0.1:8200"
cluster_addr = "https://127.0.0.1:8201"
ui = true
```

## Backup and Restore
```bash
# Take snapshot (Consul backend)
consul snapshot save vault-backup.snap

# Create consistent backup
vault operator raft snapshot save vault-backup.snap

# Restore from snapshot
vault operator raft snapshot restore vault-backup.snap

# Backup secrets programmatically
#!/bin/bash
vault kv list -format=json secret/ | jq -r '.[]' | while read path; do
    vault kv get -format=json "secret/$path" > "backup_${path//\//_}.json"
done
```

## Troubleshooting
```bash
# Check vault status
vault status -format=json

# Debug with verbose output
VAULT_LOG_LEVEL=debug vault server -config=vault.hcl

# Check seal status
vault operator unseal -status

# List active leases
vault list sys/leases/lookup/

# Check auth methods
vault auth list -detailed

# Validate configuration
vault server -config=vault.hcl -test

# Check logs
journalctl -u vault -f
tail -f /var/log/vault/vault.log
```

## API Examples
```bash
# Authentication
curl -X POST -d '{"password": "mypassword"}' \
    http://127.0.0.1:8200/v1/auth/userpass/login/alice

# Read secret
curl -H "X-Vault-Token: $VAULT_TOKEN" \
    http://127.0.0.1:8200/v1/secret/data/myapp

# Write secret
curl -X POST -H "X-Vault-Token: $VAULT_TOKEN" \
    -d '{"data": {"username": "admin", "password": "secret"}}' \
    http://127.0.0.1:8200/v1/secret/data/myapp

# List secrets
curl -H "X-Vault-Token: $VAULT_TOKEN" \
    http://127.0.0.1:8200/v1/secret/metadata?list=true
```

## Official Links
- [Vault Documentation](https://www.vaultproject.io/docs)
- [Secret Engines](https://www.vaultproject.io/docs/secrets)
- [Auth Methods](https://www.vaultproject.io/docs/auth)
- [API Documentation](https://www.vaultproject.io/api-docs)