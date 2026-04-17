# CP4BA 25.0.1 Console-Based Installation Guide

## Complete OpenShift Console Installation for BAW Runtime

**Environment:** Production BAW Runtime  
**Installation Method:** OpenShift Web Console Only (No CLI)  
**CP4BA Version:** 25.0.1 GA  
**Databases:** Oracle, PostgreSQL  
**LDAP:** OpenLDAP (Lab)  
**Storage:** NFS Client (Lab)  
**Deployment Type:** Private Catalog (Namespace-Scoped)  

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [PostgreSQL Requirements & Setup (Foundational Services)](#postgresql-requirements--setup-foundational-services)

---

## Overview

This guide replicates the exact steps performed by the `cp4a-clusteradmin-setup.sh` script but uses only the OpenShift web console. It installs:

1. **Singleton Services** (cert-manager, licensing) - Cluster-wide prerequisites
2. **CP4BA Operators** - In the target namespace with private catalogs
3. **BAW Runtime** - Production workflow execution environment

### Architecture

- **Private Catalog Deployment:** All catalog sources in respective operator namespaces
- **Namespace-Scoped:** Operators and operands in the same namespace (`cp4ba-test`)
- **Singleton Services:** cert-manager in `ibm-cert-manager`, licensing in `ibm-licensing`

---

## Prerequisites

### Required Information

| Item | Value | Notes |
|------|-------|-------|
| **IBM Entitlement Key** | Your key from MyIBM | Required for image pull |
| **Target Namespace** | `cp4ba-test` | Where CP4BA will be installed |
| **Storage Class** | `nfs-client` | For persistent volumes |
| **LDAP Server** | `openldap.openldap.svc.cluster.local:389` | OpenLDAP service |
| **LDAP Bind DN** | `cn=admin,dc=example,dc=com` | LDAP admin user |
| **LDAP Base DN** | `dc=example,dc=com` | LDAP search base |
| **Oracle JDBC URLs** | See database preparation | For each database |

### Oracle Database Preparation (Core CP4BA)

You must have Oracle databases created with these users and tablespaces for the core business automation components:

| Database | User | Tablespace | Purpose |
|----------|------|------------|---------|
| GCDDB | GCDDB_USER | GCDDB_DATA | Global Configuration Database |
| BAWINS1DOCS | BAWINS1DOCS_USER | BAWINS1DOCS_DATA | Design Object Store |
| BAWINS1DOS | BAWINS1DOS_USER | BAWINS1DOS_DATA | Target Object Store |
| BAWINS1TOS | BAWINS1TOS_USER | BAWINS1TOS_DATA | Target Object Store |
| AEOS | AEOS_USER | AEOS_DATA | Application Engine Object Store |
| ICNDB | ICNDB_USER | ICNDB_DATA | Business Automation Navigator |
| BAWINS1DB | BAWINS1DB_USER | BAWINS1DB_DATA | BAW Server Database |

---

## PostgreSQL Requirements & Setup (Foundational Services)

> **⚠️ IMPORTANT: CP4BA v25.0.1 Requirement** > CP4BA version 25.0.1 strictly requires an **external PostgreSQL 16.x** database server to back IBM Cloud Pak foundational services (Zen and Identity Management). This database must be configured with **certificate-based access** (mutual TLS), not standard username/password authentication.

### 1. Provisioning Specifications

Provide the following infrastructure specifications to the database administration team to provision the base server. 

| Resource | Baseline Requirement | Notes |
|----------|----------------------|-------|
| **Database Engine** | PostgreSQL 16.x | Required version for CP4BA 25.0.1 Foundational Services |
| **Server Size** | 4 vCPU, 16 GB RAM | Recommended baseline starting point |
| **Storage** | 100 GB usable | SSD or low-latency block storage preferred |
| **Port** | `5432` | Must be accessible from the OpenShift cluster |
| **Encoding** | `UTF8` | Strict requirement |
| **Required Databases** | `zen`, `im` | For platform services and identity management |
| **Authentication** | Certificate-based | Passwords are not used for app-to-db connections |
| **TLS/SSL** | Required | Server must present valid cert chain to OpenShift |

---

### 2. Setting Up Certificates for External Database Server

To set up the Intermediate Certificate Authority (CA), database server certificate, and database client certificates, execute the following OpenSSL commands on a secure jump host or admin machine.

#### A. Set up the intermediate CA
```bash
# Generate the CA certificate signing request (CSR)
openssl req -new -nodes -text \
    -out root.csr \
    -keyout root.key \
    -subj "/CN=IBM Zen Service Intermediate Certificate Authority"

# Sign the CA certificate
openssl x509 -req -in root.csr \
    -text \
    -days 3650 \
    -extfile /etc/pki/tls/openssl.cnf \
    -extensions v3_ca \
    -signkey root.key -out root.crt

chmod og-rwx root.key
```

#### B. Set up the database server certificate
```bash
# Generate the database server CSR
openssl req -new -nodes -text \
    -out server.csr \
    -keyout server.key \
    -subj "/CN=*.example.com" # Replace with your actual domain

chmod og-rwx server.key

# Sign the server certificate with the intermediate CA
# Ensure subjectAltName matches your database FQDN
openssl x509 -req \
    -in server.csr -text -days 730 \
    -CA root.crt -CAkey root.key -CAcreateserial \
    -out server.crt \
    -extfile <(printf "subjectAltName=DNS:*.example.com,DNS:database.example.com")
```

#### C. Set up database client certificates
Repeat this step for every PostgreSQL role (`zen_user`, `im_user`, and the administrative `postgres` user). *Example shown for the `postgres` user:*

```bash
# Generate the database client CSR
openssl req -new -nodes -text \
    -out postgres.csr \
    -keyout postgres.key \
    -subj "/CN=postgres"

chmod og-rwx postgres.key

# Sign the client certificate
openssl x509 -req \
    -in postgres.csr -text -days 730 \
    -CA root.crt -CAkey root.key -CAcreateserial \
    -out postgres.crt
```

#### D. Verify and Export to PEM Format
```bash
# Export the administrative client certs to PEM format
openssl rsa -in postgres.key -outform PEM -out postgres_key.pem
openssl x509 -in postgres.crt -outform PEM -out postgres.pem
openssl x509 -in root.crt -outform PEM -out root.pem

# Verify
openssl x509 -in root.pem -noout -subject -issuer -startdate -enddate
openssl x509 -in postgres.pem -noout -subject -issuer -startdate -enddate
```

---

### 3. Configuring the PostgreSQL Database Server

Once the server is provisioned and certificates are generated, configure the database engine to enforce mutual TLS.

**A. Copy certificates to the PostgreSQL data directory** *(Assuming default PostgreSQL 16 paths)*
```bash
cp -p server.crt /var/lib/pgsql/16/data/server.crt
cp -p server.key /var/lib/pgsql/16/data/server.key
cp -p root.crt /var/lib/pgsql/16/data/root.crt
chown postgres:postgres /var/lib/pgsql/16/data/server.*
chown postgres:postgres /var/lib/pgsql/16/data/root.*
```

**B. Update `postgresql.conf`** Access the shell prompt for `postgres` and edit the main configuration file:
```bash
su - postgres
cd $PGDATA
vi postgresql.conf
```
Update the following values:
```ini
listen_addresses = '*'
max_connections = 600

ssl = on
ssl_ca_file = 'root.crt'
ssl_cert_file = 'server.crt'
ssl_key_file = 'server.key'
shared_buffers = 4GB # Set between 15% - 20% of total system RAM
```

**C. Update `pg_hba.conf`** Edit the host-based authentication file to enforce certificate-based logins.
```bash
vi pg_hba.conf
```
Add the following line to enable SSL encryption and cert auth for all connections:
```ini
hostssl    all             all             0.0.0.0/0               cert
```

---

### 4. Creating Database Objects

Configure the local `psql` client to authenticate using the `postgres` client certificate generated in Step 2 so you can run the required object creation scripts.

#### A. Configure Local Admin Client
```bash
mkdir -p ~/.postgresql
cp postgres.pem ~/.postgresql/client.crt
cp postgres_key.pem ~/.postgresql/client.key
cp root.pem ~/.postgresql/root.crt
chmod 600 ~/.postgresql/client.key ~/.postgresql/client.crt ~/.postgresql/root.crt

export PGHOST=<database-hostname>
export PGPORT=5432
export PGUSER=postgres
export PGDATABASE=postgres
export PGSSLMODE=verify-full
export PGSSLROOTCERT=~/.postgresql/root.crt
export PGSSLCERT=~/.postgresql/client.crt
export PGSSLKEY=~/.postgresql/client.key

# Verify passwordless certificate connection
psql -c "SELECT current_user, inet_client_addr();"
```

#### B. Create `zen` Database and User
```bash
psql -U postgres -tc "SELECT 1 FROM pg_database WHERE datname = 'zen'" | grep -q 1 || psql -U postgres -c "CREATE DATABASE zen"

psql -U postgres -tc "SELECT 1 FROM pg_user WHERE usename = 'zen_user'" | grep -q 1 || psql -U postgres -c "CREATE USER zen_user"

psql -U postgres -c "GRANT CONNECT ON DATABASE zen TO public;" -c "ALTER DATABASE zen OWNER TO zen_user;" -c "GRANT ALL PRIVILEGES ON DATABASE zen to zen_user;"

psql -U postgres -d zen -tc "SELECT 1 FROM information_schema.schemata WHERE schema_name = 'watchdog'" | grep -q 1 || psql -U postgres -d zen -c "CREATE SCHEMA watchdog;" -c "ALTER SCHEMA watchdog OWNER TO zen_user;" -c "GRANT ALL ON SCHEMA watchdog TO zen_user;"

psql -U postgres -d zen -c "ALTER DATABASE zen SET timezone TO 'Etc/UTC';"
```

#### C. Create `im` Database and User
```bash
psql -U postgres -tc "SELECT 1 FROM pg_database WHERE datname = 'im'" | grep -q 1 || psql -U postgres -c "CREATE DATABASE im"

psql -U postgres -tc "SELECT 1 FROM pg_user WHERE usename = 'im_user'" | grep -q 1 || psql -U postgres -c "CREATE USER im_user"

psql -U postgres -c "GRANT CONNECT ON DATABASE im TO public;" -c "ALTER DATABASE im OWNER TO im_user;" -c "GRANT ALL PRIVILEGES ON DATABASE im to im_user;"

psql -U postgres -d im -c "ALTER DATABASE im SET timezone TO 'Etc/UTC';"
```

#### D. Restart PostgreSQL
Restart the server to apply all configuration and connection changes:
```bash
sudo systemctl restart postgresql-16
```