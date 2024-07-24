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


```
> docker container ls
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

```
> k3d cluster create meucluster --servers 3 --agents 3 -p "30000:30000@loadbalancer"
INFO[0000] portmapping '30000:30000' targets the loadbalancer: defaulting to [servers:*:proxy agents:*:proxy]
INFO[0000] Prep: Network
INFO[0000] Created network 'k3d-meucluster'
INFO[0000] Created image volume k3d-meucluster-images
INFO[0000] Starting new tools node...
INFO[0000] Creating initializing server node
INFO[0000] Creating node 'k3d-meucluster-server-0'
INFO[0001] Pulling image 'ghcr.io/k3d-io/k3d-tools:5.7.2'
INFO[0001] Pulling image 'docker.io/rancher/k3s:v1.29.6-k3s2'
INFO[0003] Starting node 'k3d-meucluster-tools'
INFO[0008] Creating node 'k3d-meucluster-server-1'
INFO[0010] Creating node 'k3d-meucluster-server-2'
INFO[0010] Creating node 'k3d-meucluster-agent-0'
INFO[0010] Creating node 'k3d-meucluster-agent-1'
INFO[0010] Creating node 'k3d-meucluster-agent-2'
INFO[0010] Creating LoadBalancer 'k3d-meucluster-serverlb'
INFO[0011] Pulling image 'ghcr.io/k3d-io/k3d-proxy:5.7.2'
INFO[0016] Using the k3d-tools node to gather environment information
INFO[0016] Starting new tools node...
INFO[0016] Starting node 'k3d-meucluster-tools'
INFO[0018] Starting cluster 'meucluster'
INFO[0018] Starting the initializing server...
INFO[0018] Starting node 'k3d-meucluster-server-0'
INFO[0020] Starting servers...
INFO[0020] Starting node 'k3d-meucluster-server-1'
INFO[0039] Starting node 'k3d-meucluster-server-2'
INFO[0055] Starting agents...
INFO[0056] Starting node 'k3d-meucluster-agent-1'
INFO[0056] Starting node 'k3d-meucluster-agent-0'
INFO[0056] Starting node 'k3d-meucluster-agent-2'
INFO[0060] Starting helpers...
INFO[0060] Starting node 'k3d-meucluster-serverlb'
INFO[0067] Injecting records for hostAliases (incl. host.k3d.internal) and for 8 network members into CoreDNS configmap...
INFO[0069] Cluster 'meucluster' created successfully!
INFO[0069] You can now use it like this: kubectl cluster-info
```

```
> docker container ls
CONTAINER ID   IMAGE                            COMMAND                  CREATED         STATUS              PORTS                                                       NAMES
a9a40d873051   ghcr.io/k3d-io/k3d-tools:5.7.2   "/app/k3d-tools noop"    2 minutes ago   Up 2 minutes                                                                    k3d-meucluster-tools
eebe4dd6c29d   ghcr.io/k3d-io/k3d-proxy:5.7.2   "/bin/sh -c nginx-pr…"   2 minutes ago   Up About a minute   80/tcp, 0.0.0.0:30000->30000/tcp, 0.0.0.0:56753->6443/tcp   k3d-meucluster-serverlb
e7e956f6a9fb   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up About a minute                                                               k3d-meucluster-agent-2
aac6fb47cc5a   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up About a minute                                                               k3d-meucluster-agent-1
c15272d45f5a   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up About a minute                                                               k3d-meucluster-agent-0
a0509cc02745   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                                                    k3d-meucluster-server-2
1d687a5fb644   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                                                    k3d-meucluster-server-1
1a550af4c9e7   rancher/k3s:v1.29.6-k3s2         "/bin/k3d-entrypoint…"   2 minutes ago   Up 2 minutes                                                                    k3d-meucluster-server-0
```

```
> kubectl get nodes
NAME                      STATUS   ROLES                       AGE     VERSION
k3d-meucluster-agent-0    Ready    <none>                      2m58s   v1.29.6+k3s2
k3d-meucluster-agent-1    Ready    <none>                      2m59s   v1.29.6+k3s2
k3d-meucluster-agent-2    Ready    <none>                      2m59s   v1.29.6+k3s2
k3d-meucluster-server-0   Ready    control-plane,etcd,master   3m33s   v1.29.6+k3s2
k3d-meucluster-server-1   Ready    control-plane,etcd,master   3m20s   v1.29.6+k3s2
k3d-meucluster-server-2   Ready    control-plane,etcd,master   3m3s    v1.29.6+k3s2
```

[GitHub Review Filmes](https://github.com/marcelobarbieri?tab=repositories)

```git
> git clone https://github.com/marcelobarbieri/devops-review-filmes.git
```

VS Code

```
> cd /
> docker build -t marcelodpbarbieri/review-filmes:v1 -f src/Review-Filmes.Web/Dockerfile src/
[+] Building 163.4s (19/19) FINISHED                                                                                    docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                                                    0.0s
 => => transferring dockerfile: 1.04kB                                                                                                  0.0s
 => [internal] load metadata for mcr.microsoft.com/dotnet/sdk:8.0                                                                       1.9s
 => [internal] load metadata for mcr.microsoft.com/dotnet/aspnet:8.0                                                                    0.9s
 => [internal] load .dockerignore                                                                                                       0.0s
 => => transferring context: 464B                                                                                                       0.0s
 => [build 1/8] FROM mcr.microsoft.com/dotnet/sdk:8.0@sha256:7d0ba26469267b563120456557e38eccef9972cb6b9cfbbd47a50d1218fa7b30         122.7s
 => => resolve mcr.microsoft.com/dotnet/sdk:8.0@sha256:7d0ba26469267b563120456557e38eccef9972cb6b9cfbbd47a50d1218fa7b30                 0.0s
 => => sha256:f83f32e9bfc1953c54c68a97bc164bd565a5f07f26b7b81ebdcce80d4e991103 2.22kB / 2.22kB                                          0.0s
 => => sha256:efc2b5ad9eec05befa54239d53feeae3569ccbef689aa5e5dbfc25da6c4df559 29.13MB / 29.13MB                                       17.0s
 => => sha256:66b672aaa3a6e397ad1fd45fac6f6742839619ff61ac9c5b0be5f18fbe5f08ac 18.71MB / 18.71MB                                       10.1s
 => => sha256:3d7d086377ca246302e20ebdc70046522d8c2df6c64a46227a99434091349d42 3.28kB / 3.28kB                                          0.3s
 => => sha256:7d0ba26469267b563120456557e38eccef9972cb6b9cfbbd47a50d1218fa7b30 1.08kB / 1.08kB                                          0.0s
 => => sha256:00fecb4bf40a11ba4959c9059f8dfd9e0fe14a762ea649c18c13e9dbd86d6d83 5.67kB / 5.67kB                                          0.0s
 => => sha256:030dfb09a3dbda610599fbb512938c315b9fba9a90a9b15181c77040db6306a2 32.24MB / 32.24MB                                       15.9s
 => => sha256:75cceec2ae3fd04477c61b35783c4a727362703003063f084100448d6b72ed75 153B / 153B                                             10.3s
 => => sha256:2fe3f9fcc07ad363a19d33bb9f38f3540c724121f112de29713ae8cd98ab6343 11.03MB / 11.03MB                                       16.2s
 => => sha256:9927edd25e05bbbaffda21ffcba4503482236bee02e2acec23a9124a2b349bb4 30.69MB / 30.69MB                                       31.1s
 => => sha256:7e8b0c6702f31651cb44efe8052fd2edd64aa55aa52df49f92980f3b49c99fb6 184.63MB / 184.63MB                                    116.4s
 => => extracting sha256:efc2b5ad9eec05befa54239d53feeae3569ccbef689aa5e5dbfc25da6c4df559                                               2.6s
 => => sha256:aedd3b6a118509b752efcaa0ea40ea86a355c83e1cf4d37d69737249ca7481d1 15.61MB / 15.61MB                                       25.5s
 => => extracting sha256:66b672aaa3a6e397ad1fd45fac6f6742839619ff61ac9c5b0be5f18fbe5f08ac                                               0.7s
 => => extracting sha256:3d7d086377ca246302e20ebdc70046522d8c2df6c64a46227a99434091349d42                                               0.0s
 => => extracting sha256:030dfb09a3dbda610599fbb512938c315b9fba9a90a9b15181c77040db6306a2                                               0.9s
 => => extracting sha256:75cceec2ae3fd04477c61b35783c4a727362703003063f084100448d6b72ed75                                               0.0s
 => => extracting sha256:2fe3f9fcc07ad363a19d33bb9f38f3540c724121f112de29713ae8cd98ab6343                                               0.3s
 => => extracting sha256:9927edd25e05bbbaffda21ffcba4503482236bee02e2acec23a9124a2b349bb4                                               1.6s
 => => extracting sha256:7e8b0c6702f31651cb44efe8052fd2edd64aa55aa52df49f92980f3b49c99fb6                                               5.5s
 => => extracting sha256:aedd3b6a118509b752efcaa0ea40ea86a355c83e1cf4d37d69737249ca7481d1                                               0.5s
 => [internal] load build context                                                                                                       0.3s
 => => transferring context: 10.28MB                                                                                                    0.3s
 => [base 1/2] FROM mcr.microsoft.com/dotnet/aspnet:8.0@sha256:3deda593cf10581cbacfa16a1fbb090353d14beaa65adca4611c7c7a458d66b0        22.0s
 => => resolve mcr.microsoft.com/dotnet/aspnet:8.0@sha256:3deda593cf10581cbacfa16a1fbb090353d14beaa65adca4611c7c7a458d66b0              0.0s
 => => sha256:201a91a006fad7bc373489c4620400f2ef1f70d6168648e83787cd258c50d696 1.58kB / 1.58kB                                          0.0s
 => => sha256:753c8a3b44c8790c10c9e11cd328ed3dfe94d4d80652af12bf8b72e7ea3a537a 2.70kB / 2.70kB                                          0.0s
 => => sha256:3d7d086377ca246302e20ebdc70046522d8c2df6c64a46227a99434091349d42 3.28kB / 3.28kB                                          0.3s
 => => sha256:3deda593cf10581cbacfa16a1fbb090353d14beaa65adca4611c7c7a458d66b0 1.08kB / 1.08kB                                          0.0s
 => => sha256:efc2b5ad9eec05befa54239d53feeae3569ccbef689aa5e5dbfc25da6c4df559 29.13MB / 29.13MB                                       17.0s
 => => sha256:66b672aaa3a6e397ad1fd45fac6f6742839619ff61ac9c5b0be5f18fbe5f08ac 18.71MB / 18.71MB                                       10.1s
 => => sha256:030dfb09a3dbda610599fbb512938c315b9fba9a90a9b15181c77040db6306a2 32.24MB / 32.24MB                                       15.9s
 => => sha256:75cceec2ae3fd04477c61b35783c4a727362703003063f084100448d6b72ed75 153B / 153B                                             10.2s
 => => sha256:2fe3f9fcc07ad363a19d33bb9f38f3540c724121f112de29713ae8cd98ab6343 11.03MB / 11.03MB                                       16.2s
 => => extracting sha256:efc2b5ad9eec05befa54239d53feeae3569ccbef689aa5e5dbfc25da6c4df559                                               2.6s
 => => extracting sha256:66b672aaa3a6e397ad1fd45fac6f6742839619ff61ac9c5b0be5f18fbe5f08ac                                               0.7s
 => => extracting sha256:030dfb09a3dbda610599fbb512938c315b9fba9a90a9b15181c77040db6306a2                                               0.9s
 => => extracting sha256:75cceec2ae3fd04477c61b35783c4a727362703003063f084100448d6b72ed75                                             140.0s
 => [base 2/2] WORKDIR /app                                                                                                             0.3s
 => [final 1/2] WORKDIR /app                                                                                                            0.1s
 => [build 2/8] WORKDIR /src                                                                                                            0.5s
 => [build 3/8] COPY [Review-Filmes.Web/Review-Filmes.Web.csproj, Review-Filmes.Web/]                                                   0.1s
 => [build 4/8] COPY [Review-Filmes.Domain/Review-Filmes.Domain.csproj, Review-Filmes.Domain/]                                          0.0s
 => [build 5/8] RUN dotnet restore "./Review-Filmes.Web/Review-Filmes.Web.csproj"                                                      23.3s
 => [build 6/8] COPY . .                                                                                                                0.1s
 => [build 7/8] WORKDIR /src/Review-Filmes.Web                                                                                          0.1s
 => [build 8/8] RUN dotnet build "./Review-Filmes.Web.csproj" -c Release -o /app/build                                                  7.9s
 => [publish 1/1] RUN dotnet publish "./Review-Filmes.Web.csproj" -c Release -o /app/publish /p:UseAppHost=false                        6.2s
 => [final 2/2] COPY --from=publish /app/publish .                                                                                      0.2s
 => exporting to image                                                                                                                  0.3s
 => => exporting layers                                                                                                                 0.2s
 => => writing image sha256:0246740fc13ebacdc5a12db0f2e89c92df4ea5e6c4cc295936635ca1d9ff561e                                            0.0s
 => => naming to docker.io/marcelodpbarbieri/review-filmes:v1                                                                           0.0s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/x62x2d1odtwno142pbwi850ab

What's next:
    View a summary of image vulnerabilities and recommendations → docker scout quickview
```

```
> docker image ls
REPOSITORY                        TAG            IMAGE ID       CREATED          SIZE
marcelodpbarbieri/review-filmes   v1             0246740fc13e   40 seconds ago   279MB
ghcr.io/k3d-io/k3d-tools          5.7.2          fac39089c616   9 days ago       20.8MB
ghcr.io/k3d-io/k3d-proxy          5.7.2          4fbff1c687c7   9 days ago       61.2MB
rancher/k3s                       v1.29.6-k3s2   568b54aa58cc   2 weeks ago      205MB
```

```
> docker push marcelodpbarbieri/review-filmes:v1  
d6ef6caeff12: Pushed
5f70bf18a086: Pushed
8867c9187a07: Pushed
698640980ef8: Pushed
58fa834ef12a: Pushed
855e51907d3e: Pushed
ad8af893343b: Pushed
2ea3b529cc6c: Pushed
e0781bc8667f: Pushed
v1: digest: sha256:fe59a9e0e0a2fabf33003ba4bde15069371cd05be4baa4798d0fa53821ca0e23 size: 2204
```

https://hub.docker.com/repository/docker/marcelodpbarbieri/review-filmes/general

![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS024.png)

New File (k8s/deployment.yaml)

```yaml
apiVersion:
kind:
metadata:
spec:
```

```
> kubectl api-resources --sort-by=name
```

Deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgre
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgre
    template:
      metadata:
        labels:
          app: postgre        
      spec:
        containers:
          - name: postgre
            image: postgres:13.1
            env:
              - name: POSTGRES_USER
                value: reviewfilmes
              - name: POSTGRES_PASSWORD
                value: reviewfilmes123
              - name: POSTGRES_DB
                value: reviewfilmes
            ports: 
              - containerPort: 5432
```

```
> kubectl apply -f .\k8s\deployment.yaml
deployment.apps/postgre created
```

```
> kubectl get deploy
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
postgre   1/1     1            1           77s
```

```
> kubectl get replicaset
NAME                 DESIRED   CURRENT   READY   AGE
postgre-6f5df599bf   1         1         1       2m36s
```

```
> kubectl get pod
NAME                       READY   STATUS    RESTARTS   AGE
postgre-6f5df599bf-jlmpx   1/1     Running   0          36s
```

```
> kubectl describe pod postgre-6f5df599bf-jlmpx
Name:             postgre-6f5df599bf-jlmpx
Namespace:        default
Priority:         0
Service Account:  default
Node:             k3d-meucluster-agent-1/172.18.0.6
Start Time:       Wed, 24 Jul 2024 10:21:52 -0300
Labels:           app=postgre
                  pod-template-hash=6f5df599bf
Annotations:      <none>
Status:           Running
IP:               10.42.3.3
IPs:
  IP:           10.42.3.3
Controlled By:  ReplicaSet/postgre-6f5df599bf
Containers:
  postgre:
    Container ID:   containerd://d35ce2a361c8192b0cf41ef0f2a650cda52df55874f2ec6e9691be964bfbaab5
    Image:          postgres:13.15
    Image ID:       docker.io/library/postgres@sha256:78ccc7d705706b6d721a2c4644b803c46a58fcd3b33b8daa3622cdf8459bca52
    Port:           5432/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Wed, 24 Jul 2024 10:22:05 -0300
    Ready:          True
    Restart Count:  0
    Environment:
      POSTGRES_USER:      reviewfilmes
      POSTGRES_PASSWORD:  reviewfilmes123
      POSTGRES_DB:        reviewfilmes
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-ds9cm (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-ds9cm:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age    From               Message
  ----    ------     ----   ----               -------
  Normal  Scheduled  4m51s  default-scheduler  Successfully assigned default/postgre-6f5df599bf-jlmpx to k3d-meucluster-agent-1
  Normal  Pulling    4m52s  kubelet            Pulling image "postgres:13.15"
  Normal  Pulled     4m39s  kubelet            Successfully pulled image "postgres:13.15" in 12.47s (12.47s including waiting)
  Normal  Created    4m39s  kubelet            Created container postgre
  Normal  Started    4m39s  kubelet            Started container postgre
```

```
> kubectl describe deployment postgre
Name:                   postgre
Namespace:              default
CreationTimestamp:      Wed, 24 Jul 2024 10:21:52 -0300
Labels:                 <none>
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=postgre
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=postgre
  Containers:
   postgre:
    Image:      postgres:13.15
    Port:       5432/TCP
    Host Port:  0/TCP
    Environment:
      POSTGRES_USER:      reviewfilmes
      POSTGRES_PASSWORD:  reviewfilmes123
      POSTGRES_DB:        reviewfilmes
    Mounts:               <none>
  Volumes:                <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  <none>
NewReplicaSet:   postgre-6f5df599bf (1/1 replicas created)
Events:
  Type    Reason             Age    From                   Message
  ----    ------             ----   ----                   -------
  Normal  ScalingReplicaSet  6m28s  deployment-controller  Scaled up replica set postgre-6f5df599bf to 1
```

Deployment.yaml

```yaml
...

---
apiVersion: v1
kind: Service
metadata:
  name: postgre
spec:
  selector:
    app: postgre
  ports:
    - port: 5432
```

```
> kubectl apply -f .\k8s\deployment.yaml
deployment.apps/postgre unchanged
service/postgre created
```

```
> kubectl get service
NAME         TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE
kubernetes   ClusterIP   10.43.0.1     <none>        443/TCP    75m
postgre      ClusterIP   10.43.99.92   <none>        5432/TCP   27s
```

```
> kubectl get all
NAME                           READY   STATUS    RESTARTS   AGE
pod/postgre-6f5df599bf-jlmpx   1/1     Running   0          14m

NAME                 TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE
service/kubernetes   ClusterIP   10.43.0.1     <none>        443/TCP    76m
service/postgre      ClusterIP   10.43.99.92   <none>        5432/TCP   84s

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/postgre   1/1     1            1           14m

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/postgre-6f5df599bf   1         1         1       14m
```

```
> kubectl port-forward service/postgre 5432:5432
Forwarding from 127.0.0.1:5432 -> 5432
Forwarding from [::1]:5432 -> 5432
Handling connection for 5432
Handling connection for 5432
Handling connection for 5432
```

DBeaver

Deployment.yaml:

```yaml
...

---
# Deploy da Aplicação Web
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reviewfilmes
spec:
  replicas: 1
  selector:
    matchLabels:
      app: reviewfilmes
  template:
    metadata:
      labels:
        app: reviewfilmes        
    spec:
      containers:
        - name: reviewfilmes
          image: marcelodpbarbieri/review-filmes:v1
          env:
            - name: ASPNETCORE_HTTP_PORTS
              value: "8080"
            - name: ConnectionStrings__DefaultConnection
              value: "Host=postgre;Database=reviewfilmes;Username=reviewfilmes;Password=reviewfilmes123"
          ports: 
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: reviewfilmes
spec:
  selector:
    app: reviewfilmes
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30000
  type: NodePort
```

```
> kubectl apply -f .\k8s\deployment.yaml
deployment.apps/postgre unchanged
service/postgre unchanged
deployment.apps/reviewfilmes created
service/reviewfilmes created
```

```
> kubectl get all
NAME                               READY   STATUS    RESTARTS   AGE
pod/postgre-6f5df599bf-jlmpx       1/1     Running   0          30m
pod/reviewfilmes-9fbcd7745-59fkb   1/1     Running   0          20s

NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service/kubernetes     ClusterIP   10.43.0.1      <none>        443/TCP        92m
service/postgre        ClusterIP   10.43.99.92    <none>        5432/TCP       17m
service/reviewfilmes   NodePort    10.43.130.83   <none>        80:30000/TCP   20s

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/postgre        1/1     1            1           30m
deployment.apps/reviewfilmes   1/1     1            1           20s

NAME                                     DESIRED   CURRENT   READY   AGE
replicaset.apps/postgre-6f5df599bf       1         1         1       30m
replicaset.apps/reviewfilmes-9fbcd7745   1         1         1       20s
```

http://localhost:30000/

1 replica:

```
> kubectl get pod
NAME                           READY   STATUS    RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running   0          34m
reviewfilmes-9fbcd7745-59fkb   1/1     Running   0          3m48s
```

Testar a resiliência:

```
> kubectl get pod
NAME                           READY   STATUS    RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running   0          35m
reviewfilmes-9fbcd7745-59fkb   1/1     Running   0          5m12s

> kubectl delete pod reviewfilmes-9fbcd7745-59fkb
pod "reviewfilmes-9fbcd7745-59fkb" deleted

> kubectl get pod
NAME                           READY   STATUS              RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running             0          36m
reviewfilmes-9fbcd7745-75z6r   0/1     ContainerCreating   0          3s

> kubectl get pod
NAME                           READY   STATUS    RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running   0          36m
reviewfilmes-9fbcd7745-75z6r   1/1     Running   0          60s
```

```
> kubectl get pod
NAME                           READY   STATUS    RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running   0          47m
reviewfilmes-9fbcd7745-x8nnw   1/1     Running   0          34s

> kubectl delete pod reviewfilmes-9fbcd7745-x8nnw  && kubectl get pods --watch
pod "reviewfilmes-9fbcd7745-x8nnw" deleted
NAME                           READY   STATUS              RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running             0          47m
reviewfilmes-9fbcd7745-tfnl4   0/1     ContainerCreating   0          1s
reviewfilmes-9fbcd7745-tfnl4   1/1     Running             0          1s
```

Replicas: 10

```
> kubectl apply -f .\k8s\deployment.yaml
deployment.apps/postgre unchanged
service/postgre unchanged
deployment.apps/reviewfilmes configured
service/reviewfilmes unchanged
```

```
> kubectl get all
NAME                               READY   STATUS              RESTARTS   AGE
pod/postgre-6f5df599bf-jlmpx       1/1     Running             0          49m
pod/reviewfilmes-9fbcd7745-9t5rj   1/1     Running             0          23s
pod/reviewfilmes-9fbcd7745-br4g9   0/1     ContainerCreating   0          23s
pod/reviewfilmes-9fbcd7745-fxks7   0/1     ContainerCreating   0          23s
pod/reviewfilmes-9fbcd7745-k2gcn   0/1     ContainerCreating   0          23s
pod/reviewfilmes-9fbcd7745-kkhll   0/1     ContainerCreating   0          23s
pod/reviewfilmes-9fbcd7745-ks59n   0/1     ContainerCreating   0          23s
pod/reviewfilmes-9fbcd7745-l6gl4   0/1     ContainerCreating   0          23s
pod/reviewfilmes-9fbcd7745-nxbtt   1/1     Running             0          23s
pod/reviewfilmes-9fbcd7745-tfnl4   1/1     Running             0          2m4s
pod/reviewfilmes-9fbcd7745-wl6fh   1/1     Running             0          23s

NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service/kubernetes     ClusterIP   10.43.0.1      <none>        443/TCP        111m
service/postgre        ClusterIP   10.43.99.92    <none>        5432/TCP       36m
service/reviewfilmes   NodePort    10.43.130.83   <none>        80:30000/TCP   19m

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/postgre        1/1     1            1           49m
deployment.apps/reviewfilmes   4/10    10           4           19m

NAME                                     DESIRED   CURRENT   READY   AGE
replicaset.apps/postgre-6f5df599bf       1         1         1       49m
replicaset.apps/reviewfilmes-9fbcd7745   10        10        4       19m
```

```
> kubectl get pod
NAME                           READY   STATUS    RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running   0          50m
reviewfilmes-9fbcd7745-9t5rj   1/1     Running   0          85s
reviewfilmes-9fbcd7745-br4g9   1/1     Running   0          85s
reviewfilmes-9fbcd7745-fxks7   1/1     Running   0          85s
reviewfilmes-9fbcd7745-k2gcn   1/1     Running   0          85s
reviewfilmes-9fbcd7745-kkhll   1/1     Running   0          85s
reviewfilmes-9fbcd7745-ks59n   1/1     Running   0          85s
reviewfilmes-9fbcd7745-l6gl4   1/1     Running   0          85s
reviewfilmes-9fbcd7745-nxbtt   1/1     Running   0          85s
reviewfilmes-9fbcd7745-tfnl4   1/1     Running   0          3m6s
reviewfilmes-9fbcd7745-wl6fh   1/1     Running   0          85s

> kubectl delete pod reviewfilmes-9fbcd7745-kkhll ; kubectl get pods --watch
pod "reviewfilmes-9fbcd7745-kkhll" deleted
NAME                           READY   STATUS              RESTARTS   AGE
postgre-6f5df599bf-jlmpx       1/1     Running             0          52m
reviewfilmes-9fbcd7745-5tvr9   0/1     ContainerCreating   0          1s
reviewfilmes-9fbcd7745-9t5rj   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-br4g9   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-fxks7   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-k2gcn   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-ks59n   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-l6gl4   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-nxbtt   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-tfnl4   1/1     Running             0          4m36s
reviewfilmes-9fbcd7745-wl6fh   1/1     Running             0          2m55s
reviewfilmes-9fbcd7745-5tvr9   1/1     Running             0          1s
```

# Gerenciamento de Atualização

Alterar o título da aplicação para incluir v2

src/Reveiw-Filmes.Web/Views/Shared/_Layout.cshtml

```html
... 
<h1 class="site-title">Review de Vídeos v2</h1>
...
```

```
> docker build -t marcelodpbarbieri/review-filmes:v2 -f .\src\Review-Filmes.Web\Dockerfile --push .\src\
[+] Building 51.6s (20/20) FINISHED                                                                                     docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                                                    0.0s
 => => transferring dockerfile: 1.04kB                                                                                                  0.0s
 => [internal] load metadata for mcr.microsoft.com/dotnet/sdk:8.0                                                                       0.4s
 => [internal] load metadata for mcr.microsoft.com/dotnet/aspnet:8.0                                                                    0.4s
 => [internal] load .dockerignore                                                                                                       0.0s
 => => transferring context: 464B                                                                                                       0.0s
 => [base 1/2] FROM mcr.microsoft.com/dotnet/aspnet:8.0@sha256:3deda593cf10581cbacfa16a1fbb090353d14beaa65adca4611c7c7a458d66b0         0.0s
 => [build 1/8] FROM mcr.microsoft.com/dotnet/sdk:8.0@sha256:7d0ba26469267b563120456557e38eccef9972cb6b9cfbbd47a50d1218fa7b30           0.0s
 => [internal] load build context                                                                                                       0.0s
 => => transferring context: 14.13kB                                                                                                    0.0s
 => CACHED [build 2/8] WORKDIR /src                                                                                                     0.0s
 => CACHED [build 3/8] COPY [Review-Filmes.Web/Review-Filmes.Web.csproj, Review-Filmes.Web/]                                            0.0s
 => CACHED [build 4/8] COPY [Review-Filmes.Domain/Review-Filmes.Domain.csproj, Review-Filmes.Domain/]                                   0.0s
 => CACHED [build 5/8] RUN dotnet restore "./Review-Filmes.Web/Review-Filmes.Web.csproj"                                                0.0s
 => [build 6/8] COPY . .                                                                                                                0.1s
 => [build 7/8] WORKDIR /src/Review-Filmes.Web                                                                                          0.1s
 => [build 8/8] RUN dotnet build "./Review-Filmes.Web.csproj" -c Release -o /app/build                                                 10.7s
 => [publish 1/1] RUN dotnet publish "./Review-Filmes.Web.csproj" -c Release -o /app/publish /p:UseAppHost=false                       10.2s
 => CACHED [base 2/2] WORKDIR /app                                                                                                      0.0s
 => CACHED [final 1/2] WORKDIR /app                                                                                                     0.0s
 => [final 2/2] COPY --from=publish /app/publish .                                                                                      0.3s
 => exporting to image                                                                                                                  0.4s
 => => exporting layers                                                                                                                 0.3s
 => => writing image sha256:5fb29d993d55bd2b974d5ef077a8e6267a90b7ae13ace64be5f498a12c28b0bf                                            0.0s
 => => naming to docker.io/marcelodpbarbieri/review-filmes:v2                                                                           0.0s
 => pushing marcelodpbarbieri/review-filmes:v2 with docker                                                                             25.6s
 => => pushing layer 6d588b0deaa1                                                                                                      20.4s
 => => pushing layer 5f70bf18a086                                                                                                      24.7s
 => => pushing layer 8867c9187a07                                                                                                      24.7s
 => => pushing layer 698640980ef8                                                                                                      24.7s
 => => pushing layer 58fa834ef12a                                                                                                      24.7s
 => => pushing layer 855e51907d3e                                                                                                      24.7s
 => => pushing layer ad8af893343b                                                                                                      24.7s
 => => pushing layer 2ea3b529cc6c                                                                                                      24.7s
 => => pushing layer e0781bc8667f                                                                                                      24.7s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/atlmal4oq4q82ev9yx67azx1x
```

Deployment.yaml:

```
...
image: marcelodpbarbieri/review-filmes:v2
...
```

```
> kubectl apply -f .\k8s\deployment.yaml && kubectl get replicaset,pods --watch
deployment.apps/postgre unchanged
service/postgre unchanged
deployment.apps/reviewfilmes unchanged
service/reviewfilmes unchanged
NAME                      DESIRED   CURRENT   READY   AGE
postgre-6f5df599bf        1         1         1       66m
reviewfilmes-57d46874db   10        10        10      2m38s
reviewfilmes-9fbcd7745    0         0         0       35m
NAME                            READY   STATUS    RESTARTS   AGE
postgre-6f5df599bf-jlmpx        1/1     Running   0          66m
reviewfilmes-57d46874db-5fv5b   1/1     Running   0          2m20s
reviewfilmes-57d46874db-9zppc   1/1     Running   0          2m39s
reviewfilmes-57d46874db-ctzlz   1/1     Running   0          2m24s
reviewfilmes-57d46874db-fnh6x   1/1     Running   0          2m39s
reviewfilmes-57d46874db-jb6tk   1/1     Running   0          2m39s
reviewfilmes-57d46874db-jhdmw   1/1     Running   0          2m21s
reviewfilmes-57d46874db-psx4d   1/1     Running   0          2m39s
reviewfilmes-57d46874db-tvdzg   1/1     Running   0          2m22s
reviewfilmes-57d46874db-v695p   1/1     Running   0          2m25s
reviewfilmes-57d46874db-zxwwn   1/1     Running   0          2m39s
```

http://localhost:30000/

- REVIEW DE VÍDEOS V2

> Extensão do Navegador: AutoRefresh Plus

# Rollback

```
> kubectl rollout history deployment reviewfilmes
deployment.apps/reviewfilmes
REVISION  CHANGE-CAUSE
2         <none>
3         <none>

> kubectl rollout undo deployment reviewfilmes ; kubectl get pods --watch
deployment.apps/reviewfilmes rolled back
```

```
> kubectl rollout undo deployment reviewfilmes ; kubectl get pods --watch
deployment.apps/reviewfilmes rolled back
NAME                            READY   STATUS              RESTARTS   AGE
postgre-6f5df599bf-jlmpx        1/1     Running             0          74m
reviewfilmes-57d46874db-599v5   1/1     Running             0          92s
reviewfilmes-57d46874db-7th9p   1/1     Running             0          91s
reviewfilmes-57d46874db-8vlkn   1/1     Terminating         0          91s
reviewfilmes-57d46874db-94dwt   1/1     Running             0          94s
reviewfilmes-57d46874db-lc7fl   1/1     Running             0          94s
reviewfilmes-57d46874db-p9nh7   1/1     Running             0          91s
reviewfilmes-57d46874db-pzwb4   1/1     Running             0          94s
reviewfilmes-57d46874db-tbl8t   1/1     Running             0          90s
reviewfilmes-57d46874db-vv7zq   1/1     Running             0          94s
reviewfilmes-57d46874db-xnwwd   1/1     Terminating         0          94s
reviewfilmes-9fbcd7745-66d2j    0/1     ContainerCreating   0          0s
reviewfilmes-9fbcd7745-dvjc6    0/1     ContainerCreating   0          1s
reviewfilmes-9fbcd7745-pdrvf    0/1     ContainerCreating   0          1s
reviewfilmes-9fbcd7745-t866g    0/1     ContainerCreating   0          0s
reviewfilmes-9fbcd7745-wzsvh    0/1     ContainerCreating   0          1s
reviewfilmes-57d46874db-8vlkn   0/1     Terminating         0          91s
reviewfilmes-57d46874db-xnwwd   0/1     Terminating         0          94s
reviewfilmes-57d46874db-8vlkn   0/1     Terminating         0          91s
reviewfilmes-57d46874db-8vlkn   0/1     Terminating         0          92s
reviewfilmes-57d46874db-8vlkn   0/1     Terminating         0          92s
reviewfilmes-57d46874db-xnwwd   0/1     Terminating         0          95s
reviewfilmes-57d46874db-xnwwd   0/1     Terminating         0          95s
reviewfilmes-57d46874db-xnwwd   0/1     Terminating         0          95s
reviewfilmes-9fbcd7745-66d2j    1/1     Running             0          2s
reviewfilmes-9fbcd7745-dvjc6    1/1     Running             0          3s
reviewfilmes-9fbcd7745-wzsvh    1/1     Running             0          3s
reviewfilmes-9fbcd7745-t866g    1/1     Running             0          2s
reviewfilmes-57d46874db-pzwb4   1/1     Terminating         0          96s
reviewfilmes-9fbcd7745-2gkfx    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-pdrvf    1/1     Running             0          3s
reviewfilmes-9fbcd7745-2gkfx    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-2gkfx    0/1     ContainerCreating   0          0s
reviewfilmes-57d46874db-7th9p   1/1     Terminating         0          94s
reviewfilmes-57d46874db-599v5   1/1     Terminating         0          95s
reviewfilmes-57d46874db-vv7zq   1/1     Terminating         0          97s
reviewfilmes-9fbcd7745-vb9b5    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-vb9b5    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-lmnd7    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-wm9gk    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-wm9gk    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-lmnd7    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-vb9b5    0/1     ContainerCreating   0          0s
reviewfilmes-9fbcd7745-lmnd7    0/1     ContainerCreating   0          1s
reviewfilmes-9fbcd7745-wm9gk    0/1     ContainerCreating   0          1s
reviewfilmes-9fbcd7745-dg5nm    0/1     Pending             0          0s
reviewfilmes-57d46874db-p9nh7   1/1     Terminating         0          95s
reviewfilmes-9fbcd7745-dg5nm    0/1     Pending             0          0s
reviewfilmes-9fbcd7745-dg5nm    0/1     ContainerCreating   0          1s
reviewfilmes-9fbcd7745-2gkfx    1/1     Running             0          3s
reviewfilmes-57d46874db-7th9p   0/1     Terminating         0          96s
reviewfilmes-57d46874db-pzwb4   0/1     Terminating         0          99s
reviewfilmes-57d46874db-lc7fl   1/1     Terminating         0          99s
reviewfilmes-57d46874db-vv7zq   0/1     Terminating         0          99s
reviewfilmes-57d46874db-pzwb4   0/1     Terminating         0          100s
reviewfilmes-57d46874db-599v5   0/1     Terminating         0          98s
reviewfilmes-57d46874db-pzwb4   0/1     Terminating         0          100s
reviewfilmes-57d46874db-pzwb4   0/1     Terminating         0          100s
reviewfilmes-57d46874db-7th9p   0/1     Terminating         0          97s
reviewfilmes-57d46874db-p9nh7   0/1     Terminating         0          98s
reviewfilmes-57d46874db-vv7zq   0/1     Terminating         0          101s
reviewfilmes-57d46874db-p9nh7   0/1     Terminating         0          98s
reviewfilmes-57d46874db-p9nh7   0/1     Terminating         0          98s
reviewfilmes-57d46874db-p9nh7   0/1     Terminating         0          98s
reviewfilmes-57d46874db-7th9p   0/1     Terminating         0          98s
reviewfilmes-57d46874db-7th9p   0/1     Terminating         0          98s
reviewfilmes-57d46874db-599v5   0/1     Terminating         0          100s
reviewfilmes-9fbcd7745-vb9b5    1/1     Running             0          5s
reviewfilmes-57d46874db-vv7zq   0/1     Terminating         0          102s
reviewfilmes-9fbcd7745-dg5nm    1/1     Running             0          4s
reviewfilmes-57d46874db-vv7zq   0/1     Terminating         0          102s
reviewfilmes-9fbcd7745-lmnd7    1/1     Running             0          5s
reviewfilmes-57d46874db-tbl8t   1/1     Terminating         0          98s
reviewfilmes-57d46874db-599v5   0/1     Terminating         0          100s
reviewfilmes-9fbcd7745-wm9gk    1/1     Running             0          6s
reviewfilmes-57d46874db-599v5   0/1     Terminating         0          101s
reviewfilmes-57d46874db-94dwt   1/1     Terminating         0          103s
reviewfilmes-57d46874db-lc7fl   0/1     Terminating         0          103s
reviewfilmes-57d46874db-lc7fl   0/1     Terminating         0          103s
reviewfilmes-57d46874db-lc7fl   0/1     Terminating         0          104s
reviewfilmes-57d46874db-lc7fl   0/1     Terminating         0          104s
reviewfilmes-57d46874db-tbl8t   0/1     Terminating         0          101s
reviewfilmes-57d46874db-tbl8t   0/1     Terminating         0          101s
reviewfilmes-57d46874db-tbl8t   0/1     Terminating         0          101s
reviewfilmes-57d46874db-tbl8t   0/1     Terminating         0          101s
reviewfilmes-57d46874db-94dwt   0/1     Terminating         0          107s
reviewfilmes-57d46874db-94dwt   0/1     Terminating         0          107s
reviewfilmes-57d46874db-94dwt   0/1     Terminating         0          107s
reviewfilmes-57d46874db-94dwt   0/1     Terminating         0          107s
```

