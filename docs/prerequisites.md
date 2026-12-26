# Prerequisites

You need four things in the shell where you will run the lab:

| Tool | Why |
| --- | --- |
| A Linux shell with bash | The lab scripts are bash. |
| Docker | kind runs Kubernetes nodes as containers. |
| kind | Creates the local cluster. |
| kubectl | Talks to the cluster. |

Git is optional. You only need it to clone this repository.
[Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Pick one setup below and follow that column's links. The links are the
install and configuration steps. This page does not repeat them.

Use a current stable release of each tool. This lab has not recorded a tested
version tuple yet. When the cluster scripts land, `scripts/lib/versions.sh`
will be the pin, and this page will point at it. Until then, install the
stable kind release its own quick start recommends. As of that page's last
update, the stable tag is v0.33.0. That number is upstream's recommendation,
not a claim that this repository has created a cluster with it.

kind talks to the Docker API. Rootless Docker is untested here. Use a normal
Docker engine and confirm `docker info` works without extra privileges in the
lab shell.

## Linux

Choose one Docker. If both are installed, use only one at a time. Desktop
and Engine keep separate images, and Desktop switches the active Docker
context to `desktop-linux`.

### Way 1 — Docker Engine on the host

This is the setup to use when you are already on a Linux machine and do not
want Docker Desktop.

1. Install Docker Engine for your distribution:
   [Install Docker Engine](https://docs.docker.com/engine/install/).
2. Let your user run Docker without `sudo`, and start the daemon on boot:
   [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/).
3. Install kind and kubectl in that same shell. See
   [Kind and kubectl](#kind-and-kubectl) below.

### Way 2 — Docker Desktop for Linux

Docker Desktop runs the engine in a virtual machine and needs KVM. Docker
documents the desktop environments and distributions it supports.

1. Install Docker Desktop:
   [Install Docker Desktop on Linux](https://docs.docker.com/desktop/setup/install/linux/).
2. Start Docker Desktop and leave its context selected. The same page explains
   how Desktop and Engine differ when both are installed.
3. Give the Docker virtual machine about 2 CPUs and 4 GB of memory. kind's
   notes on Desktop resource settings:
   [Settings for Docker Desktop](https://kind.sigs.k8s.io/docs/user/quick-start/#settings-for-docker-desktop).
4. Install kind and kubectl in the shell where `docker info` succeeds.

## Windows

Both Windows setups use WSL2. The lab shell is the Linux distribution, not
PowerShell, Command Prompt, or Git Bash. kind and kubectl are installed
inside that distribution, using the Linux instructions.

### Way 1 — Docker Desktop with the WSL2 engine

1. Install WSL and a distribution (Ubuntu is fine):
   [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install).
   Confirm the distribution is version 2. Microsoft's page shows
   `wsl.exe --list --verbose` and how to set a distro to version 2.
2. Install Docker Desktop:
   [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/).
3. Use the WSL2 backend, not Docker VMM. With Docker VMM there is no Docker
   socket inside the distribution, and kind cannot create a cluster from
   that shell. Then turn on integration for the distribution you will use:
   [Docker Desktop WSL2 backend](https://docs.docker.com/desktop/features/wsl/).
4. Open that distribution's terminal. Install kind and kubectl there.

### Way 2 — Docker Engine inside WSL2

No Docker Desktop. The engine runs in the distribution.

1. Install WSL and a distribution, and confirm it is version 2:
   [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install).
2. Turn on systemd in that distribution if Docker's service does not start.
   Docker's engine packages expect a service manager:
   [systemd in WSL](https://learn.microsoft.com/en-us/windows/wsl/systemd).
3. Inside the distribution, install Docker Engine:
   [Install Docker Engine](https://docs.docker.com/engine/install/).
   Then the same post-install steps as Linux way 1:
   [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/).
4. Install kind and kubectl in that distribution.

Do not install a second Docker engine inside a distribution that already has
Docker Desktop's WSL integration. Docker's WSL page says the two conflict.

## Kind and kubectl

Install both into the shell you chose above (the Linux host, or the WSL2
distribution).

Kind, two options, both on the same page:

- Release binary for your architecture. Prefer this so you can see the
  version you installed.
- A community package (`pacman` on Arch, and the other packagers listed
  there). Those packages are not built by the kind maintainers.

[kind quick start — Installation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)

kubectl, from the Kubernetes docs. On Linux and inside WSL use the Linux
guide. It covers the release binary and distro packages.

- [Install tools](https://kubernetes.io/docs/tasks/tools/)
- [Install kubectl on Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)

A kubectl one minor older or newer than the cluster is acceptable. The
cluster version is whatever node image the pinned kind release uses. The
check script will enforce that once it exists.

## macOS

Docker Desktop is the practical setup:

[Install Docker Desktop on Mac](https://docs.docker.com/desktop/setup/install/mac-install/)

Install kind and kubectl with the macOS sections of the same guides linked
above. Give the Docker virtual machine about 2 CPUs and 4 GB. This path is
documented, and it is not the one used to develop the lab.

## Confirm

In the shell you will use for the lab:

```bash
docker info
kind version
kubectl version --client
```

`docker info` should print a Server section and exit 0. A "cannot connect to
the Docker daemon" error means the engine is stopped, the Docker context is
pointing at the other install, or your user cannot access the socket. Use the
post-install or WSL integration link for the way you chose.

`kind version` and `kubectl version --client` should each print a version.
They do not need a cluster yet.

## Not a supported setup

- PowerShell, Command Prompt, or Git Bash as the lab shell.
- kind installed only as `kind.exe` on Windows, with Docker reached from
  outside WSL.
- Podman, minikube, or a remote cluster.
- Rootless Docker.
