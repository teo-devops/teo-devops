## Platform & AI engineer

**I design, build and document platforms that run for real: Kubernetes on bare metal with GitOps and IaC, MLOps and AI agents, and data spaces on Eclipse EDC, my main focus today.**

[📘 Casebook](https://teo-devops.github.io/platform-casebook/) · [💼 LinkedIn](https://www.linkedin.com/in/mateogilmartinez/) · [💚 Sponsor](https://github.com/sponsors/teo-devops) · [🧪 dataspace-labs](https://github.com/dataspace-labs)

| Line | What I can show | Where |
|---|---|---|
| **Platform** | Kubernetes and Proxmox clusters from bare metal, with GitOps, IaC, tested backups and real changes written up as audit reports | [platform-casebook](https://github.com/teo-devops/platform-casebook) · [platform-proxmox](https://github.com/teo-devops/platform-proxmox) · [pve-platform-iac](https://github.com/teo-devops/pve-platform-iac) · [Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs) |
| **Agentic AI** | ReelCrew: an end-to-end, open-source platform where a crew of agents turns a brief into social videos, with people approving every step | [reelcrew](https://github.com/teo-devops/reelcrew) |
| **AI and MLOps** | Declarative agents with MCP and A2A, and a closed continuous-training loop on GitOps | [agent-platform](https://github.com/teo-devops/agent-platform) · [mlops-ct-platform](https://github.com/teo-devops/mlops-ct-platform) |
| **Data spaces** | A complete EDC platform (DCP identity, three data paths, federated catalog) that comes up with one command, and my own interoperability TCK | [dataspace-labs](https://github.com/dataspace-labs) · [dataspace-tck](https://github.com/teo-devops/dataspace-tck) |

`Kubernetes` · `Argo CD` · `Cilium` · `Terraform` · `Ansible` · `Proxmox` · `MLflow` · `MCP` · `EDC` · `DSP` · `DCP` · `Go` · `Java` · `Python` · MSc in Big Data & AI (in progress)

---

### 🌐 In focus: a data space platform, from the EDC base to the data that arrives

My own platform on [Eclipse Dataspace Components](https://github.com/eclipse-edc): it starts from the public EDC forks and adds the adaptations, the infrastructure and the deployment.

| Piece | What it brings |
|---|---|
| **Frozen EDC base** | [Connector](https://github.com/teo-devops/Connector) and [IdentityHub](https://github.com/teo-devops/IdentityHub), reproducible from a git tag |
| **Runtimes** | Control plane, IdentityHub and credential issuer, one image each |
| **Data planes in Go** | Envoy Gateway (PULL) and Bento (PUSH and PULL) over Data Plane Signaling |
| **dsgen** | A complete data space from a single YAML file |
| **[dataspace-tck](https://github.com/teo-devops/dataspace-tck)** | Test your connector without deploying a second one: protocol, credentials, and the data arriving whole |
| **GitOps** | Every piece is an Argo CD workload on [Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs) |

`Go` · `Java` · `Python` · `Kubernetes` · `Argo CD` · `DSP 2025-1` · `DCP`

<details>
<summary><b>dataspace-tck</b>: test a data space connector without deploying another one next to it</summary>

- It joins the data space with **its own identity** (`did:web` and DCP credentials) and acts as the consumer or the provider of your connector.
- It checks the protocol, the credentials, the negotiation and the PULL/PUSH transfer, and that **the data arrives whole and stops arriving when the transfer ends**.
- Guided web UI, a CLI with a JUnit report for CI, and an API. **It keeps no data** and shows no secrets.

*An interoperability check, not an official TCK: not affiliated with the Eclipse Foundation, IDSA or DSSC.*

</details>

### 💚 Support the work

- **[GitHub Sponsors](https://github.com/sponsors/teo-devops)** pays for the TCK's server and the time to keep up with DSP and DCP. From $15/month you get access to **dataspace-labs**: reproducible data spaces in kind (EDC, DCP identity, three data paths) and new TCK cases before they are public. Money never changes what the TCK checks.

---

### Destacados

- **[dataspace-tck](https://github.com/teo-devops/dataspace-tck)** — Interoperability check for data space connectors: joins the data space as a participant and tests DSP 2025-1, DCP and data transfers, with evidence and nothing retained. Not an official TCK.
- **[platform-casebook](https://github.com/teo-devops/platform-casebook)** — Real platform-engineering changes (Kubernetes, bare metal, Proxmox, IaC, MLOps) written as audit and consulting reports, with runbooks and labs to repeat them.
- **[platform-proxmox](https://github.com/teo-devops/platform-proxmox)** — From bare metal to a Proxmox VE cluster of 2..N nodes with one Ansible inventory: unattended install, ZFS, network with rollback, cluster, QDevice, backups. Beta.
- **[pve-platform-iac](https://github.com/teo-devops/pve-platform-iac)** — GitOps self-service VMs for in-house teams on Proxmox VE: YAML requests → reviewed PR → Terraform (bpg/proxmox) + Ansible. Beta.
- **[agent-platform](https://github.com/teo-devops/agent-platform)** — Declarative agents (one agent.yaml) on ADK, LangGraph and LangChain; MCP, A2A, kagent and MLflow as the AgentOps backend
- **[mlops-ct-platform](https://github.com/teo-devops/mlops-ct-platform)** — Tool-agnostic MLOps platform demonstrating a closed continuous-training loop on kind (GitOps, registry, serving, drift-driven retraining)
- **[Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs)** — Multi-tenant GitOps control plane with Argo CD on bare-metal Kubernetes

### Repositories by area

Each area is a filterable topic and a browsable list.

| Area | Repos | Browse |
|---|---|---|
| 🌐 **Data spaces** | 3 | [list](https://github.com/stars/teo-devops/lists/dataspaces) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-dataspaces&type=repositories) |
| ☸️ **Kubernetes and platform** | 5 | [list](https://github.com/stars/teo-devops/lists/kubernetes) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-kubernetes&type=repositories) |
| 🏗️ **IaC** | 3 | [list](https://github.com/stars/teo-devops/lists/iac) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-iac&type=repositories) |
| 🏠 **Homelab** | 1 | [list](https://github.com/stars/teo-devops/lists/homelab) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-homelab&type=repositories) |
| 🤖 **AI engineering** | 4 | [list](https://github.com/stars/teo-devops/lists/ai-engineering) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-ai-engineering&type=repositories) |
| 🧠 **Agentic AI** | 1 | [list](https://github.com/stars/teo-devops/lists/agentic-ai) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-agentic-ai&type=repositories) |
| 📈 **ML and MLOps** | 7 | [list](https://github.com/stars/teo-devops/lists/mlops) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-mlops&type=repositories) |
| 🗄️ **Data engineering** | 5 | [list](https://github.com/stars/teo-devops/lists/data-engineering) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-data-engineering&type=repositories) |
| 🔧 **DevOps** | 4 | [list](https://github.com/stars/teo-devops/lists/devops) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-devops&type=repositories) |
| 🧪 **Testing** | 3 | [list](https://github.com/stars/teo-devops/lists/testing) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-testing&type=repositories) |

<details>
<summary><b>🌐 Data spaces</b> — 3 repos</summary>

A data space platform on a **frozen** [Eclipse Dataspace Components](https://github.com/eclipse-edc) base:
every image is built against an immutable copy of EDC derived from a git tag, and a reproducible
scenario runs on kind and Argo CD with data paths that speak Data Plane Signaling.

| Repo | Stack | What it is |
|---|---|---|
| [Connector](https://github.com/teo-devops/Connector) *(fork)* | `eclipse-edc` · `java` | Fork of eclipse-edc/Connector with the base frozen at freeze/v1.0.0-RC1-1: version derived from the git tag, adapted autodoc and signing |
| [dataspace-tck](https://github.com/teo-devops/dataspace-tck) | `argocd` · `dataspace-protocol` · `dcp` | Interoperability check for data space connectors: joins the data space as a participant and tests DSP 2025-1, DCP and data transfers, with evidence and nothing retained. Not an official TCK. |
| [IdentityHub](https://github.com/teo-devops/IdentityHub) *(fork)* | `eclipse-edc` · `java` | Fork of eclipse-edc/IdentityHub with the base frozen at freeze/v1.0.0-RC1-1: same version derivation as the Connector |

The rest of the platform (the umbrella with the frozen Maven packages, launchers, Go data planes,
the dsgen generator and its scenarios, the freezer and agent skills) is
**private**. Sponsors get reproducible labs of the platform in **dataspace-labs**.

</details>

<details>
<summary><b>☸️ Kubernetes and platform</b> — 5 repos</summary>

Clusters run for real: GitOps with Argo CD, backups with tested restores, observability, and real changes written up as audit cases.

| Repo | Stack | What it is |
|---|---|---|
| [Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs) | `argocd` · `continuous-delivery` · `gitops` | Multi-tenant GitOps control plane with Argo CD on bare-metal Kubernetes |
| [jaeger-operator-kubernetes](https://github.com/teo-devops/jaeger-operator-kubernetes) | `jaeger` · `observability` · `operator` | Distributed tracing on Kubernetes with the Jaeger Operator |
| [kafka-strimizi-k8s](https://github.com/teo-devops/kafka-strimizi-k8s) | `kafka` · `operator` · `streaming` | Kafka on Kubernetes with the Strimzi operator |
| [Kubernetes-Backup-Tool](https://github.com/teo-devops/Kubernetes-Backup-Tool) | `backup` · `disaster-recovery` · `minio` | Velero on any Kubernetes cluster, with an external MinIO as the S3 backend |
| [platform-casebook](https://github.com/teo-devops/platform-casebook) | `cilium` · `devops` · `infrastructure-as-code` | Real platform-engineering changes (Kubernetes, bare metal, Proxmox, IaC, MLOps) written as audit and consulting reports, with runbooks and labs to repeat them. |

</details>

<details>
<summary><b>🏗️ IaC</b> — 3 repos</summary>

From bare metal to a Proxmox cluster with one Ansible inventory, and self-service VMs by pull request with Terraform.

| Repo | Stack | What it is |
|---|---|---|
| [azure-infra](https://github.com/teo-devops/azure-infra) | `ansible` · `azure` · `hcl` | Azure infrastructure with Terraform and provisioning with Ansible |
| [platform-proxmox](https://github.com/teo-devops/platform-proxmox) | `ansible` · `bare-metal` · `homelab` | From bare metal to a Proxmox VE cluster of 2..N nodes with one Ansible inventory: unattended install, ZFS, network with rollback, cluster, QDevice, backups. Beta. |
| [pve-platform-iac](https://github.com/teo-devops/pve-platform-iac) | `ansible` · `github-actions` · `gitops` | GitOps self-service VMs for in-house teams on Proxmox VE: YAML requests → reviewed PR → Terraform (bpg/proxmox) + Ansible. Beta. |

</details>

<details>
<summary><b>🏠 Homelab</b> — 1 repos</summary>

Labs on my own hardware, built in phases and explained for learning: from the operating system
to GitOps, with every design decision written down.

| Repo | Stack | What it is |
|---|---|---|
| [rpi-k3s-homelab](https://github.com/teo-devops/rpi-k3s-homelab) | `ansible` · `cilium` · `fluxcd` | Teaching K3s cluster on 3 different Raspberry Pis (8/4/2 GB): Ansible, Cilium, Flux, SOPS and a step-by-step guide in Spanish |

</details>

<details>
<summary><b>🤖 AI engineering</b> — 4 repos</summary>

AI agents as a platform: declarative, with MCP and A2A, observable and deployed on Kubernetes.

| Repo | Stack | What it is |
|---|---|---|
| [adk-agent-workflow](https://github.com/teo-devops/adk-agent-workflow) | `ai-agents` · `gemini` · `google-adk` | Google ADK labs: from a simple agent to deterministic and multi-agent workflows |
| [agent-platform](https://github.com/teo-devops/agent-platform) | `a2a` · `agentops` · `ai-agents` | Declarative agents (one agent.yaml) on ADK, LangGraph and LangChain; MCP, A2A, kagent and MLflow as the AgentOps backend |
| [kagent](https://github.com/teo-devops/kagent) *(fork)* | `ai-agents` · `kubernetes` | Cloud Native Agentic AI | Discord: https://bit.ly/kagentdiscord |
| [mcp_pg_admin_docker](https://github.com/teo-devops/mcp_pg_admin_docker) | `docker` · `mcp` · `model-context-protocol` | Dockerized PostgreSQL and pgAdmin lab for teaching integration over the Model Context Protocol |

</details>

<details>
<summary><b>🧠 Agentic AI</b> — 1 repos</summary>

Products where a team of agents does real work end to end, with people approving the decisions that matter.

| Repo | Stack | What it is |
|---|---|---|
| [reelcrew](https://github.com/teo-devops/reelcrew) | `agentic-ai` · `ai-agents` · `claude-agent-sdk` | ReelCrew: plataforma agéntica end-to-end y open source para producir vídeo para redes sociales, del brief al master por red con personas aprobando cada hito |

**[ReelCrew](https://github.com/teo-devops/reelcrew)** *(Apache-2.0)*: an end-to-end agentic platform for social video.
A brief goes in, and a crew of agents built with the Claude Agent SDK (direction, production, editing,
colour, sound, graphics, voice, generative AI, copy and QA) turns it into a master for each network, with
people approving every creative milestone. Temporal orchestrates, media is versioned in bronze/silver/gold
layers on lakeFS, the edit is delivered as OpenTimelineIO and generation runs on your own GPU by default.

`Claude Agent SDK` · `MCP` · `Temporal` · `lakeFS` · `OpenTimelineIO` · `ComfyUI` · `ffmpeg` · `Next.js` · `Kubernetes`

</details>

<details>
<summary><b>📈 ML and MLOps</b> — 7 repos</summary>

From the notebook to the continuous-training loop: tracking, registry, serving and drift detection.

| Repo | Stack | What it is |
|---|---|---|
| [book_app.ai](https://github.com/teo-devops/book_app.ai) | `jupyter` · `machine-learning` · `python` | ML project on books: exploration notebooks and source code in src |
| [fashion_app_cnn](https://github.com/teo-devops/fashion_app_cnn) | `cnn` · `computer-vision` · `deep-learning` | Fashion image classification with convolutional neural networks |
| [LaSalle_Estadistica](https://github.com/teo-devops/LaSalle_Estadistica) *(fork)* | `jupyter` · `python` · `statistics` | Statistics notebooks from the MSc in Big Data (La Salle): eight sessions and exercises in Python |
| [mlops-ct-platform](https://github.com/teo-devops/mlops-ct-platform) | `argo-workflows` · `argocd` · `continuous-training` | Tool-agnostic MLOps platform demonstrating a closed continuous-training loop on kind (GitOps, registry, serving, drift-driven retraining) |
| [NYC-Spark-Mobility](https://github.com/teo-devops/NYC-Spark-Mobility) | `docker` · `medallion-architecture` · `mlflow` | Distributed NYC Taxi lab with a medallion architecture, Spark 3.5 and MLflow tracking |
| [spark_ML](https://github.com/teo-devops/spark_ML) | `jupyter` · `machine-learning` · `mllib` | Distributed machine learning with Spark MLlib in notebooks |
| [taxi-app-ai](https://github.com/teo-devops/taxi-app-ai) | `eda` · `machine-learning` · `streamlit` | End-to-end analysis of the NYC TLC dataset with XGBoost and a Streamlit demo |

</details>

<details>
<summary><b>🗄️ Data engineering</b> — 5 repos</summary>

| Repo | Stack | What it is |
|---|---|---|
| [cluster-hadoop-docker](https://github.com/teo-devops/cluster-hadoop-docker) | `big-data` · `cluster` · `docker` | Dockerized multi-node Hadoop cluster for Big Data labs |
| [cluster-spark-docker](https://github.com/teo-devops/cluster-spark-docker) | `big-data` · `cluster` · `docker` | Dockerized Spark cluster with notebooks for distributed processing |
| [kafka-producer](https://github.com/teo-devops/kafka-producer) | `kafka` · `producer` · `python` | Python Kafka producer that feeds the Strimzi lab |
| [Mongo_DB](https://github.com/teo-devops/Mongo_DB) | `mongodb` · `nosql` · `python` | MongoDB labs: NoSQL modelling and queries from Python |
| [Mysql-sqoop-Docker](https://github.com/teo-devops/Mysql-sqoop-Docker) | `data-ingestion` · `docker` · `hdfs` | MySQL to HDFS ingestion with Apache Sqoop on Docker |

</details>

<details>
<summary><b>🔧 DevOps</b> — 4 repos</summary>

| Repo | Stack | What it is |
|---|---|---|
| [Jenkins](https://github.com/teo-devops/Jenkins) *(fork)* | `ci-cd` · `jenkins` · `testing` | DevOps and Cloud project (UNIR): unit, service and performance testing in a Jenkins pipeline |
| [minIO-docker](https://github.com/teo-devops/minIO-docker) | `docker` · `minio` · `object-storage` | Dockerized MinIO stack as S3-compatible storage for labs |
| [nginx-crash-course](https://github.com/teo-devops/nginx-crash-course) | `load-balancing` · `nginx` · `reverse-proxy` | Hands-on Nginx course: reverse proxy, load balancing and TLS |
| [todo-list-aws](https://github.com/teo-devops/todo-list-aws) | `aws` · `ci-cd` · `jenkins` | Serverless ToDo API on AWS SAM with Jenkins CI/CD pipelines |

</details>

<details>
<summary><b>🧪 Testing</b> — 3 repos</summary>

| Repo | Stack | What it is |
|---|---|---|
| [orange_e2e_testing](https://github.com/teo-devops/orange_e2e_testing) | `docker` · `e2e-testing` · `mysql` | OrangeHRM environment with Docker Compose for end-to-end testing |
| [performance-testing](https://github.com/teo-devops/performance-testing) | `docker` · `k6` · `load-testing` | Dockerized Node/Express/MongoDB API for load testing with K6 |
| [unit-testing-fizzbuzz](https://github.com/teo-devops/unit-testing-fizzbuzz) | `javascript` · `jest` · `kata` | FizzBuzz kata with TDD and unit tests in JavaScript |

</details>

<sub>Index generated by <code>scripts/generar_readme.py</code> from each repo's <code>area-*</code> topic. Do not edit by hand.</sub>
