
# Docker

## Container

```
> docker container run hello-world
```

```
> docker container run --name meucontainer hello-world
```

```
> docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
803bfc054a05   hello-world   "/hello"   12 seconds ago   Exited (0) 11 seconds ago             meucontainer
5035b375ea88   hello-world   "/hello"   3 minutes ago    Exited (0) 3 minutes ago              distracted_beaver
```

```
> container rm 5035b375ea88
> container rm meucontainer
> docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
```

```
> docker container run --rm hello-world
> docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
```

### PostgreSQL

http:\\hub.docker.com 

```
> docker container run -e POSTGRES_PASSWORD=newspwd -e POSTGRES_USER=newsuser -e POSTGRES_DB=newsdb -d -p 5432:5432 postgres
> docker container ls
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                    NAMES
90a0e06f8414   postgres   "docker-entrypoint.s…"   12 seconds ago   Up 11 seconds   0.0.0.0:5432->5432/tcp   cool_lehmann

> docker container exec -it f5977f96b16a /bin/bash
```


```
> docker container stop 90a0e06f8414 
> docker container rm 90a0e06f8414 

> docker container rm -f 90a0e06f8414 
```


## Imagem

https://github.com/KubeDev/conversao-temperatura

fork

https://github.com/marcelobarbieri/conversao-temperatura

```
> git clone https://github.com/marcelobarbieri/conversao-temperatura.git
```

Node.js (https://nodejs.org/en)

```
> node --version
20.15.1
```

```
> cd /src
> npm install
added 153 packages, and audited 154 packages in 2s

27 packages are looking for funding
  run `npm fund` for details

4 vulnerabilities (2 moderate, 2 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
npm notice
npm notice New minor version of npm available! 10.7.0 -> 10.8.2
npm notice Changelog: https://github.com/npm/cli/releases/tag/v10.8.2
npm notice To update run: npm install -g npm@10.8.2
npm notice
```

```
> node server.js
Servidor rodando na porta 8080
```

http://localhost:8080/

Newfile (src/Dockerfile)

```docker
FROM node
WORKDIR /app			[CACHED]
COPY package*.json .		[CACHED]
RUN npm install			[CACHED]
COPY . .			[CACHED]
CMD ["node","server.js"]
EXPOSE 8080
```

|COMANDOS   |Descrição                                                                                     |
|:---       |:---                                                                                          |
|FROM       | inicializa o build de uma imagem a partir de uma imagem base                                 |
|RUN        | executa um comando                                                                           |
|LABEL      | adiciona metadados a imagem                                                                  |
|CMD        | define o comando e/ou os parâmetros padrão                                                   |
|EXPOSE     | define que o container precisa expor a porta em questão                                      |
|ARG        | define um argumento para ser usado no processo de construção                                 |
|ENV        | define variáveis de ambiente                                                                 |
|ADD        | copia arquivos ou diretórios ou arquivos remotos e adiciona ao sistema de arquivos da imagem |
|COPY       | copia arquivos ou diretórios e adiciona ao sistema de arquivos da imagem                     |
|ENTRYPOINT | ajuda você a configurar um container que pode ser executado como um executável               |
|VOLUME     | define volumes que devem ser definidos                                                       |
|WORKDIR    | define o seu diretório corrente                                                              |

```
> cd src/
> docker build -t conversao-temperatura .
[+] Building 29.6s (10/10) FINISHED                                                                docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                               0.1s
 => => transferring dockerfile: 148B                                                                               0.0s
 => [internal] load metadata for docker.io/library/node:latest                                                     2.0s
 => [internal] load .dockerignore                                                                                  0.0s
 => => transferring context: 2B                                                                                    0.0s
 => [1/5] FROM docker.io/library/node:latest@sha256:d885885ad8e100d27b65e7837075afea042cc8515ec066cd82cdf34e26fc  21.8s
 => => resolve docker.io/library/node:latest@sha256:d885885ad8e100d27b65e7837075afea042cc8515ec066cd82cdf34e26fc9  0.0s
 => => sha256:a18c05b559a62b7530390cbf9720e737fe04178530b8f5c49dbaac8f1c5f3a89 2.49kB / 2.49kB                     0.0s
 => => sha256:3dbed71fc5444cf6889a21b002de3e7805e810aa88f91a9ca941b4e3880246d1 64.14MB / 64.14MB                   5.0s
 => => sha256:e9aef93137af6e967e7242f3b3c8ecd8e6f571d1e6fdd9e72db0befeeae3cf13 49.55MB / 49.55MB                   3.9s
 => => sha256:58b365fa3e8dc16e70d89fab0e91f5242feb38ae3cfeb6655e654209ea109333 24.05MB / 24.05MB                   4.6s
 => => sha256:d885885ad8e100d27b65e7837075afea042cc8515ec066cd82cdf34e26fc9fb8 6.41kB / 6.41kB                     0.0s
 => => sha256:743c6c23d6f7bb76172a9821d9db119c97d0be42141daac599379014a6912006 6.60kB / 6.60kB                     0.0s
 => => sha256:ae70830af8b64968596022cd9041ce522f0c77eab5419b19e169b53582c69e3f 211.23MB / 211.23MB                13.0s
 => => extracting sha256:e9aef93137af6e967e7242f3b3c8ecd8e6f571d1e6fdd9e72db0befeeae3cf13                          2.9s
 => => sha256:07a1f9395a221134530a3e4209f054d12947ce191410898aea6f9d870be43314 3.33kB / 3.33kB                     4.9s
 => => sha256:d107d370d86468c8106f1b08b2df38c4ee6cc768f96569ec33298b01e643cca8 53.11MB / 53.11MB                   8.1s
 => => sha256:b5934cc7554868900d03e5954fd2cc5a92832080a1975fd0094d7b928849efcf 1.25MB / 1.25MB                     5.6s
 => => sha256:56d2ff21017fb356c47ccd63c94f34c65df851285c8d6d2ffecc081aabfe56ad 446B / 446B                         5.9s
 => => extracting sha256:58b365fa3e8dc16e70d89fab0e91f5242feb38ae3cfeb6655e654209ea109333                          0.7s
 => => extracting sha256:3dbed71fc5444cf6889a21b002de3e7805e810aa88f91a9ca941b4e3880246d1                          3.2s
 => => extracting sha256:ae70830af8b64968596022cd9041ce522f0c77eab5419b19e169b53582c69e3f                          5.9s
 => => extracting sha256:07a1f9395a221134530a3e4209f054d12947ce191410898aea6f9d870be43314                          0.0s
 => => extracting sha256:d107d370d86468c8106f1b08b2df38c4ee6cc768f96569ec33298b01e643cca8                          2.3s
 => => extracting sha256:b5934cc7554868900d03e5954fd2cc5a92832080a1975fd0094d7b928849efcf                          0.0s
 => => extracting sha256:56d2ff21017fb356c47ccd63c94f34c65df851285c8d6d2ffecc081aabfe56ad                          0.0s
 => [internal] load build context                                                                                  1.3s
 => => transferring context: 19.65MB                                                                               1.3s
 => [2/5] WORKDIR /app                                                                                             2.6s
 => [3/5] COPY package*.json .                                                                                     0.0s
 => [4/5] RUN npm install                                                                                          2.5s
 => [5/5] COPY . .                                                                                                 0.2s
 => exporting to image                                                                                             0.2s
 => => exporting layers                                                                                            0.2s
 => => writing image sha256:1f86dc2e3339c1925bf693c31f53f071342cfe1b545da1e4da0a91341a271b74                       0.0s
 => => naming to docker.io/library/conversao-temperatura                                                           0.0s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/7ru28n53z7s2cb2bd3efiit2k

What's next:
    View a summary of image vulnerabilities and recommendations → docker scout quickview
```


```
> docker image ls
REPOSITORY              TAG         IMAGE ID       CREATED          SIZE
conversao-temperatura   latest      1f86dc2e3339   43 seconds ago   1.16GB
```

```
> docker image prune
> docker container run -d -p 8080:8080 conversao-temperatura
Servidor rodando na porta 8080
```

http://localhost:8080/

```
> docker container ls
CONTAINER ID   IMAGE                   COMMAND                  CREATED              STATUS              PORTS                    NAMES
12f7fd460656   conversao-temperatura   "docker-entrypoint.s…"   About a minute ago   Up About a minute   0.0.0.0:8080->8080/tcp   peaceful_williamson
```

## Docker Registry

https://hub.docker.com/

```
> docker image ls
REPOSITORY              TAG         IMAGE ID       CREATED         SIZE
conversao-temperatura   latest      1f86dc2e3339   2 hours ago     1.16GB
```

- namespace/repository:tag
- marcelodpbarbieri/conversao-temperatura:v1

```
> docker tag conversao-temperatura marcelodpbarbieri/conversao-temperatura:v1
> docker image ls
REPOSITORY                                TAG         IMAGE ID       CREATED         SIZE
conversao-temperatura                     latest      1f86dc2e3339   2 hours ago     1.16GB
marcelodpbarbieri/conversao-temperatura   v1          1f86dc2e3339   2 hours ago     1.16GB
```

```
> docker login
Log in with your Docker ID or email address to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com/ to create one.
You can log in with your password or a Personal Access Token (PAT). Using a limited-scope PAT grants better security and is required for organizations using SSO. Learn more at https://docs.docker.com/go/access-tokens/

Username: marcelodpbarbieri
Password:

Login Succeeded
```

```
> docker logout
```

```
> docker push marcelodpbarbieri/conversao-temperatura:v1
The push refers to repository [docker.io/marcelodpbarbieri/conversao-temperatura]
d9573d9dfb6f: Pushed
4b4eda9d3cdf: Pushed
b5643a20c41a: Pushed
61a148cc672d: Pushed
eb8960559c06: Mounted from library/node
a2b73783c993: Mounted from library/node
afdc25fcf5b7: Mounted from library/node
fade3b0815f2: Mounted from library/node
b11bb163e263: Mounted from library/node
b779a72428fa: Mounted from library/node
8ada682d3780: Mounted from library/node
15bb10f9bb3a: Mounted from library/node
v1: digest: sha256:7c4e5b5cb92d6a76c03b912edab9159ae1e9d231acafeb6f65e3e8eadce52aa4 size: 2842
```

```
> docker tag marcelodpbarbieri/conversao-temperatura:v1 docker tag marcelodpbarbieri/conversao-temperatura:latest
> docker tag marcelodpbarbieri/conversao-temperatura:v1 docker tag marcelodpbarbieri/conversao-temperatura
```

```
> docker push marcelodpbarbieri/conversao-temperatura
The push refers to repository [docker.io/marcelodpbarbieri/conversao-temperatura]
d9573d9dfb6f: Layer already exists
4b4eda9d3cdf: Layer already exists
b5643a20c41a: Layer already exists
61a148cc672d: Layer already exists
eb8960559c06: Layer already exists
a2b73783c993: Layer already exists
afdc25fcf5b7: Layer already exists
fade3b0815f2: Layer already exists
b11bb163e263: Layer already exists
b779a72428fa: Layer already exists
8ada682d3780: Layer already exists
15bb10f9bb3a: Layer already exists
latest: digest: sha256:7c4e5b5cb92d6a76c03b912edab9159ae1e9d231acafeb6f65e3e8eadce52aa4 size: 2842
```

```
> node --version
v20.15.1
```

Dockerfile:
```
FROM node:20.15.1
...
```

Create New File (src/.dockerignore):

```
node_modules/
```

```
> docker build -t marcelodpbarbieri/conversao-temperatura:v1 --push .
[+] Building 32.1s (12/12) FINISHED                                                                                                  docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                                                                 0.0s
 => => transferring dockerfile: 158B                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/node:20.15.1                                                                                      3.5s
 => [auth] library/node:pull token for registry-1.docker.io                                                                                          0.0s
 => [internal] load .dockerignore                                                                                                                    0.0s
 => => transferring context: 55B                                                                                                                     0.0s
 => [1/5] FROM docker.io/library/node:20.15.1@sha256:786005cf39792f7046bcd66491056c26d2dbcc669c072d1a1e4ef4fcdddd26eb                                4.9s
 => => resolve docker.io/library/node:20.15.1@sha256:786005cf39792f7046bcd66491056c26d2dbcc669c072d1a1e4ef4fcdddd26eb                                0.0s
 => => sha256:61accb8c79fc9a7c9d03888942c5e260e0370e7e85b0350ab59301d0b35d2712 3.32kB / 3.32kB                                                       0.3s
 => => sha256:711b977faa4ed044e3e66a6a90c0e44d7e573737138855d1f2a0b7e0b017f706 1.25MB / 1.25MB                                                       1.0s
 => => sha256:f51887373605112f7af9bd352026c188b68ad9c4569e77fbc83fee65ddbe7212 48.02MB / 48.02MB                                                     2.4s
 => => sha256:786005cf39792f7046bcd66491056c26d2dbcc669c072d1a1e4ef4fcdddd26eb 6.41kB / 6.41kB                                                       0.0s
 => => sha256:46925b1ff6cc1e7948873eaf83d54167d9ec3d3ed63a80a7f4d0cb9f390e8b8c 2.49kB / 2.49kB                                                       0.0s
 => => sha256:f5e5f14fc86ef5fd321fc13231fb6b20beccd189476b78c0d456bb0c8ad6ae72 6.60kB / 6.60kB                                                       0.0s
 => => extracting sha256:61accb8c79fc9a7c9d03888942c5e260e0370e7e85b0350ab59301d0b35d2712                                                            0.0s
 => => sha256:322f1716fc6a07aa0437fb563d7646957526544948090aad0db9f8e74e962211 443B / 443B                                                           0.7s
 => => extracting sha256:f51887373605112f7af9bd352026c188b68ad9c4569e77fbc83fee65ddbe7212                                                            2.1s
 => => extracting sha256:711b977faa4ed044e3e66a6a90c0e44d7e573737138855d1f2a0b7e0b017f706                                                            0.0s
 => => extracting sha256:322f1716fc6a07aa0437fb563d7646957526544948090aad0db9f8e74e962211                                                            0.0s
 => [internal] load build context                                                                                                                    0.1s
 => => transferring context: 560B                                                                                                                    0.1s
 => [2/5] WORKDIR /app                                                                                                                               0.2s
 => [3/5] COPY package*.json .                                                                                                                       0.0s
 => [4/5] RUN npm install                                                                                                                            2.7s
 => [5/5] COPY . .                                                                                                                                   0.0s
 => exporting to image                                                                                                                               0.2s
 => => exporting layers                                                                                                                              0.2s
 => => writing image sha256:4a405cea9df3b222d92e97d314f1d9ef181a4ff4a4c4f9572e67608f57bb0fc3                                                         0.0s
 => => naming to docker.io/marcelodpbarbieri/conversao-temperatura:v1                                                                                0.0s
 => pushing marcelodpbarbieri/conversao-temperatura:v1 with docker                                                                                  17.8s
 => => pushing layer 7d54eacd11a6                                                                                                                    7.5s
 => => pushing layer 754d343ae5a2                                                                                                                   12.8s
 => => pushing layer 316f5c02a9bb                                                                                                                    3.6s
 => => pushing layer 09ad21ccdd4f                                                                                                                    6.2s
 => => pushing layer 053e37f7b8b4                                                                                                                   17.1s
 => => pushing layer 82947eb58aa1                                                                                                                   17.1s
 => => pushing layer 9946fa088864                                                                                                                   17.1s
 => => pushing layer 838d941bd7ea                                                                                                                   17.1s
 => => pushing layer b11bb163e263                                                                                                                   17.1s
 => => pushing layer b779a72428fa                                                                                                                   17.1s
 => => pushing layer 8ada682d3780                                                                                                                   17.1s
 => => pushing layer 15bb10f9bb3a                                                                                                                   17.1s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/mw7jwcdi78fd17utkdeylgck5
```

```
> docker tag marcelodpbarbieri/conversao-temperatura:v1 marcelodpbarbieri/conversao-temperatura
> docker push marcelodpbarbieri/conversao-temperatura
Using default tag: latest
The push refers to repository [docker.io/marcelodpbarbieri/conversao-temperatura]
7d54eacd11a6: Layer already exists
754d343ae5a2: Layer already exists
316f5c02a9bb: Layer already exists
09ad21ccdd4f: Layer already exists
053e37f7b8b4: Layer already exists
82947eb58aa1: Layer already exists
9946fa088864: Layer already exists
838d941bd7ea: Layer already exists
b11bb163e263: Layer already exists
b779a72428fa: Layer already exists
8ada682d3780: Layer already exists
15bb10f9bb3a: Layer already exists
latest: digest: sha256:e476dd116ce97e53ad47fdbcf33fa9804e7ee0449f91aa049e63e040f8aac186 size: 2840
```

```
> docker container run -d -p 8080:8080 marcelodpbarbieri/conversao-temperatura:v1
1c418605d9a7af72990029b99719002208adac2cedca2a87aa27971e236a04c9
```

http://localhost:8080

---

Assuntos:
- DevOps
- CI/CD
- Docker
- Docker Hub
- Kubernetes K3D
- C#
- .NET
- Git
- GitHub
- GitHub Actions
- Prometheus
- Grafana
- ArgoCD
- GitOps

Links:
- https://dbeaver.io/
- https://excalidraw.com/
- https://hub.docker.com 
- https://nodejs.org/en


Tecnologias:
- Docker
- Kubernetes
- K3D
- Cloud AWS
- GitHub Actions
- Prometheus
- Grafana
- ArgoCD

