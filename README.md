## Platform & AI engineer

**I design, build and document platforms that run for real: Kubernetes on bare metal with GitOps and IaC, MLOps and AI agents, and data spaces on Eclipse EDC.**
Diseño, construyo y documento plataformas: Kubernetes sobre bare metal con GitOps e IaC, MLOps y agentes de IA, y espacios de datos con EDC, que hoy son mi foco principal.

[📘 Casebook](https://teo-devops.github.io/platform-casebook/) · [💼 LinkedIn](https://www.linkedin.com/in/mateogilmartinez/) · [💚 Sponsor](https://github.com/sponsors/teo-devops) · [🧪 dataspace-labs](https://github.com/dataspace-labs)

| Línea | Lo que puedo demostrar | Dónde |
|---|---|---|
| **Plataforma** | Clústeres Kubernetes y Proxmox desde bare metal, con GitOps, IaC, backups probados y cambios reales escritos como informes de auditoría | [platform-casebook](https://github.com/teo-devops/platform-casebook) · [platform-proxmox](https://github.com/teo-devops/platform-proxmox) · [pve-platform-iac](https://github.com/teo-devops/pve-platform-iac) · [Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs) |
| **IA y MLOps** | Agentes declarativos con MCP y A2A, y un ciclo de reentrenamiento continuo cerrado sobre GitOps | [agent-platform](https://github.com/teo-devops/agent-platform) · [mlops-ct-platform](https://github.com/teo-devops/mlops-ct-platform) |
| **Espacios de datos** | Una plataforma EDC completa (identidad DCP, tres vías de datos, catálogo federado) que se levanta con un comando, y un TCK propio de interoperabilidad | [dataspace-labs](https://github.com/dataspace-labs) · dataspace-tck |

`Kubernetes` · `Argo CD` · `Cilium` · `Terraform` · `Ansible` · `Proxmox` · `MLflow` · `MCP` · `EDC` · `DSP` · `DCP` · `Go` · `Java` · `Python` · MSc Big Data & AI (en curso)

---

### 🌐 En foco: una plataforma de dataspaces, de la base de EDC al dato que llega

Una plataforma propia sobre [Eclipse Dataspace Components](https://github.com/eclipse-edc): parte de los forks públicos de EDC y añade las adaptaciones, la infraestructura y la puesta en marcha.

| Pieza | Qué aporta |
|---|---|
| **Base EDC congelada** | [Connector](https://github.com/teo-devops/Connector) e [IdentityHub](https://github.com/teo-devops/IdentityHub), reproducibles desde un tag de git |
| **Runtimes** | Control plane, IdentityHub y emisor de credenciales, una imagen cada uno |
| **Data planes en Go** | Envoy Gateway (PULL) y Bento (PUSH y PULL) sobre Data Plane Signaling |
| **dsgen** | Un dataspace completo a partir de un único YAML |
| **dataspace-tck** | Prueba tu conector sin montar otro: protocolo, credenciales y que el dato llega entero |
| **GitOps** | Cada pieza es un workload de Argo CD sobre [Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs) |

`Go` · `Java` · `Python` · `Kubernetes` · `Argo CD` · `DSP 2025-1` · `DCP`

<details>
<summary><b>dataspace-tck</b>: probar un conector de dataspace sin montar otro al lado</summary>

- Entra en el dataspace con **identidad propia** (`did:web` y credenciales DCP) y hace de consumidor o de proveedor de tu conector.
- Comprueba el protocolo, las credenciales, la negociación y la transferencia PULL/PUSH, y que **el dato llega entero y deja de llegar al terminar**.
- Web guiada, CLI con informe JUnit para CI y API. **No guarda datos** ni muestra secretos.

*Es una comprobación de interoperabilidad, no un TCK oficial: no está afiliado a la Eclipse Foundation, IDSA ni DSSC.*

</details>

### 💚 Apoya el trabajo o trabaja conmigo

- **[GitHub Sponsors](https://github.com/sponsors/teo-devops)** paga el servidor del TCK y el tiempo para seguir las versiones de DSP y DCP. Desde 15 $/mes tienes acceso a **dataspace-labs**: espacios de datos reproducibles en kind (EDC, identidad DCP y las tres vías de datos) y los casos nuevos del TCK antes de que sean públicos. El dinero nunca cambia lo que comprueba el TCK.
- **Consultoría con alcance y precio cerrados:** revisión de plataforma (Kubernetes, GitOps, IaC, backups), revisión de MLOps o de plataformas de agentes, comprobación de interoperabilidad de un conector, revisión de arquitectura de un espacio de datos y talleres prácticos. Sin guardias ni bolsas de horas. Escríbeme por [LinkedIn](https://www.linkedin.com/in/mateogilmartinez/).

---

### Destacados

- **[platform-casebook](https://github.com/teo-devops/platform-casebook)** — Real platform-engineering changes (Kubernetes, bare metal, Proxmox, IaC, MLOps) written as audit and consulting reports, with runbooks and labs to repeat them.
- **[platform-proxmox](https://github.com/teo-devops/platform-proxmox)** — From bare metal to a Proxmox VE cluster of 2..N nodes with one Ansible inventory: unattended install, ZFS, network with rollback, cluster, QDevice, backups. Beta.
- **[pve-platform-iac](https://github.com/teo-devops/pve-platform-iac)** — GitOps self-service VMs for in-house teams on Proxmox VE: YAML requests → reviewed PR → Terraform (bpg/proxmox) + Ansible. Beta.
- **[agent-platform](https://github.com/teo-devops/agent-platform)** — Agentes declarativos (un agent.yaml) sobre ADK, LangGraph y LangChain; MCP, A2A, kagent y MLflow como backend de AgentOps
- **[mlops-ct-platform](https://github.com/teo-devops/mlops-ct-platform)** — Tool-agnostic MLOps platform demonstrating a closed continuous-training loop on kind (GitOps, registry, serving, drift-driven retraining)
- **[Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs)** — Plano de control GitOps multi-tenant con Argo CD sobre Kubernetes bare-metal

### Repositorios por área

Cada área es un topic filtrable y una lista navegable.

| Área | Repos | Explorar |
|---|---|---|
| 🌐 **Dataspaces** | 2 | [lista](https://github.com/stars/teo-devops/lists/dataspaces) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-dataspaces&type=repositories) |
| ☸️ **Kubernetes y plataforma** | 5 | [lista](https://github.com/stars/teo-devops/lists/kubernetes) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-kubernetes&type=repositories) |
| 🏗️ **IaC** | 3 | [lista](https://github.com/stars/teo-devops/lists/iac) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-iac&type=repositories) |
| 🏠 **Homelab** | 1 | [lista](https://github.com/stars/teo-devops/lists/homelab) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-homelab&type=repositories) |
| 🤖 **AI Engineering** | 4 | [lista](https://github.com/stars/teo-devops/lists/ai-engineering) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-ai-engineering&type=repositories) |
| 📈 **ML y MLOps** | 7 | [lista](https://github.com/stars/teo-devops/lists/mlops) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-mlops&type=repositories) |
| 🗄️ **Data Engineering** | 5 | [lista](https://github.com/stars/teo-devops/lists/data-engineering) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-data-engineering&type=repositories) |
| 🔧 **DevOps** | 4 | [lista](https://github.com/stars/teo-devops/lists/devops) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-devops&type=repositories) |
| 🧪 **Testing** | 3 | [lista](https://github.com/stars/teo-devops/lists/testing) · [topic](https://github.com/search?q=user%3Ateo-devops%20topic%3Aarea-testing&type=repositories) |

<details>
<summary><b>🌐 Dataspaces</b> — 2 repos</summary>

Una plataforma de dataspace con la base de [Eclipse Dataspace Components](https://github.com/eclipse-edc)
**congelada**: cada imagen se construye contra una copia inmutable de EDC derivada del tag de git,
y un escenario MVD reproducible sobre KinD y Argo CD con dos vías de datos (Envoy Gateway PULL,
Bento PUSH) que hablan Data Plane Signaling.

| Repo | Stack | Qué es |
|---|---|---|
| [Connector](https://github.com/teo-devops/Connector) *(fork)* | `eclipse-edc` · `java` | Fork de eclipse-edc/Connector con la base congelada en freeze/v1.0.0-RC1-1: versión derivada del tag de git, autodoc y firma adaptados |
| [IdentityHub](https://github.com/teo-devops/IdentityHub) *(fork)* | `eclipse-edc` · `java` | Fork de eclipse-edc/IdentityHub con la base congelada en freeze/v1.0.0-RC1-1: misma derivación de versión que el Connector |

El resto de la plataforma —umbrella con los paquetes Maven congelados, launchers, data planes
en Go, el generador dsgen y sus MVP, el TCK de interoperabilidad, freezer y skills de agente— está
**en privado**. Los patrocinadores tienen labs reproducibles de la plataforma en **dataspace-labs**.

</details>

<details>
<summary><b>☸️ Kubernetes y plataforma</b> — 5 repos</summary>

Clústeres que se operan de verdad: GitOps con Argo CD, backups con restauración probada, observabilidad, y los cambios reales escritos como casos de auditoría.

| Repo | Stack | Qué es |
|---|---|---|
| [Argo-cd-Labs](https://github.com/teo-devops/Argo-cd-Labs) | `argocd` · `continuous-delivery` · `gitops` | Plano de control GitOps multi-tenant con Argo CD sobre Kubernetes bare-metal |
| [jaeger-operator-kubernetes](https://github.com/teo-devops/jaeger-operator-kubernetes) | `jaeger` · `observability` · `operator` | Distributed tracing en Kubernetes con el Jaeger Operator |
| [kafka-strimizi-k8s](https://github.com/teo-devops/kafka-strimizi-k8s) | `kafka` · `operator` · `streaming` | Kafka sobre Kubernetes con el operador Strimzi |
| [Kubernetes-Backup-Tool](https://github.com/teo-devops/Kubernetes-Backup-Tool) | `backup` · `disaster-recovery` · `minio` | Despliegue de Velero en cualquier cluster Kubernetes con MinIO externo como backend S3 |
| [platform-casebook](https://github.com/teo-devops/platform-casebook) | `cilium` · `devops` · `infrastructure-as-code` | Real platform-engineering changes (Kubernetes, bare metal, Proxmox, IaC, MLOps) written as audit and consulting reports, with runbooks and labs to repeat them. |

</details>

<details>
<summary><b>🏗️ IaC</b> — 3 repos</summary>

De bare metal a un clúster Proxmox con un inventario de Ansible, y VMs de autoservicio por PR con Terraform.

| Repo | Stack | Qué es |
|---|---|---|
| [azure-infra](https://github.com/teo-devops/azure-infra) | `ansible` · `azure` · `hcl` | Infraestructura Azure con Terraform y provisioning con Ansible |
| [platform-proxmox](https://github.com/teo-devops/platform-proxmox) | `ansible` · `bare-metal` · `homelab` | From bare metal to a Proxmox VE cluster of 2..N nodes with one Ansible inventory: unattended install, ZFS, network with rollback, cluster, QDevice, backups. Beta. |
| [pve-platform-iac](https://github.com/teo-devops/pve-platform-iac) | `ansible` · `github-actions` · `gitops` | GitOps self-service VMs for in-house teams on Proxmox VE: YAML requests → reviewed PR → Terraform (bpg/proxmox) + Ansible. Beta. |

</details>

<details>
<summary><b>🏠 Homelab</b> — 1 repos</summary>

Laboratorios en casa sobre hardware propio, construidos por fases y explicados para aprender:
del sistema operativo a GitOps, con cada decisión de diseño documentada.

| Repo | Stack | Qué es |
|---|---|---|
| [rpi-k3s-homelab](https://github.com/teo-devops/rpi-k3s-homelab) | `ansible` · `cilium` · `fluxcd` | Clúster K3s educativo sobre 3 Raspberry Pi distintas (8/4/2 GB): Ansible, Cilium, Flux, SOPS y una guía paso a paso en español |

</details>

<details>
<summary><b>🤖 AI Engineering</b> — 4 repos</summary>

Agentes de IA como plataforma: declarativos, con MCP y A2A, observables y desplegados en Kubernetes.

| Repo | Stack | Qué es |
|---|---|---|
| [adk-agent-workflow](https://github.com/teo-devops/adk-agent-workflow) | `ai-agents` · `gemini` · `google-adk` | Labs de Google ADK: de un agente simple a workflows deterministas y multi-agente |
| [agent-platform](https://github.com/teo-devops/agent-platform) | `a2a` · `agentops` · `ai-agents` | Agentes declarativos (un agent.yaml) sobre ADK, LangGraph y LangChain; MCP, A2A, kagent y MLflow como backend de AgentOps |
| [kagent](https://github.com/teo-devops/kagent) *(fork)* | `ai-agents` · `kubernetes` | Cloud Native Agentic AI | Discord: https://bit.ly/kagentdiscord |
| [mcp_pg_admin_docker](https://github.com/teo-devops/mcp_pg_admin_docker) | `docker` · `mcp` · `model-context-protocol` | Lab dockerizado de PostgreSQL y pgAdmin para ensenar integracion via Model Context Protocol |

**En privado: studio-agents** — una plataforma de producción audiovisual multi-agente. Un brief entra y un
equipo de agentes con Claude Agent SDK (dirección, montaje, color, sonido, grafismo, IA generativa, copy y QA)
lo convierte en vídeos listos para cada red social, con personas aprobando en cada paso. Temporal coordina,
el material vive en capas bronze/silver/gold sobre lakeFS y el montaje se entrega como OpenTimelineIO.

</details>

<details>
<summary><b>📈 ML y MLOps</b> — 7 repos</summary>

Del notebook al ciclo de reentrenamiento continuo: tracking, registro, serving y detección de deriva.

| Repo | Stack | Qué es |
|---|---|---|
| [book_app.ai](https://github.com/teo-devops/book_app.ai) | `jupyter` · `machine-learning` · `python` | Proyecto de ML sobre libros: notebooks de exploracion y codigo fuente en src |
| [fashion_app_cnn](https://github.com/teo-devops/fashion_app_cnn) | `cnn` · `computer-vision` · `deep-learning` | Clasificacion de imagenes de moda con redes convolucionales |
| [LaSalle_Estadistica](https://github.com/teo-devops/LaSalle_Estadistica) *(fork)* | `jupyter` · `python` · `statistics` | Cuadernos de Estadística del Máster en Big Data (La Salle): ocho sesiones y prácticas en Python |
| [mlops-ct-platform](https://github.com/teo-devops/mlops-ct-platform) | `argo-workflows` · `argocd` · `continuous-training` | Tool-agnostic MLOps platform demonstrating a closed continuous-training loop on kind (GitOps, registry, serving, drift-driven retraining) |
| [NYC-Spark-Mobility](https://github.com/teo-devops/NYC-Spark-Mobility) | `docker` · `medallion-architecture` · `mlflow` | Lab distribuido NYC Taxi con arquitectura medallion, Spark 3.5 y tracking en MLflow |
| [spark_ML](https://github.com/teo-devops/spark_ML) | `jupyter` · `machine-learning` · `mllib` | Machine learning distribuido con Spark MLlib en notebooks |
| [taxi-app-ai](https://github.com/teo-devops/taxi-app-ai) | `eda` · `machine-learning` · `streamlit` | Analisis end-to-end del dataset NYC TLC con XGBoost y demo en Streamlit |

</details>

<details>
<summary><b>🗄️ Data Engineering</b> — 5 repos</summary>

| Repo | Stack | Qué es |
|---|---|---|
| [cluster-hadoop-docker](https://github.com/teo-devops/cluster-hadoop-docker) | `big-data` · `cluster` · `docker` | Cluster Hadoop multi-nodo dockerizado para labs de Big Data |
| [cluster-spark-docker](https://github.com/teo-devops/cluster-spark-docker) | `big-data` · `cluster` · `docker` | Cluster Spark dockerizado con notebooks para procesamiento distribuido |
| [kafka-producer](https://github.com/teo-devops/kafka-producer) | `kafka` · `producer` · `python` | Productor Kafka en Python para alimentar el lab de Strimzi |
| [Mongo_DB](https://github.com/teo-devops/Mongo_DB) | `mongodb` · `nosql` · `python` | Labs de MongoDB: modelado NoSQL y consultas desde Python |
| [Mysql-sqoop-Docker](https://github.com/teo-devops/Mysql-sqoop-Docker) | `data-ingestion` · `docker` · `hdfs` | Ingesta de MySQL a HDFS con Apache Sqoop sobre Docker |

</details>

<details>
<summary><b>🔧 DevOps</b> — 4 repos</summary>

| Repo | Stack | Qué es |
|---|---|---|
| [Jenkins](https://github.com/teo-devops/Jenkins) *(fork)* | `ci-cd` · `jenkins` · `testing` | Proyecto DevOps and Cloud (UNIR): unit, service y performance testing en pipeline Jenkins |
| [minIO-docker](https://github.com/teo-devops/minIO-docker) | `docker` · `minio` · `object-storage` | Stack MinIO dockerizado como almacenamiento S3 compatible para labs |
| [nginx-crash-course](https://github.com/teo-devops/nginx-crash-course) | `load-balancing` · `nginx` · `reverse-proxy` | Curso practico de Nginx: reverse proxy, load balancing y TLS |
| [todo-list-aws](https://github.com/teo-devops/todo-list-aws) | `aws` · `ci-cd` · `jenkins` | API ToDo serverless en AWS SAM con pipelines CI/CD en Jenkins |

</details>

<details>
<summary><b>🧪 Testing</b> — 3 repos</summary>

| Repo | Stack | Qué es |
|---|---|---|
| [orange_e2e_testing](https://github.com/teo-devops/orange_e2e_testing) | `docker` · `e2e-testing` · `mysql` | Entorno OrangeHRM con Docker Compose para pruebas end-to-end |
| [performance-testing](https://github.com/teo-devops/performance-testing) | `docker` · `k6` · `load-testing` | API Node/Express/MongoDB dockerizada para pruebas de carga con K6 |
| [unit-testing-fizzbuzz](https://github.com/teo-devops/unit-testing-fizzbuzz) | `javascript` · `jest` · `kata` | Kata FizzBuzz con TDD y pruebas unitarias en JavaScript |

</details>

<sub>Índice generado por <code>scripts/generar_readme.py</code> desde los topics <code>area-*</code> de cada repo. No se edita a mano.</sub>
