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
3. [Installation Methods](#installation-methods)
   - [Option 1: Windows Git Bash (Default)](#option-1-windows-git-bash-default)
   - [Option 2: OpenShift Web Console](#option-2-openshift-web-console)
4. [Appendix: PostgreSQL Requirements (Future v25.0.1 Prep)](#appendix-postgresql-requirements-future-v2501-prep)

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

### Air-Gapped / Mirrored Registry Requirements

If you are deploying from a private or air-gapped registry (such as JFrog Artifactory), please note the following critical requirement regarding image tags:

*   **Catalog Images MUST be Tagged:** While standard OpenShift operator pods pull their core images strictly by their immutable SHA256 digests, the OpenShift Operator Lifecycle Manager (OLM) requires standard semantic tags (e.g., `v24.0.1-fbc...`, `4.8.0`) to load the initial installation catalogs. 
*   You must ensure that all catalog images (e.g., `ibm-cp-automation-catalog`, `ibm-fncm-catalog`, `ibm-zen-operator-catalog`) have their tags preserved when pushed to your local registry. If the catalogs are imported strictly as untagged digests, the OpenShift cluster will not be able to read them and the installation will be blocked.

### Git Bash Workstation Requirements

Ensure your Windows Git Bash environment has the following software available. We highly recommend creating a dedicated directory such as `/c/bin/openshift/` and adding it to your `$PATH`:

*   **Java:** OpenJDK 17 (`java -version`)
*   **OpenShift CLI:** `oc` v4.18+ (Must match target cluster)
*   **Kubernetes CLI:** `kubectl` v1.30+ (Must be within +/- 1 minor version of the cluster's Kubernetes version)
*   **Python:** v3.6.8 or newer
*   **GNU Utilities:** `base64`, `grep`, `awk` (Native to Git Bash)
*   **yq (CRITICAL):** The IBM deployment scripts contain a split dependency. You **MUST** have both v3 and v4 of the Windows binaries installed simultaneously:
    *   Download v3 (e.g., v3.4.1) and save it specifically as `yq3.exe` inside `/c/bin/openshift/`.
    *   Download v4 (e.g., v4.53.2) and save it specifically as `yq4.exe` inside `/c/bin/openshift/`.
    *   *Note: Do not name either of them just `yq.exe`. The wrapper scripts will explicitly call `yq3.exe` and `yq4.exe` to route the correct version to the correct IBM script.*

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

#### 2. Apply Image Mirror Sets (IDMS / ITMS)

In modern OpenShift environments, redirecting the cluster from external IBM registries (`cp.icr.io`) to your internal private registry is handled using an `ImageDigestMirrorSet` (IDMS) and an `ImageTagMirrorSet` (ITMS) instead of the older Image Content Source Policy (ICSP). 

If your team mirrored the images manually or via a custom CI/CD pipeline, you must create the mirror set files yourself. 

Create a file named `cp4ba-mirrorsets.yaml` and update the `mirrors` paths to match your specific private registry environment. Here is the layout:

```yaml
apiVersion: config.openshift.io/v1
kind: ImageTagMirrorSet
metadata:
  name: ibm-cp4ba-image-tag-mirror
spec:
  imageTagMirrors:
  - mirrors:
    - artifactory.gym.lan:8443/docker-local/cp
    source: cp.icr.io/cp
  - mirrors:
    - artifactory.gym.lan:8443/docker-local/cpopen
    source: icr.io/cpopen
---
apiVersion: config.openshift.io/v1
kind: ImageDigestMirrorSet
metadata:
  name: ibm-cp4ba-image-digest-mirror
spec:
  imageDigestMirrors:
  - mirrors:
    - artifactory.gym.lan:8443/docker-local/cp
    source: cp.icr.io/cp
  - mirrors:
    - artifactory.gym.lan:8443/docker-local/cpopen
    source: icr.io/cpopen
```

Apply the custom file:
```bash
oc apply -f cp4ba-mirrorsets.yaml
```

**Verify the Mirror Sets**

Regardless of which option you used, verify that the policies were successfully applied to the cluster:
```bash
oc get imagedigestmirrorset,imagetagmirrorset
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

**B. YQ Linux Wrappers (v3 and v4 Split)**

Because the IBM scripts require two different versions of `yq`, we must create two separate wrappers to route the correct executable to the appropriate scripts.

First, create and apply the v3 wrapper for the core deployment scripts:
```bash
cat << 'EOF' > helper_yq_wrapper.sh
#!/bin/bash

# Create an array to hold the sanitized arguments
args=()

for arg in "$@"; do
  if [[ "$arg" == "-M" ]]; then
    # Drop the unrecognized -M flag entirely
    continue
  elif [[ "$arg" == "-a" ]]; then
    # When we see -a, immediately attach the required 'append' strategy
    args+=("-a" "append")
  elif [[ "$arg" == "update" || "$arg" == "append" || "$arg" == "overwrite" ]]; then
    # If the script ever passes a valid strategy string on its own, drop it so we don't duplicate
    continue
  else
    # Keep all other arguments intact (like 'm', '-i', and file paths)
    args+=("$arg")
  fi
done

# Execute your Windows yq3.exe with the perfectly translated arguments
yq3.exe "${args[@]}"
EOF

chmod +x helper_yq_wrapper.sh
cp helper_yq_wrapper.sh helper/yq/yq_linux_amd64
cp helper_yq_wrapper.sh helper/yq/yq
```

Next, create and apply the v4 wrapper for the Foundational Services (CPFS) scripts:
```bash
cat << 'EOF' > cpfs_yq_wrapper.sh
#!/bin/bash
yq4.exe "$@"
EOF

chmod +x cpfs_yq_wrapper.sh
cp cpfs_yq_wrapper.sh cpfs/yq/amd64/yq_linux_amd64
cp cpfs_yq_wrapper.sh cpfs/yq/amd64/yq
```

#### 4. (Optional) Manually Install Red Hat Cert-Manager

This is an optional step. If you skip this step, the installer in the next step will automatically install IBM cert-manager. However, Red Hat cert-manager is fully supported and can be installed manually if preferred.

To install Red Hat cert-manager:

```bash
# Install the Red Hat cert-manager operator
cat << EOF | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: cert-manager-operator
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: cert-manager-operator-group
  namespace: cert-manager-operator
spec:
  targetNamespaces:
  - cert-manager-operator
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-cert-manager-operator
  namespace: cert-manager-operator
spec:
  channel: stable-v1
  name: openshift-cert-manager-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

```

**Note:** If Red Hat cert-manager is installed, the IBM installer will detect it and skip the IBM cert-manager installation. Both cert-manager implementations are fully supported by CP4BA.

#### 5. Execute the Setup Script

Installing the Cloud Pak catalog and operator instances.

```bash
oc login <your-cluster-url>

./cp4a-clusteradmin-setup.sh

```

Sample dialog and output:

```
[INFO] Setting up the cluster for IBM Cloud Pak for Business Automation

Do you wish setup your cluster for a online based CP4BA deployment or for a airgap/offline based CP4BA deployment :
1) Online
2) Offline/Airgap
Enter a valid option [1 to 2]: 2

Select the cloud platform to deploy:
1) RedHat OpenShift Kubernetes Service (ROKS) - Public Cloud
2) Openshift Container Platform (OCP) - Private Cloud
Enter a valid option [1 to 2]: 2

ATTENTION: The Airgap / Offline Mode only supports "Production" deployment type. Selecting "Production" as the deployment type.

[NOTES] If you are planning to enable FIPS for CP4BA deployment, this script can perform a check on the OCP cluster to ensure the compute nodes have FIPS enabled.
Do you want to proceed with this check? (Yes/No, default: No): No

[NOTES] You can install the CP4BA deployment as either a private catalog (namespace scope) or the global catalog namespace (GCN). The private option uses the same target namespace of the CP4BA deployment, the GCN uses the openshift-marketplace namespace.
Do you want to deploy CP4BA using private catalog (recommended)? (Yes/No, default: Yes): Yes

[NOTES] CP4BA deployment supports separation of operators and operands, the script can deploy CP4BA operators and it's capabilities in different projects.
Do you want to deploy CP4BA as separation of operators and operands? (Yes/No, default: No): No

Where do you want to deploy Cloud Pak for Business Automation?
Enter the name for a new project or an existing project (namespace): cp4ba-run

...

This script prepares the OLM for the deployment of some Cloud Pak for Business Automation capabilities


Here are the existing users on this cluster:
1) Cluster Admin
Enter an existing username in your cluster, valid option [1 to 1], non-admin is suggested: 1
ATTENTION: When you run cp4a-deployment.sh script, please use cluster admin user.

[INFO] Creating cp4ba-fips-status configMap in the project "cp4ba-run"

[✔] Created cp4ba-fips-status configMap in the project "cp4ba-run".
Please make sure that you have completed the following checklist items before proceeding with the offline/airgap cluster setup mode
1) Mirroring of Images to the Private Registry
2) Update Global Pull Secret to include login credentials to the Private Registry images have been mirrored into
3) Creation of appropriate Image Content Source Policy that reflects the Private Registry

Follow the instructions to complete the above steps if required

https://www.ibm.com/docs/en/cloud-paks/cp-biz-automation/24.0.0?topic=icmppd-option-2-preparing-your-cluster-air-gapped-offline-deployment

Do you want to proceed with the offline/airgap cluster setup (Yes/No, default: No): Yes

Starting with the offline/airgap cluster setup process....
[INFO] Applying the latest IBM CP4BA Operator catalog source...

[✔] IBM CP4BA Operator catalog source Updated!


[INFO] Starting to install IBM Cert Manager and IBM Licensing Operator ...

[✔] ibm-licensing-catalog/ibm-cert-manager-catalog pod ready!
All arguments passed into the setup_singleton.sh: --enable-licensing --license-accept --enable-private-catalog --yq /c/Users/8A5245897/cp4ba/cert-kubernetes/scripts/cpfs/yq/amd64/yq -c v4.2

[✔] oc command available
[✔] /c/Users/8A5245897/cp4ba/cert-kubernetes/scripts/cpfs/yq/amd64/yq command available
[✔] oc command logged in as kube:admin
[✔] Channel v4.2 is valid
[INFO] Major version is greater than 3, skipping delegation check
[✗] Flag --enable-private-catalog is enabled, please make sure the CatalogSource is deployed in the same namespace as operator

# Check migrating LTSR ibm-licensing-operator
[INFO] There is no LTSR ibm-licensing-operator to migrate, skipping
# Check migrating and deactivating LTSR ibm-cert-manager-operator
[INFO] LTSR ibm-cert-manager-operator already deactivated, skipping
# Installing cert-manager

[✗] There is a cert-manager Subscription already

[✗] There is a cert-manager-webhook pod Running, so most likely another cert-manager is already installed

[INFO] Continue to upgrade check

[INFO] Upgrading ibm-cert-manager-operator to channel: v4.2

# Validate CatalogSource for operator ibm-cert-manager-operator in ibm-cert-manager namespace
[✔] CatalogSource ibm-cert-manager-catalog from ibm-cert-manager CatalogSourceNamespace is available for ibm-cert-manager-operator in ibm-cert-manager namespace
# Checking whether Namespace ibm-cert-manager exist...
[✔] Namespace ibm-cert-manager already exists. Skip creating

# Checking whether OperatorGroup in ibm-cert-manager exist...
[✔] OperatorGroup already exists in ibm-cert-manager. Skip creating

# Updating ibm-cert-manager-operator in namesapce ibm-cert-manager...
[INFO] v4.2 is equal to v4.2
[INFO] catalogsource ibm-cert-manager-catalog is the same as ibm-cert-manager-catalog
[INFO] ibm-cert-manager-operator has already updated channel v4.2 and catalogsource ibm-cert-manager-catalog in the subscription.
subscription.operators.coreos.com/ibm-cert-manager-operator configured
[✔] Successfully patched subscription ibm-cert-manager-operator in ibm-cert-manager
[INFO] Waiting for operator ibm-cert-manager-operator to be upgraded
[✔] Operator ibm-cert-manager-operator is upgraded to latest version in channel v4.2

[INFO] Waiting for operator ibm-cert-manager-operator CSV in namespace ibm-cert-manager to be bound to Subscription
[✔] Operator ibm-cert-manager-operator CSV in namespace ibm-cert-manager is bound to Subscription

[INFO] Waiting for operator ibm-cert-manager-operator in namespace ibm-cert-manager to become available
[✔] Operator ibm-cert-manager-operator in namespace ibm-cert-manager is available

# Accepting license for certmanagerconfig.operator.ibm.com default in namespace ...
[✔] License accepted for certmanagerconfig.operator.ibm.com default

# Validate CatalogSource for operator ibm-licensing-operator-app in ibm-licensing namespace
[✔] CatalogSource ibm-licensing-catalog from ibm-licensing CatalogSourceNamespace is available for ibm-licensing-operator-app in ibm-licensing namespace
# Installing licensing

[✗] There is an ibm-licensing-operator-app Subscription already, so will upgrade it

# Checking whether Namespace ibm-licensing exist...
[✔] Namespace ibm-licensing already exists. Skip creating

# Checking whether OperatorGroup in ibm-licensing exist...
[✔] OperatorGroup already exists in ibm-licensing. Skip creating

# Updating ibm-licensing-operator-app in namesapce ibm-licensing...
[INFO] v4.2 is equal to v4.2
[INFO] catalogsource ibm-licensing-catalog is the same as ibm-licensing-catalog
[INFO] ibm-licensing-operator-app has already updated channel v4.2 and catalogsource ibm-licensing-catalog in the subscription.
subscription.operators.coreos.com/ibm-licensing-operator-app configured
[✔] Successfully patched subscription ibm-licensing-operator-app in ibm-licensing
[INFO] Waiting for operator ibm-licensing-operator-app to be upgraded
[✔] Operator ibm-licensing-operator-app is upgraded to latest version in channel v4.2

[INFO] Waiting for operator ibm-licensing-operator-app CSV in namespace ibm-licensing to be bound to Subscription
[✔] Operator ibm-licensing-operator-app CSV in namespace ibm-licensing is bound to Subscription

[INFO] Waiting for operator ibm-licensing-operator in namespace ibm-licensing to become available
[✔] Operator ibm-licensing-operator in namespace ibm-licensing is available

[INFO] Waiting for ibmlicensing instance to be present.
[✔] ibmlicensing instance present

# Accepting license for ibmlicensing instance in namespace ...
[✔] License accepted for ibmlicensing instance

[INFO] Checking cert manager readiness.
[INFO] Waiting for pod cert-manager-webhook to be running ...
[✔] Pod cert-manager-webhook is running.

#  Smoke test for Cert Manager existence...
[INFO] Creating following issuer:

apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: test-issuer
  namespace: ibm-cert-manager
spec:
  selfSigned: {}

issuer.cert-manager.io/test-issuer created
[INFO] Creating following certificate:

apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: test-certificate
  namespace: ibm-cert-manager
spec:
  commonName: test-certificate
  issuerRef:
    kind: Issuer
    name: test-issuer
  secretName: test-certificate-secret

certificate.cert-manager.io/test-certificate created
[INFO] Waiting for Issuer test-issuer in namespace ibm-cert-manager to be Ready
[✔] Issuer test-issuer in namespace ibm-cert-manager is Ready

[INFO] Waiting for Certificate test-certificate in namespace ibm-cert-manager to be Ready
[✔] Certificate test-certificate in namespace ibm-cert-manager is Ready

[INFO] Deleting test-issuer Issuer ...
issuer.cert-manager.io "test-issuer" deleted

[INFO] Deleting test-certificate Certificate ...
certificate.cert-manager.io "test-certificate" deleted

[INFO] Deleting 2863secret_name Secret ...
secret "test-certificate-secret" deleted

[✔] Cert manager is ready.

[INFO] SETUP_SINGLETON_STATUS : 0

[INFO] setup_singleton.sh script executed successfully; hence there is a cert-manager present on the cluster

Waiting for the Cloud Pak for Business Automation operator to be ready. This might take a few minutes...

ibm-cp4a-operator-catalog         ibm-cp4a-operator                       grpc   IBM         86m
Found existing ibm operator catalog source, updating it
catalogsource.operators.coreos.com/ibm-cp4a-operator-catalog unchanged
catalogsource.operators.coreos.com/ibm-opencontent-flink unchanged
catalogsource.operators.coreos.com/ibm-cs-opensearch-catalog unchanged
catalogsource.operators.coreos.com/ibm-cert-manager-catalog unchanged
catalogsource.operators.coreos.com/ibm-licensing-catalog unchanged
catalogsource.operators.coreos.com/ibm-cs-install-catalog-v4-9-0 unchanged
catalogsource.operators.coreos.com/bts-operator-v3-35-1 unchanged
catalogsource.operators.coreos.com/ibm-iam-operator-catalog-4-8-0 unchanged
catalogsource.operators.coreos.com/ibm-zen-operator-catalog-6-0-4 unchanged
catalogsource.operators.coreos.com/ibm-events-operator-catalog unchanged
catalogsource.operators.coreos.com/cloud-native-postgresql-catalog unchanged
catalogsource.operators.coreos.com/ibm-fncm-operator-catalog unchanged
IBM Operator Catalog source updated!

[INFO] Waiting for CP4BA Operator Catalog pod initialization

[INFO] CP4BA Operator Catalog is running...
ibm-cp4a-operator-catalog-275lq                                   1/1   Running     0     86m
Found operator group
NAME                              AGE
ibm-cp4a-operator-catalog-group   79m
subscription.operators.coreos.com/ibm-cp4a-operator-catalog-subscription unchanged
CP4BA Operator Subscription Created!


[INFO] Waiting for CP4BA operator pod initialization

CP4BA operator is running...
ibm-cp4a-operator-6db7f559f4-m2ltm


[INFO] Waiting for CP4BA Content operator pod initialization

CP4BA Content operator is running...
ibm-content-operator-6b86df6c47-ndlcr


Label the default namespace to allow network policies to open traffic to the ingress controller using a namespaceSelector...namespace/default not labeled
Done

Storage classes are needed to run the deployment script. For the Starter deployment scenario, you may use one (1) storage class.  For an Production deployment, the deployment script will ask for three (3) storage classes to meet the slow, medium, and fast storage for the configuration of CP4BA components.  If you don't have three (3) storage classes, you can use the same one for slow, medium, or fast.  Note that you can get the existing storage class(es) in the environment by running the following command: oc get storageclass. Take note of the storage classes that you want to use for deployment.
NAME                   PROVISIONER                                                     RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
nfs-client (default)   cluster.local/nfs-provisioner-nfs-subdir-external-provisioner   Delete          Immediate              true                   34d
thin-csi               csi.vsphere.vmware.com                                          Delete          WaitForFirstConsumer   true                   36d
```

#### Known Issue: False-Negative LDAP Group Validation (cp4a-prerequisites.sh)

When validating a directory that utilizes custom group structures or non-default schema mappings for your Cloud Pak for Business Automation deployment, you may encounter a false-negative validation failure during the pre-flight checks. 

**What is the bug?**  
The `cp4a-prerequisites.sh` validation script relies on a compiled Java utility called `LdapTest.jar` to verify directory connectivity. While your `cp4ba_LDAP.property` file contains the correct mapping overrides (such as `LDAP_GROUP_MEMBERSHIP_SEARCH_FILTER` and `LDAP_GROUP_MEMBER_ID_MAP`), the underlying bash wrapper script fails to pass these specific arguments to the Java executable. Consequently, the Java tool falls back to its default schema parsing rules. If your directory groups deviate from these hardcoded defaults, the utility fails to find the expected attributes and incorrectly flags the group as invalid.

**What you will see in the output:**  
The script will successfully connect to the directory and authenticate your user, but it will fail the group validation phase. Your console output will look similar to this:

```text
[✔] Connected to LDAP "..." using BindDN:"" successfuly, PASSED!

LDAP Users Summary
---------------------------------------------------------
   LDAP User Name    | Valid LDAP User | Authentication
---------------------------------------------------------
      bawadmin       | true            | true
---------------------------------------------------------

LDAP Groups Summary
----------------------------------------
  LDAP Group Name    | Valid LDAP Group
----------------------------------------
     bawadmins       | false
----------------------------------------

1. The group bawadmins is not a valid LDAP group.
```

**Is it safe to continue?**  
**Yes, it is entirely safe to proceed.** You can safely ignore this specific group failure and continue with generating your Custom Resource and initiating the deployment. 

The `LdapTest.jar` utility is strictly a local pre-flight helper tool and does not gate or block the Operator Lifecycle Manager installation. The actual CP4BA runtime engines (WebSphere Liberty) running inside your OpenShift cluster will bypass this helper script entirely, read your configurations directly, and flawlessly map your custom groups during pod initialization.


#### Known Issue: Git Bash Syntax Errors During LDAP SSL Validation

**The Issue**  
When running the `cp4a-prerequisites.sh` validation script from a Windows workstation using Git Bash, you may encounter fatal syntax errors or `sudo` command failures. The console output typically shows an `error: unexpected argument '-s' found`, immediately followed by bash profile syntax errors complaining about unexpected tokens like `(`.

**When It Occurs**  
This occurs specifically when executing the pre-flight checks from a Windows environment with `LDAP_SSL_ENABLED="true"` (or `"yes"`) defined in your LDAP properties file.

**The Root Cause**  
The IBM prerequisite wrapper script (`helper/verification/ldap/cp4a-verification.sh`) was authored with the strict assumption that it will be executed on a Linux bastion host. Inside the SSL validation block, the script attempts to forcefully append the default IBM Java directory to the system path using a Linux-specific command:
`sudo -s export PATH="/opt/ibm/java/jre/bin/:$PATH"... >> ~/.bashrc`

Git Bash on Windows cannot process this `sudo -s` command correctly. Furthermore, because standard Windows `$PATH` variables contain parentheses (such as `C:\Program Files (x86)`), injecting the unquoted Windows path directly into your local `~/.bashrc` file corrupts the bash profile, causing immediate and cascading syntax errors.

**How to Handle It**  
If you are orchestrating the deployment from a Windows workstation, you must manually patch the script and clean your local environment:

1. **Patch the Verification Script:** Open the `helper/verification/ldap/cp4a-verification.sh` file and locate the SSL validation block (search for `if [[ $ldap_ssl == "true"`). Find the line beginning with `sudo -s export PATH...` and comment it out by placing a `#` at the start of the line.
2. **Clean Your Bash Profile:** Open your local Git Bash profile (e.g., `nano ~/.bashrc`) and delete the corrupted `PATH=` line that the script injected at the bottom of the file. Save and exit.
3. **Verify Local Java:** Ensure that a valid Java JRE (specifically the `keytool` executable) is already available in your native Windows system path. The script relies on `keytool` to generate a temporary truststore from your provided certificate. Once the failing `sudo` command is bypassed, the local Windows Java installation will execute the truststore generation perfectly.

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