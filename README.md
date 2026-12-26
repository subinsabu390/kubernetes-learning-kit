# Kubernetes Learning Kit

A local Kubernetes lab you run on your own machine. Each lesson explains one
concept, gives you a manifest to apply, and has you inspect what the cluster
actually did.

This is not a website and not a browser-based playground. You use Docker,
[kind](https://kind.sigs.k8s.io/), and `kubectl`.

It is for people who can use a terminal, Docker, and basic YAML, and who are
new to Kubernetes.

## Before you start

Install and configure the tools first. Supported setups, with links to the
upstream install guides:

**[Prerequisites](docs/prerequisites.md)**

That page has two Linux setups and two Windows setups. On Windows the lab
runs inside WSL2. A short macOS note is included there as well.

Give Docker about 2 CPUs and 4 GB of memory. The first cluster create also
needs a network path to pull images.

## What you can do with this checkout

Today the repository is the setup docs. It does not yet contain the cluster
scripts or a lesson, so there is nothing to apply.

The lab being built next:

- A dedicated kind cluster named `klk-lab`, with kubeconfig context
  `kind-klk-lab`. Scripts will create, check, and delete that cluster only.
- One lesson, Declarative Configuration and Reconciliation: a Deployment you
  apply, change, and check against the live API.
