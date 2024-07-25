![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS026.png)

# Integração Contínua

* Codificação
* Commit
* Build
* Teste
* Geração do pacote de entrega

# Deploy Contínuo

* Release
* Teste
* Aceite
* Deploy em produção

# GitHub

* Workflow
* Events
* Jobs
* Steps
* Actions
* Runners

# Projeto

Repositório: [Review Filmes](https://github.com/marcelobarbieri/devops-review-filmes)

> Fazer o deploy na AWS: [Deploy Rápido e Seguro na AWS](https://github.com/marcelobarbieri/devops-imersao-devops4devs/wiki/3-Deploy-%C3%A1gil-e-seguro-na-AWS)

# GitHub Actions

Setup a workflow yourself

.github/workflows/main.yml:

```yaml
name: CI-CD
on:
  push:
    branches: ["main"]
  workflow_dispatch:
  
jobs:
  CI:
    runs-on: ubuntu-latest
    steps:
      - name: Passo 1
        run: echo "Construir a imagem da aplicação"
      - name: Passo 2
        run: echo "Publicar a imagem no Docker Hub"
  CD:
    runs-on: ubuntu-lates
    steps:
      - name: Passo 1
        run: echo "Deploy da aplicação"
```

> A tecla "." abre o editor de código VSCode Web

[GitHub Marketplace](https://github.com/marketplace)

.github/workflows/main.yml:

```yaml
# Deploy do Postgre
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
          image: postgres:13.15
          env:
            - name: POSTGRES_USER
              value: reviewfilmes
            - name: POSTGRES_PASSWORD
              value: reviewfilmes123
            - name: POSTGRES_DB
              value: reviewfilmes
          ports: 
            - containerPort: 5432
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
---
# Deploy da Aplicação Web
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reviewfilmes
spec:
  replicas: 10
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
      # nodePort: 30000
  # type: NodePort
  type: LoadBalancer

```

