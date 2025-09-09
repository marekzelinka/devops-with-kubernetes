# Kubernetes

## What are microservices

Microservices are small, autonomous services that work together, it is the opposite of a service, or application that is self-contained and independent called a **Monolith**.

Top 3 reasons for using microservices:

- Zero-downtime independent deployability
- Isolation of data and of processing around that data
- Use microservices to reflect the organizational structure

## Intro to Kubernetes

| In essence, Kubernetes is the sum of all the bash scripts and best practices that most system
| administrators would cobble together over time, presented as a single system behind a declarative set
| of APIs.

Kubernetes (**K8s**) is an **open-source** system for **automating deployment, scaling, and management** of **containerized** applications. It groups containers that make up an application into logical units for easy management and discovery.

The main responsibility of an orchestration system is the starting and stopping of containers, plus it offers networking between containers and helth monitoring.

**Docker Compose** is a orchestration system, that takes care of starting and stopping containers, networking and health monitoring, **K8s** is a more advanced version of that.

## Kubernetes distributions

**k3s** is a **lightweight distribution** of Kubernetes by Rancher: [k3s-io/k3s](https://github.com/k3s-io/k3s), built for IoT and edge computing.

**k3d** creates containerized **k3s** clusters. Intall it by following [these instructions](https://github.com/k3d-io/k3d#get).

**Kubectl** is a command-line tool that we will use to communicate with our Kubernetes cluster. Install it now by following [there instructions](https://kubernetes.io/docs/tasks/tools/).

## What is a cluster

A cluster is a group of **machines and nodes**, that are part of a **K8s cluster** (that can be of any size) and work together.

There are 2 types of nodes:

- **server nodes** - nodes with control-plane (exposes API and mantaines the cluster)
- **agend nodes** - nodes without control-plane role

A typical cluster looks like this:

| ------------------------------------------------------------------- |
| |                               Cluster                           | |
| |  -----------------   -----------------   ---------------------  | |
| |  | Machine 1 (agent) | Machine 2 (agent) | Machine 3 (server)   | |
| |  -----------------   -----------------   ---------------------  | |
| ------------------------------------------------------------------  |


## Creating clusters

### `k3d`

**k3d** is used to create a group of **Docker** containers that run **k3s**, without worrying about virtual or physical machines.

With **k3d** or cluster will look like this:

|                               Your Machine                          |
| ------------------------------------------------------------------- |
| |                               Cluster                           | |
| |  -----------------   -----------------   ---------------------  | |
| |  | Machine 1 (agent) | Machine 2 (agent) | Machine 3 (server)   | |
| |  -----------------   -----------------   ---------------------  | |
| ------------------------------------------------------------------  |
|                                                                     |

- `k3d cluster create -a 2` - creates a **k3s** cluster with 2 agent nodes
  - `docker ps` - we can confirm that they exist as Docker containers
  - `k3d cluster create -a 2 --no-lb` - outs out of creating a load balancer
- `k3d cluster stop` - stops the cluster
- `k3d cluster start` - starts the cluster
- `k3d cluster delete` - deletes the cluster

Note that port **6443** is open to `k3d-k3s-default-serverlb`, which is a *load balancer* proxy, that'll redirect a connection to port **6443** into the server node.

K3d will create a `kubeconfig` file that is used to organize the cluster. The location of kubeconfig is `KUBECONFIG` env var or `~/.kube/config` by default.

- `k3d kubeconfig get k3s default` - see the file in stdio

### `kubectl`

- allows us to interact with the cluster
- reads `kubeconfig`
- `kubectl config use-context k3d-k3s-default` - set context
- `kubectl cluster-info` - display addresses of the control plane and services
