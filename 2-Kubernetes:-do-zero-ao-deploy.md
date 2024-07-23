# Kubernetes: do zero ao deploy

* Escalabilidade
* Balanceamento de Carga
* Service Discovery
* Resiliência (Self Healing)
* Gerencia de Configuração
* Mudanças de Versão

***

* Criado pelo Google em 2014
* Originado do projeto BORG
* Foi doado para a CNCF em 2015
* Seu nome vem do grego que significa timoneiro ou piloto
* Suas 7 pontas do leme simbolizam o seu nome de desenvolvimento "Project Seven of Nine"

***

Custom Kubernetes:

* Control Plane
  * Api-Server
  * ETCD
  * Scheduler
  * Controller Manager
  * Cloud Controller Manager

* Worker Node
  * Kube Proxy
  * Kubelet
  * Container Runtime

![Control Plane e Worker Nodes](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS001.png)

***

* On-Premise
* Kubernetes as a Service
* Local

***

# K3D

* Baseado no K3S
* Utiliza containers Docker
* Funciona Single Node ou Multi Nodes
* Kubernetes leve e fácil de usar

https://k3d.io/

https://chocolatey.org/

https://kubernetes.io/docs/tasks/tools/#kubectl

```
> k3d cluster create
INFO[0000] Prep: Network
INFO[0000] Created network 'k3d-k3s-default'
INFO[0000] Created image volume k3d-k3s-default-images
INFO[0000] Starting new tools node...
INFO[0001] Creating node 'k3d-k3s-default-server-0'
INFO[0001] Pulling image 'ghcr.io/k3d-io/k3d-tools:5.7.2'
INFO[0003] Pulling image 'docker.io/rancher/k3s:v1.29.6-k3s2'
INFO[0004] Starting node 'k3d-k3s-default-tools'
INFO[0008] Creating LoadBalancer 'k3d-k3s-default-serverlb'
INFO[0010] Pulling image 'ghcr.io/k3d-io/k3d-proxy:5.7.2'
INFO[0014] Using the k3d-tools node to gather environment information
INFO[0014] Starting new tools node...
INFO[0014] Starting node 'k3d-k3s-default-tools'
INFO[0016] Starting cluster 'k3s-default'
INFO[0016] Starting servers...
INFO[0016] Starting node 'k3d-k3s-default-server-0'
INFO[0020] All agents already running.
INFO[0020] Starting helpers...
INFO[0020] Starting node 'k3d-k3s-default-serverlb'
INFO[0027] Injecting records for hostAliases (incl. host.k3d.internal) and for 3 network members into CoreDNS configmap...
INFO[0029] Cluster 'k3s-default' created successfully!
INFO[0029] You can now use it like this: kubectl cluster-info
```

```
> kubectl cluster-info
Kubernetes control plane is running at https://host.docker.internal:63078
CoreDNS is running at https://host.docker.internal:63078/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://host.docker.internal:63078/api/v1/namespaces/kube-system/services/https:metrics-server:https/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

```
> kubectl get nodes
NAME                       STATUS   ROLES                  AGE   VERSION
k3d-k3s-default-server-0   Ready    control-plane,master   97s   v1.29.6+k3s2
```

```
> docker container ls
CONTAINER ID   IMAGE                            COMMAND                  CREATED         STATUS         PORTS                             NAMES
31e8ef15384b   ghcr.io/k3d-io/k3d-tools:5.7.2   "/app/k3d-tools noop"    2 minutes ago   Up 2 minutes                                     k3d-k3s-default-tools
5078882801d3   ghcr.io/k3d-io/k3d-proxy:5.7.2   "/bin/sh -c nginx-pr…"   2 minutes ago   Up 2 minutes   80/tcp, 0.0.0.0:63078->6443/tcp   k3d-k3s-default-serverlb
2e63254a90d8   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                     k3d-k3s-default-server-0
```

* Tools
* Load Balance (Default)
* Entrypoint

```
> k3d cluster list
NAME          SERVERS   AGENTS   LOADBALANCER
k3s-default   1/1       0/0      true
```

```
> k3d cluster create meucluster --servers 3 --agents 3
INFO[0000] Prep: Network
INFO[0000] Created network 'k3d-meucluster'
INFO[0000] Created image volume k3d-meucluster-images
INFO[0000] Starting new tools node...
INFO[0000] Creating initializing server node
INFO[0000] Creating node 'k3d-meucluster-server-0'
INFO[0000] Starting node 'k3d-meucluster-tools'
INFO[0001] Creating node 'k3d-meucluster-server-1'
INFO[0002] Creating node 'k3d-meucluster-server-2'
INFO[0002] Creating node 'k3d-meucluster-agent-0'
INFO[0002] Creating node 'k3d-meucluster-agent-1'
INFO[0002] Creating node 'k3d-meucluster-agent-2'
INFO[0002] Creating LoadBalancer 'k3d-meucluster-serverlb'
INFO[0002] Using the k3d-tools node to gather environment information
INFO[0003] Starting new tools node...
INFO[0003] Starting node 'k3d-meucluster-tools'
INFO[0004] Starting cluster 'meucluster'
INFO[0004] Starting the initializing server...
INFO[0004] Starting node 'k3d-meucluster-server-0'
INFO[0006] Starting servers...
INFO[0007] Starting node 'k3d-meucluster-server-1'
INFO[0028] Starting node 'k3d-meucluster-server-2'
INFO[0041] Starting agents...
INFO[0042] Starting node 'k3d-meucluster-agent-2'
INFO[0042] Starting node 'k3d-meucluster-agent-0'
INFO[0042] Starting node 'k3d-meucluster-agent-1'
INFO[0047] Starting helpers...
INFO[0047] Starting node 'k3d-meucluster-serverlb'
INFO[0053] Injecting records for hostAliases (incl. host.k3d.internal) and for 8 network members into CoreDNS configmap...
INFO[0056] Cluster 'meucluster' created successfully!
INFO[0056] You can now use it like this: kubectl cluster-info
```

```
> kubectl get nodes
NAME                      STATUS   ROLES                       AGE    VERSION
k3d-meucluster-agent-0    Ready    <none>                      78s    v1.29.6+k3s2
k3d-meucluster-agent-1    Ready    <none>                      78s    v1.29.6+k3s2
k3d-meucluster-agent-2    Ready    <none>                      79s    v1.29.6+k3s2
k3d-meucluster-server-0   Ready    control-plane,etcd,master   114s   v1.29.6+k3s2
k3d-meucluster-server-1   Ready    control-plane,etcd,master   98s    v1.29.6+k3s2
k3d-meucluster-server-2   Ready    control-plane,etcd,master   84s    v1.29.6+k3s2
```

```
> docker container ls
CONTAINER ID   IMAGE                            COMMAND                  CREATED         STATUS              PORTS                             NAMES
fcbf974f0ec1   ghcr.io/k3d-io/k3d-tools:5.7.2   "/app/k3d-tools noop"    2 minutes ago   Up 2 minutes                                          k3d-meucluster-tools
9ff03fd8da39   ghcr.io/k3d-io/k3d-proxy:5.7.2   "/bin/sh -c nginx-pr…"   2 minutes ago   Up About a minute   80/tcp, 0.0.0.0:63740->6443/tcp   k3d-meucluster-serverlb
2a7781c095a7   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                          k3d-meucluster-agent-2
3ad2b86cd8e4   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                          k3d-meucluster-agent-1
a963425d0980   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                          k3d-meucluster-agent-0
f314402f97f5   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                          k3d-meucluster-server-2
375176207a07   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                          k3d-meucluster-server-1
01f739a99cbe   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                          k3d-meucluster-server-0
31e8ef15384b   ghcr.io/k3d-io/k3d-tools:5.7.2   "/app/k3d-tools noop"    8 minutes ago   Up 8 minutes                                          k3d-k3s-default-tools
5078882801d3   ghcr.io/k3d-io/k3d-proxy:5.7.2   "/bin/sh -c nginx-pr…"   8 minutes ago   Up 8 minutes        80/tcp, 0.0.0.0:63078->6443/tcp   k3d-k3s-default-serverlb
2e63254a90d8   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   9 minutes ago   Up 8 minutes                                          k3d-k3s-default-server-0
```

```
> k3d cluster list
NAME          SERVERS   AGENTS   LOADBALANCER
k3s-default   1/1       0/0      true
meucluster    3/3       3/3      true
```

```
> k3d cluster delete
INFO[0000] Deleting cluster 'k3s-default'
INFO[0002] Deleting cluster network 'k3d-k3s-default'
INFO[0002] Deleting 1 attached volumes...
INFO[0002] Removing cluster details from default kubeconfig...
INFO[0003] Removing standalone kubeconfig file (if there is one)...
INFO[0003] Successfully deleted cluster k3s-default!
```

```
> k3d cluster list
NAME          SERVERS   AGENTS   LOADBALANCER
meucluster    3/3       3/3      true
```

```
> docker container ls
CONTAINER ID   IMAGE                            COMMAND                  CREATED         STATUS         PORTS                             NAMES
fcbf974f0ec1   ghcr.io/k3d-io/k3d-tools:5.7.2   "/app/k3d-tools noop"    5 minutes ago   Up 5 minutes                                     k3d-meucluster-tools
9ff03fd8da39   ghcr.io/k3d-io/k3d-proxy:5.7.2   "/bin/sh -c nginx-pr…"   5 minutes ago   Up 4 minutes   80/tcp, 0.0.0.0:63740->6443/tcp   k3d-meucluster-serverlb
2a7781c095a7   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   5 minutes ago   Up 4 minutes                                     k3d-meucluster-agent-2
3ad2b86cd8e4   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   5 minutes ago   Up 4 minutes                                     k3d-meucluster-agent-1
a963425d0980   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   5 minutes ago   Up 4 minutes                                     k3d-meucluster-agent-0
f314402f97f5   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   5 minutes ago   Up 4 minutes                                     k3d-meucluster-server-2
375176207a07   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   5 minutes ago   Up 5 minutes                                     k3d-meucluster-server-1
01f739a99cbe   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   5 minutes ago   Up 5 minutes                                     k3d-meucluster-server-0
```

```
> k3d cluster list
NAME         SERVERS   AGENTS   LOADBALANCER
meucluster   3/3       3/3      true

> k3d cluster delete meucluster
INFO[0000] Deleting cluster 'meucluster'
INFO[0006] Deleting cluster network 'k3d-meucluster'
INFO[0007] Deleting 1 attached volumes...
INFO[0007] Removing cluster details from default kubeconfig...
INFO[0007] Removing standalone kubeconfig file (if there is one)...
INFO[0007] Successfully deleted cluster meucluster!
```

# VS Code

Instalar a extensões :
* Docker
* Kubernetes

# Deploy no Cluster Kubernetes

* Pod
* Labels e Selectors
* ReplicaSet
* Deployment

![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS002.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS003.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS004.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS005.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS006.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS007.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS008.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS009.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS010.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS011.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS012.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS013.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS014.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS015.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS016.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS017.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS018.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS019.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS020.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS021.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS022.png)
![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS023.png)



