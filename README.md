# rhoai-deploy-simple

Ansible playbooks to deploy Red Hat OpenShift AI (RHOAI) 3.4 with MCP Catalog and MCP Gateway on an OpenShift cluster. This is a lightweight, GPU-free deployment — no Model-as-a-Service, no GPU operators, no model serving infrastructure. It gets you the RHOAI dashboard, workbenches, and MCP tooling.

## Prerequisites

- OpenShift 4.x cluster with cluster-admin access
- `oc` CLI logged in to the target cluster
- Ansible with the `kubernetes.core` collection installed:
  ```bash
  ansible-galaxy collection install kubernetes.core
  ```
- Python `kubernetes` package:
  ```bash
  pip install kubernetes
  ```

## Setup

1. Copy the example inventory:
   ```bash
   cp ansible/inventory/example.yml ansible/inventory/my-cluster.yml
   ```

2. Fill in your cluster credentials in `ansible/inventory/my-cluster.yml`:
   ```bash
   # API server URL
   oc whoami --show-server

   # API token
   oc whoami -t
   ```

3. **If the cluster already has authentication configured**, skip this step and pass `-e configure_auth=false` when running `site.yml`. Otherwise, generate the htpasswd secret for user authentication:
   ```bash
   htpasswd -c -B -b /tmp/htpasswd admin1 YOUR_PASSWORD

   # Linux:
   base64 -w0 /tmp/htpasswd
   # macOS:
   base64 -i /tmp/htpasswd
   ```
   Paste the base64 output into `auth/htpasswd-secret.yaml`, replacing `REPLACE_ME`.

## Deploy

```bash
cd ansible
ansible-playbook site.yml -i inventory/my-cluster.yml              # add -e configure_auth=false if auth is already set up
ansible-playbook mcp-setup.yml -i inventory/my-cluster.yml
ansible-playbook model-catalog-setup.yml -i inventory/my-cluster.yml
```

## What each playbook does

**site.yml** -- Installs the RHOAI 3.4 operator, Node Feature Discovery (NFD), Authorino, and the web terminal operator. Creates required namespaces and deploys the DataScienceCluster custom resource.

**mcp-setup.yml** -- Installs the MCP Gateway Operator and creates an MCP Gateway instance with an `mcps` listener. Installs the MCP Lifecycle Operator. Optionally deploys MCP Catalog ConfigMaps for pre-configured tool definitions.

**model-catalog-setup.yml** -- Patches OdhDashboardConfig to enable Model Catalog UI features. Model deployment and MaaS subscription are disabled by default. Pass `-e deploy_model=true` to enable them if you add a GPU later.

## Customization

Tunable variables (timeouts, retry counts, feature flags) live in `ansible/group_vars/all.yml`. If GPU hardware is added to the cluster later, re-run the playbooks with `-e enable_gpu=true` to install GPU operators and enable model serving.
