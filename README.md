# CP4BA 24.0.1 Deployment Guide (Git Bash)

## Complete OpenShift Installation for BAW Runtime

**Environment:** Production BAW Runtime  
**Installation Method:** Git Bash (Windows) via CLI (Console alternative available)  
**CP4BA Version:** 24.0.1 GA  
**Databases:** Oracle Only (for v24.0.1)  
**LDAP:** OpenLDAP (Lab)  
**Storage:** NFS Client (Lab)  
**Deployment Type:** Private Catalog (Namespace-Scoped)  

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Oracle Database Preparation (Core CP4BA)](#oracle-database-preparation-core-cp4ba)
4. [Installation Methods](#installation-methods)
   - [Option 1: Windows Git Bash (Default)](#option-1-windows-git-bash-default)
   - [Option 2: OpenShift Web Console](#option-2-openshift-web-console)
5. [Appendix: PostgreSQL Requirements (Future v25.0.1 Prep)](#appendix-postgresql-requirements-future-v2501-prep)

---

## Overview

This guide details the deployment of the Cloud Pak for Business Automation (CP4BA) Business Automation Workflow (BAW) runtime. 

Because the installation environment is a Windows workstation, the primary method utilizes **Git Bash** combined with custom wrapper scripts to successfully execute the Linux-native `cp4a-clusteradmin-setup.sh` script. 

### Architecture

- **Private Catalog Deployment:** All catalog sources in respective operator namespaces.
- **Namespace-Scoped:** Operators and operands in the same namespace (`cp4ba-run`).
- **Singleton Services:** cert-manager in `ibm-cert-manager`, licensing in `ibm-licensing`.

---

## Prerequisites

### Required Information

| Item | Value | Notes |
|------|-------|-------|
| **IBM Entitlement Key** | Your key from MyIBM | Required for image pull |
| **Target Namespace** | `cp4ba-run` | Where CP4BA will be installed |
| **Storage Class** | `nfs-client` | For persistent volumes |
| **LDAP Server** | `openldap.openldap.svc.cluster.local:389` | OpenLDAP service |
| **LDAP Bind DN** | `cn=admin,dc=example,dc=com` | LDAP admin user |
| **LDAP Base DN** | `dc=example,dc=com` | LDAP search base |

### Git Bash Workstation Requirements

Ensure your Windows Git Bash environment has the following software available in the `$PATH`:

*   **Java:** OpenJDK 17 (`java -version`)
*   **OpenShift CLI:** `oc` v4.18+ (Must match target cluster)
*   **Kubernetes CLI:** `kubectl` v1.35+
*   **Python:** v3.6.8 or newer
*   **GNU Utilities:** `base64`, `grep`, `awk` (Native to Git Bash)
*   **YQ:** Windows binary of `yq` v4.x (must be named `yq.exe` in your path)

---

## Installation Methods

### Option 1: Windows Git Bash (Default)

Follow these steps to run the Linux-native cluster admin setup scripts locally on Windows using Git Bash.

#### 1. Clone the Repository
Clone the specific 24.0.1 branch of the IBM `cert-kubernetes` repository:
```bash
git clone -b 24.0.1 https://github.com/icp4a/cert-kubernetes
cd cert-kubernetes/scripts

```

#### 2. Apply Image Content Source Policy (ICSP)

In an air-gapped environment, you must apply an Image Content Source Policy (ICSP) to redirect OpenShift from the external IBM registries (`cp.icr.io`) to your internal private registry. 

Choose the option below that matches your mirroring method:

**Option A: You used the official IBM mirroring process (`oc ibm-pak`)**

If you used the official tools, the mirroring script automatically generated the required ICSP file for you. You just need to apply it:
```bash
# The file is typically located in your working directory under:
# .ibm-pak/data/mirror/<case-name>/<case-version>/image-content-source-policy.yaml

oc apply -f <path-to-generated-icsp.yaml>
```

**Option B: You used a custom or manual mirroring process**

If your team mirrored the images manually or via a custom CI/CD pipeline, you must create the ICSP file yourself. 

Create a file named `custom-icsp.yaml` and update the `mirrors` paths to match your specific private registry environment (e.g., replacing `artifactory.gym.lan:8443/docker-local` with your actual registry hostname and repository path):

```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
  name: ibm-cp-automation
spec:
  repositoryDigestMirrors:
  - mirrors:
    - artifactory.gym.lan:8443/docker-local/cp
    source: cp.icr.io/cp
  - mirrors:
    - artifactory.gym.lan:8443/docker-local/cpopen
    source: icr.io/cpopen
```

Apply the custom file:
```bash
oc apply -f custom-icsp.yaml
```

**Verify the ICSP**

Regardless of which option you used, verify that the policy was successfully applied to the cluster:
```bash
oc get imageContentSourcePolicy
```
*(Note: It may take a few minutes for the OpenShift nodes to update their configuration and reflect the new source policy).*

#### 3. Windows-Compatible Workarounds

**A. Fake Podman Wrapper**

Create a fake `podman` script to bypass Linux-specific podman checks:
```bash
cat << 'EOF' > podman
#!/bin/bash
COMMAND="$1"
shift
case "$COMMAND" in
    "login")
        echo "Login Succeeded!" >&2
        exit 0
        ;;
    "pull")
        echo "Simulating pull..." >&2
        exit 0
        ;;
    "version")
        echo "podman version 4.9.0 (fake)"
        exit 0
        ;;
    *)
        exit 0
        ;;
esac
EOF

chmod +x podman
export PATH=$PATH:$(pwd)
```

**B. YQ Linux Wrapper**

Overwrite the IBM-provided Linux binaries with a wrapper pointing to your Windows `yq.exe`:

```bash
cat << 'EOF' > yq_wrapper.sh
#!/bin/bash
yq.exe "$@"
EOF

chmod +x yq_wrapper.sh
cp yq_wrapper.sh helper/yq/yq_linux_amd64
cp yq_wrapper.sh cpfs/yq/amd64/yq_linux_amd64

```

#### 5. Execute the Setup Script

Convert the line endings to prevent Windows `\r` lexer errors and execute:

```bash
oc login <your-cluster-url>
oc project cp4ba-run

dos2unix cp4a-clusteradmin-setup.sh
./cp4a-clusteradmin-setup.sh

```

---

### Option 2: OpenShift Web Console

<details>
<summary><b>Click to expand Web Console instructions (No CLI)</b></summary>
<br>

This alternative replicates the exact steps performed by the `cp4a-clusteradmin-setup.sh` script but uses only the OpenShift web console. It installs:

1. **Singleton Services** (cert-manager, licensing) - Cluster-wide prerequisites
2. **CP4BA Operators** - In the target namespace with private catalogs
3. **BAW Runtime** - Production workflow execution environment

**Steps:**

1. Navigate to **Administration > Namespaces** and create `cp4ba-test`.
2. Deploy the **IBM Certificate Manager** and **IBM Licensing** operators in their respective singleton namespaces (`ibm-cert-manager`, `ibm-licensing`).
3. Apply the CatalogSource YAMLs directly in the `cp4ba-test` namespace to ensure a private catalog deployment.
4. Navigate to **Operators > OperatorHub**, select the `cp4ba-test` project, and install the **Cloud Pak for Business Automation** operator.
5. Create the `ICP4ACluster` Custom Resource (CR) in the UI, selecting the BAW capability and configuring your Oracle database connection parameters.

</details>

---

## Appendix: PostgreSQL Requirements (Future v25.0.1 Prep)

> **⚠️ IMPORTANT CONTEXT**
>
> The current deployment utilizes **CP4BA v24.0.1**, which does not strictly require external database management for IBM foundational services. However, this documentation is preserved for future planning. **CP4BA v25.0.1** enforces a strict requirement for an external PostgreSQL 16.x database server to back IBM Cloud Pak foundational services (Zen and Identity Management) using **certificate-based access** (mutual TLS). 

### 1. Provisioning Specifications (v25.0.1+)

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

### 3. Configuring the PostgreSQL Database Server

**A. Copy certificates to the PostgreSQL data directory** *(Assuming default PostgreSQL 16 paths)*

```bash
cp -p server.crt /var/lib/pgsql/16/data/server.crt
cp -p server.key /var/lib/pgsql/16/data/server.key
cp -p root.crt /var/lib/pgsql/16/data/root.crt
chown postgres:postgres /var/lib/pgsql/16/data/server.*
chown postgres:postgres /var/lib/pgsql/16/data/root.*
```

**B. Update `postgresql.conf`** 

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

**C. Update `pg_hba.conf`**

```bash
vi pg_hba.conf
```
Add the following line to enable SSL encryption and cert auth for all connections:
```ini
hostssl    all             all             0.0.0.0/0               cert
```

### 4. Creating Database Objects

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
```bash
sudo systemctl restart postgresql-16
```