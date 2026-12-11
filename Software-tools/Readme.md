## Antigravity

[Antigravity-cli](https://antigravity.google/download/?os=linux#antigravity-cli)

```bash
sesha@Sesha-PC:~$ cat ~/.bashrc  | grep agy
alias agyd='agy --dangerously-skip-permissions'
source ~/.bashrc
```

## AWS CLI

- Install using [irm](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- Install in ubuntu, follow the official [doc](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)


## Docker Desktop

- Download for windows in [website](https://docs.docker.com/desktop/setup/install/windows-install/)

## Docker CLI

- Install CLI on linux, follow [this](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

```bash
sudo apt install docker-compose

sudo usermod -aG docker $USER
newgrp docker
```

## Eksctl

- [CLI install unix](https://docs.aws.amazon.com/eks/latest/eksctl/installation.html)

```bash
sesha@Sesha-PC:~$ eksctl version
0.233.0
```

## Helm

```bash
winget install Helm.Helm
```

- install in [ubuntu](https://helm.sh/docs/intro/install/#from-script)


## Kubectl

- [follow the steps](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/#install-kubectl-binary-on-windows-via-direct-download-or-curl)


## Kind

- [kind-installation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [linux](https://kind.sigs.k8s.io/docs/user/quick-start/)

```bash
1. Follow the powershell method in the above given link, then run below command

powershell
& "C:\myfolder\myprojects\kind\kind.exe" version

[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\myfolder\myprojects\kind",
    "User"
)
```

---

## Minikube Installation

- [Minikube-installation](https://github.com/SeshadriRC/documentation/blob/main/Observability/ELK/Practicals/minikube-slack-ELK-steps.md#full-practicals)

## npm / npx

```bash
sudo apt install npm
```

## uvx

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uvx google-agents-cli setup
```

## VSCode

- Download for windows in [website](https://code.visualstudio.com/download?_exp_download=fb315fc982)
- Extension - Kubernetes

##  WSL

- [follow the steps](https://github.com/SeshadriRC/documentation/tree/main/WSL)

## WSL - Ubuntu

- [follow the steps](https://github.com/SeshadriRC/Devops-Learnings/blob/main/Infrastructure/WSL.md)


