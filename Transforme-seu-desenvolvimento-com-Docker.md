
# Docker

## Container

```
docker container run hello-world
```

```
docker container run --name meucontainer hello-world
```

```
docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
803bfc054a05   hello-world   "/hello"   12 seconds ago   Exited (0) 11 seconds ago             meucontainer
5035b375ea88   hello-world   "/hello"   3 minutes ago    Exited (0) 3 minutes ago              distracted_beaver
```

```
container rm 5035b375ea88
ccontainer rm meucontainer
docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
```

```
docker container run --rm hello-world
docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
```

### PostgreSQL

http:\\hub.docker.com 

```
docker container run -e POSTGRES_PASSWORD=newspwd -e POSTGRES_USER=newsuser -e POSTGRES_DB=newsdb -d -p 5432:5432 postgres
docker container ls
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                    NAMES
90a0e06f8414   postgres   "docker-entrypoint.s…"   12 seconds ago   Up 11 seconds   0.0.0.0:5432->5432/tcp   cool_lehmann

docker container exec -it f5977f96b16a /bin/bash
```


```
docker container stop 90a0e06f8414 
docker container rm 90a0e06f8414 

docker container rm -f 90a0e06f8414 
```


## Imagem

https://github.com/KubeDev/conversao-temperatura

fork

https://github.com/marcelobarbieri/conversao-temperatura

```
git clone https://github.com/marcelobarbieri/conversao-temperatura.git
```

Node.js (https://nodejs.org/en)

```
node --version
20.15.1
```

```
cd /src
npm install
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
node server.js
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
cd src/
docker build -t conversao-temperatura .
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
docker image ls
REPOSITORY              TAG         IMAGE ID       CREATED          SIZE
conversao-temperatura   latest      1f86dc2e3339   43 seconds ago   1.16GB
```

```
docker image prune
docker container run -d -p 8080:8080 conversao-temperatura
Servidor rodando na porta 8080
```

http://localhost:8080/

```
> docker container ls
CONTAINER ID   IMAGE                   COMMAND                  CREATED              STATUS              PORTS                    NAMES
12f7fd460656   conversao-temperatura   "docker-entrypoint.s…"   About a minute ago   Up About a minute   0.0.0.0:8080->8080/tcp   peaceful_williamson
```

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

Tecnologias:
- Docker
- Kubernetes
- K3D
- Cloud AWS
- GitHub Actions
- Prometheus
- Grafana
- ArgoCD

Links:
- https://excalidraw.com/
- https://dbeaver.io/
- http:\\hub.docker.com 
- https://nodejs.org/en
