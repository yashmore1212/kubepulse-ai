# KubePulse AI 🚀
**AI-Driven Kubernetes Cluster Diagnostics, Workload Simulation & Monitoring Platform**

KubePulse AI is a full-stack cloud-native diagnostics platform that monitors live Kubernetes clusters, simulates resource stress workloads, and uses LLM-powered root-cause analysis to detect and troubleshoot pod failures (`CrashLoopBackOff`, `OOMKilled`, `ImagePullBackOff`) in real time.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    User[Developer / SRE] -->|Interacts| UI[ReactJS Dashboard]
    UI -->|REST API| API[Python FastAPI Backend]
    API -->|kubectl / Client API| K8s[(Kubernetes Cluster)]
    API -->|Executes| Scripts[Bash Stress & Diag Scripts]
    Scripts -->|Deploys Load Pods| K8s
    API -->|Sends Logs & Events| AI[LLM Diagnostics Engine]
    AI -->|Root Cause & YAML Fix| UI
```

---

## ✨ Key Features

* **Live Cluster Observability:** Inspect pod health, node status, container restarts, and namespace events through a clean React dashboard.
* **Automated Telemetry & Shell Integration:** Executes automated Bash/Shell wrappers around `kubectl` (`get pods`, `logs`, `describe`, `top`) to aggregate real-time cluster state.
* **AI Root-Cause Analysis & Remediation:** Parses crashing container logs and Kubernetes events using an LLM agent to diagnose failures and generate ready-to-apply YAML configuration fixes.
* **Cloud Workload Stress Simulator:** Built-in Bash automation (`simulate_load.sh`) to spin up ephemeral `stress-ng` pods, trigger controlled CPU/memory spikes (`OOMKilled`), and validate cluster resilience.
* **Secure Cloud-Native Deployment:** Containerized with multi-stage Dockerfiles and deployed with Kubernetes Role-Based Access Control (RBAC) for least-privilege cluster access.

---

## 🛠️ Tech Stack

* **Frontend:** ReactJS, JavaScript (ES6+), Tailwind CSS / CSS3
* **Backend:** Python 3.11+, FastAPI, Uvicorn
* **Containerization & Orchestration:** Docker, Kubernetes (Kind / Minikube / AWS EKS)
* **Automation & Scripting:** Bash / Shell Scripting, `kubectl` CLI
* **AI Integration:** LLM API (OpenAI / Gemini) for log analysis & YAML generation

---

## 📂 Project Structure

```text
kubepulse-ai/
├── backend/                 # Python FastAPI service & kubectl wrappers
│   ├── app/
│   │   ├── main.py          # API endpoints for cluster telemetry & AI analysis
│   │   ├── k8s_client.py    # Kubernetes inspection & log retrieval logic
│   │   └── ai_agent.py      # LLM prompt & root-cause analysis handler
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/                # ReactJS monitoring & diagnostics dashboard
│   ├── src/
│   ├── Dockerfile
│   └── package.json
├── k8s/                     # Kubernetes deployment & RBAC manifests
│   ├── rbac.yaml
│   ├── backend-deployment.yaml
│   └── frontend-deployment.yaml
├── scripts/                 # Bash automation & workload simulation scripts
│   └── simulate_load.sh     # Stress-test pod generator (CPU/Memory spikes)
├── docker-compose.yml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
* [Docker](https://docker.com) & Docker Compose
* [Kubernetes CLI (`kubectl`)](https://kubernetes.io)
* Local Kubernetes cluster ([Minikube](https://k8s.io) or [Kind](https://k8s.io))
* An LLM API Key (`OPENAI_API_KEY` or `GEMINI_API_KEY`)

### 1. Clone the Repository
```bash
git clone https://github.com<your-username>/kubepulse-ai.git
cd kubepulse-ai
```

### 2. Configure Environment Variables
Create a `.env` file inside the `backend/` directory:
```env
LLM_API_KEY=your_api_key_here
KUBECONFIG_PATH=~/.kube/config
```

### 3. Run Locally with Docker Compose
```bash
docker-compose up --build
```
* **Frontend Dashboard:** `http://localhost:3000`
* **Backend API Docs (Swagger):** `http://localhost:8000/docs`

### 4. Deploy onto Kubernetes
```bash
kubectl apply -f k8s/rbac.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/frontend-deployment.yaml
```

---

## 🧪 Testing with the Workload Simulator

To test how KubePulse AI detects and diagnoses an `OOMKilled` pod failure:
```bash
chmod +x scripts/simulate_load.sh
./scripts/simulate_load.sh --memory-spike
```
Open the React dashboard, select the failing `stress-test-pod`, and click **Analyze with AI** to view the automated root-cause diagnosis and memory limit patch.

---

## 📸 Screenshots
*(Add 2–3 screenshots of your React dashboard, pod log inspector, and AI remediation output here once deployed)*

---

## 📄 License
This project is licensed under the MIT License.
