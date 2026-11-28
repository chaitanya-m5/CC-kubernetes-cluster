# Kubernetes Lab on Windows

Build a three-node Kubernetes cluster on your own laptop, deploy an NGINX web app, then scale it and watch Kubernetes heal itself.

| Steps | Time | System | Level |
|---|---|---|---|
| 6 parts, 27 steps | About 60 min | Windows 10 / 11 | Beginner |

**Tools:** WSL 2 · Docker Desktop · kubectl · kind v0.33 · NGINX

```
Your Windows laptop
└── PowerShell (kubectl, kind)
    └── Docker Desktop (WSL 2)  – each node is one container
        ├── kind-control-plane   (API server, scheduler, etcd, controller manager)
        ├── kind-worker          (Pods)
        └── kind-worker2         (Pods)
```

A PDF copy of the original manual is in [`docs/`](docs/Kubernetes_Lab_on_Windows_Manual.pdf).

## Repository layout

```
.
├── README.md
├── kind-config.yaml                 # 1 control-plane + 2 workers (Part 3)
├── manifests/
│   └── web-deployment.yaml          # optional YAML version of Step 5.1
└── docs/
    └── Kubernetes_Lab_on_Windows_Manual.pdf
```

## Before you begin

- Windows 10 or 11, 64-bit
- Internet access (about 2 GB to download)
- Administrator permission to install software
- 8 GB RAM at least (16 GB recommended)
- PowerShell (not Git Bash)

Run commands one at a time in PowerShell. Replace anything in `<angle brackets>` with a real name, without the brackets.

| # | Part | Time |
|---|---|---|
| 1 | Install the tools | 20 min |
| 2 | Check the tools | 5 min |
| 3 | Write the config file | 5 min |
| 4 | Build the cluster | 10 min |
| 5 | Deploy NGINX | 10 min |
| 6 | Scale and self-heal | 10 min |

---

## Part 1 – Install the tools

- [ ] **1.1 Install WSL 2** (PowerShell, *Run as Administrator*)
  ```powershell
  wsl --install
  ```
  Installs Windows Subsystem for Linux. Restart Windows when asked.

- [ ] **1.2 Install Docker Desktop**
  1. Download Docker Desktop for Windows from <https://www.docker.com/products/docker-desktop>.
  2. Run the installer and keep **"Use WSL 2 instead of Hyper-V"** ticked.
  3. Open Docker Desktop from the Start menu and accept the terms.

  You should see: status shows **Engine running**.

  > **Important:** If Docker Desktop says WSL 2 or virtualization is missing, finish the WSL setup and restart Windows. If needed, enable CPU virtualization (Intel VT-x or AMD-V/SVM) in BIOS/UEFI.

- [ ] **1.3 Install kubectl**
  ```powershell
  winget install -e --id Kubernetes.kubectl
  ```
  You should see `Successfully installed`. (First time using winget? Type `Y` to accept the source agreements.)

- [ ] **1.4 Install kind**
  ```powershell
  winget install -e --id Kubernetes.kind
  ```
  You should see `Successfully installed`.

- [ ] **1.5 Reopen PowerShell**
  ```powershell
  exit
  ```
  Open a new PowerShell window so it can find the new tools.

## Part 2 – Check that the tools work

Open Docker Desktop and wait until the Engine is running. Then, in a new PowerShell window:

- [ ] **2.1 Check Docker** – you should see both a Client and a Server section.
  ```powershell
  docker version
  ```
- [ ] **2.2 Test a container** – you should see "Hello from Docker!".
  ```powershell
  docker run hello-world
  ```
- [ ] **2.3 Check kubectl** – prints a client version (and Kustomize version).
  ```powershell
  kubectl version --client
  ```
- [ ] **2.4 Check kind** – prints a version line such as `kind v0.33.0 ...`.
  ```powershell
  kind version
  ```

## Part 3 – Create the cluster configuration file

- [ ] **3.1 Create a lab folder**
  ```powershell
  mkdir k8s-lab
  ```
- [ ] **3.2 Enter the folder** – the prompt should end in `\k8s-lab>`.
  ```powershell
  cd k8s-lab
  ```
- [ ] **3.3 Open the configuration file** – click **Yes** to create a new file.
  ```powershell
  notepad kind-config.yaml
  ```
- [ ] **3.4 Paste the configuration and save** (`Ctrl + S`, then close Notepad). This file is also included in this repo as [`kind-config.yaml`](kind-config.yaml).
  ```yaml
  kind: Cluster
  apiVersion: kind.x-k8s.io/v1alpha4
  nodes:
    - role: control-plane
    - role: worker
    - role: worker
  ```
  > Use spaces, not tabs. If Notepad offers a *Save as type*, choose **All files** so the file does not become `kind-config.yaml.txt`.
- [ ] **3.5 Check that the file exists** – `kind-config.yaml` should appear in the Name column.
  ```powershell
  Get-ChildItem
  ```

## Part 4 – Build the three-node cluster

- [ ] **4.1 Create the cluster** (first run can take a few minutes while the node image downloads)
  ```powershell
  kind create cluster --config kind-config.yaml
  ```
  The last line should read `Set kubectl context to "kind-kind"`.
- [ ] **4.2 Check the cluster connection**
  ```powershell
  kubectl cluster-info --context kind-kind
  ```
- [ ] **4.3 Check node status** – three nodes, all `Ready` (wait a minute and retry if one is still starting).
  ```powershell
  kubectl get nodes
  ```
  ```
  NAME                 STATUS   ROLES           AGE   VERSION
  kind-control-plane   Ready    control-plane   2m    v1.37.0
  kind-worker          Ready    <none>          90s   v1.37.0
  kind-worker2         Ready    <none>          90s   v1.37.0
  ```
- [ ] **4.4 Check the Docker containers** – `kind-control-plane`, `kind-worker`, `kind-worker2`.
  ```powershell
  docker ps
  ```
- [ ] **4.5 Check the Kubernetes system Pods** – `etcd`, `kube-apiserver`, `kube-scheduler`, `kube-controller-manager` on the control plane, and a `kube-proxy` on every node.
  ```powershell
  kubectl get pods -n kube-system -o wide
  ```

> **What just happened?** The control-plane node is the cluster's brain: it stores state and decides where work goes. The two workers are where your apps run. All three are Docker containers on your laptop.

## Part 5 – Deploy an NGINX web application

- [ ] **5.1 Create three NGINX replicas**
  ```powershell
  kubectl create deployment web --image=nginx --replicas=3
  ```
  Expected: `deployment.apps/web created`.
  *(Optional YAML equivalent: `kubectl apply -f manifests/web-deployment.yaml` from the repo root.)*
- [ ] **5.2 Check the Deployment** – wait until READY shows `3/3`.
  ```powershell
  kubectl get deployments
  ```
- [ ] **5.3 See where the Pods are running** – look at the NODE column.
  ```powershell
  kubectl get pods -o wide
  ```
  Record: Pods on `kind-worker`: ____  Pods on `kind-worker2`: ____
- [ ] **5.4 Inspect a Pod** *(optional)* – under **Events** you'll see the scheduler's decision.
  ```powershell
  kubectl describe pod <pod-name>
  ```

## Part 6 – Scale the Pods and test self-healing

- [ ] **6.1 Scale from three Pods to six**
  ```powershell
  kubectl scale deployment web --replicas=6
  ```
- [ ] **6.2 Check the six Pods**
  ```powershell
  kubectl get pods -o wide
  ```
  Record: Pods on `kind-worker`: ____  Pods on `kind-worker2`: ____

  > Tip: run `kubectl get pods -w` in a second PowerShell window before Step 6.3 to watch live. Press `Ctrl + C` to stop.
- [ ] **6.3 Delete one Pod for the test**
  ```powershell
  kubectl delete pod <pod-name>
  ```
- [ ] **6.4 Confirm self-healing** – six Pods again; the replacement has a new name and a very young AGE.
  ```powershell
  kubectl get pods
  ```

## Clean up

```powershell
kind delete cluster
```

## What you have learned

- Installed WSL 2, Docker Desktop, kubectl and kind on Windows.
- Built a cluster with one control-plane node and two workers, all running as Docker containers.
- Looked inside: the API server, scheduler, etcd and kube-proxy run as Pods.
- Deployed three NGINX Pods and saw which node each landed on.
- Scaled from 3 to 6 Pods and watched a deleted Pod come back by itself.

## If something goes wrong

| What you see | What to do |
|---|---|
| `Cannot connect to the Docker daemon` / `error during connect` | Docker Desktop isn't running. Open it and wait for **Engine running**. |
| `kubectl` or `kind` is not recognized | Close every PowerShell window and open a new one (Step 1.5). |
| WSL 2 or virtualization missing | Run `wsl --install` as Administrator and restart. Enable virtualization in BIOS/UEFI. |
| A node stays `NotReady` | Wait 1–2 minutes. Still stuck? Close other apps, run `kind delete cluster`, then repeat Step 4.1. |
| A Pod shows `ImagePullBackOff` | No internet or a typo in the image name. `kubectl describe pod <pod-name>` shows the exact error. |
| `error parsing kind-config.yaml` | The file has tabs or wrong spacing. Re-copy it exactly as shown in Step 3.4. |
| Commands hang or behave oddly in Git Bash | Use PowerShell instead. |

## Command quick reference

| Part | Command | What it does |
|---|---|---|
| 1 | `wsl --install` | Install WSL 2 (as Administrator) |
| 1 | `winget install -e --id Kubernetes.kubectl` | Install kubectl |
| 1 | `winget install -e --id Kubernetes.kind` | Install kind |
| 2 | `docker version` | Check Docker client and server |
| 2 | `docker run hello-world` | Test that containers run |
| 2 | `kubectl version --client` | Check kubectl |
| 2 | `kind version` | Check kind |
| 3 | `mkdir k8s-lab` | Make the lab folder |
| 3 | `cd k8s-lab` | Go into the lab folder |
| 3 | `notepad kind-config.yaml` | Create the config file |
| 3 | `Get-ChildItem` | List files in the folder |
| 4 | `kind create cluster --config kind-config.yaml` | Build the 3-node cluster |
| 4 | `kubectl cluster-info --context kind-kind` | Check the connection |
| 4 | `kubectl get nodes` | List nodes and their status |
| 4 | `docker ps` | See the node containers |
| 4 | `kubectl get pods -n kube-system -o wide` | See the system Pods |
| 5 | `kubectl create deployment web --image=nginx --replicas=3` | Run 3 NGINX Pods |
| 5 | `kubectl get deployments` | Check desired vs ready replicas |
| 5 | `kubectl get pods -o wide` | See Pods and their nodes |
| 5 | `kubectl describe pod <pod-name>` | Details and events of one Pod |
| 6 | `kubectl scale deployment web --replicas=6` | Scale to 6 Pods |
| 6 | `kubectl delete pod <pod-name>` | Delete one Pod |
| 6 | `kubectl get pods` | Check the replacement Pod |
