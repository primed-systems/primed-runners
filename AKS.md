# Azure Pipelines agents on AKS

> **Not on sale yet.** This page is published ahead of the Marketplace offer.

This application runs your Azure Pipelines jobs in an Azure Kubernetes Service (AKS) cluster you
already have. Each queued job gets a new pod. The pod registers one agent, runs one job and exits.

## Before you install

You need:

- **An AKS cluster** that uses a managed identity, with the KEDA add-on on. It needs a Linux amd64
  node pool whose nodes have more than 2 vCPUs: each agent requests 2 CPU cores and 4 GiB of memory.

  ```sh
  az aks update --resource-group RESOURCE_GROUP --name CLUSTER --enable-keda
  ```

- **An agent pool of its own.** In Azure DevOps, open **Organization settings**, **Agent pools**,
  **Add pool**, and choose **Self-hosted**. In the pool's **Settings**, turn off **Allow agents in this
  pool to automatically update**. Use the pool for these agents only.
- **A personal access token** with the scope **Agent Pools (Read & manage)**, from a user who is an
  Administrator of that pool.
- **Enough parallel jobs.** Azure DevOps limits how many self-hosted jobs your organization runs at
  once. See **Organization settings**, **Parallel jobs**.

## 1. Store the token in the cluster

Run this in Bash, connected to the cluster. It asks for the token, shows nothing while you paste,
and keeps the token off the command line.

```sh
kubectl create namespace primed-agents
( read -rsp 'Token: ' pat && printf %s "$pat" |
  kubectl create secret generic primed-pat --namespace primed-agents --from-file=pat=/dev/stdin )
```

## 2. Install

Open the offer in the Azure portal, select **Create**, and fill in the form:

| Field | Value |
|---|---|
| AKS cluster | The cluster above |
| Extension name | A short name, for example `ci`. The agents are named `primed-ci-...` |
| Namespace | `primed-agents` |
| Organization URL | `https://dev.azure.com/YOUR_ORGANIZATION` |
| Agent pool | The pool's name |
| PAT Secret name and key | `primed-pat` and `pat` |
| Warm agents | How many idle agents to keep ready, 1 or more |
| Maximum agents | The most agents at once |

Do not use the same extension name twice on one pool: each installation would remove the other's
agents.

## 3. Run a job

Wait until the pool shows one agent online. The first one takes longer, because the node downloads the
image. Then name the pool in a pipeline:

```yaml
pool: YOUR_POOL
steps:
  - script: python3 --version && terraform version && az version
```

## What you pay for

You pay per CPU core that the running agents request, for each hour. Each agent requests 2 cores.
**Idle agents count**, and at least one always runs. Azure bills the cluster separately.

## What is in the image

Built and tested on Azure Kubernetes Service. Ubuntu 24.04 with Python 3.12 (pip, venv, pipx), Java 17, Node 24, PowerShell, Terraform,
Bicep, Azure CLI with the Azure DevOps extension, AzCopy, kubectl, Helm, Kustomize, kubelogin, GitHub
CLI, Git with Git LFS, jq, yq, ShellCheck and common Linux tools.

It has no Docker daemon, no C, C++ or Rust compiler, no .NET SDK, Go, Maven or Gradle, and no Azure
PowerShell (Az) modules. Jobs do not have root, so they can add only tools that install without it. The
agents do not run GitHub Actions jobs.

### Add npm or uv to a job

npm, npx and uv are not in the image. Add the step you need at the start of the job. Both need internet
access, and what they install lasts for that job only.

```yaml
steps:
- task: UseNode@1        # node, npm and npx, from nodejs.org
  inputs:
    version: '24.x'
- bash: pip install uv   # uv and uvx, from PyPI
```

## Security

- The job container never mounts the token's Secret and has no Kubernetes API token.
- A job can read its own agent's session key, and pods share their node's kernel. Use separate pools
  for jobs that must not trust each other.
- Jobs can reach the node's metadata endpoint unless your cluster blocks it.
- An identity that your jobs use to deploy to this cluster must have no rights in the agents'
  namespace.

## If no agent comes online

```sh
kubectl get scaledjob,pods --namespace primed-agents
kubectl describe scaledjob --namespace primed-agents
```

| What you see | Cause |
|---|---|
| `READY False`, and no agent pods | The Secret's name or key, the token, the pool name or the organization URL is wrong. After you fix it, KEDA retries by itself. |
| Pods stay in `Init:0/1` | The Secret's name or key does not match. |
| Pods end in `Init:Error` | The Secret's value is not one plain token. Create it again with the commands above. |
| Pods exit at once and are replaced | The token expired or lacks its scope, its user is not an Administrator of the pool, or the pool still updates agents automatically. The pod's log says which. |

## Remove

Open the cluster in the Azure portal, then **Extensions + applications**, select the extension and
uninstall it. This ends running jobs. Then delete the last offline agents, named
`primed-EXTENSION_NAME-...`, from the pool, and revoke the token.

## Support

Open an [issue](../../issues). Issues are public. For anything private, write to
support@primed-systems.com.
