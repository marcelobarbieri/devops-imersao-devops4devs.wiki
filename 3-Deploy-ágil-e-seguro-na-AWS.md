# Cloud Computing

Uso e fornecimento de recursos computacionais como armazenamento, processamento, serviços para execução de aplicações e até soluções completas de software de forma remota pela Internet.

# Vantagens

* Consumo por demanda
* Otimização de custo
* Velocidade de aquisição
* Escala
* Simplicidade de gerenciamento

![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS025.png)

# Região

* Local no mundo onde o Cloud Provider possui recurso computacional
* A escolha da região influencia no tempo de resposta da sua aplicação
* Aplicações com grande resiliência, roda em mais de uma região

# Zona de Disponibilidade

* Data Center do Cloud Provider em uma região
* Mais de uma Zona por Região com grande distanciamento
* Grande velocidade e conectividade entre as zonas
* Possibilidade de resiliência dentro de uma região

[Regiões e Zonas de Disponibilidade](https://aws.amazon.com/pt/about-aws/global-infrastructure/regions_az/)

[Nível Gratuito da AWS](https://aws.amazon.com/pt/free/?trk=b1c4e5b4-42f7-4233-ad94-41d28c4a4e20&sc_channel=ps&s_kwcid=AL!4422!10!71262324285480!71262846404456&ef_id=92a936849ce11c3e0af55026c5ba953b:G:s&msclkid=92a936849ce11c3e0af55026c5ba953b&all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=*all&awsf.Free%20Tier%20Categories=*all)

[Página Inicial do Console](https://us-east-2.console.aws.amazon.com/console/home?nc2=h_ct&src=header-signin&region=us-east-2)

* Billing and Cost Management
  * Create a Budget
* IAM
  * Create a User Group
  * Create a User
  * Enable MFA for root and IMA user
* [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

```
> aws

usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help

aws: error: the following arguments are required: command
```

* Create an Access Key at IAM Users Security Credentials

```
> aws configure
AWS Access Key ID [None]: AKIAQE3ROJHWCKAFJCHK
AWS Secret Access Key [None]:
Default region name [None]: us-east-1
Default output format [None]:
```

* Create AWS Service Roles for use cases:
  * EKS-Cluster named eksClusterRole
  * EC2 for policies named ec2WorkerNode:
    * AmazonEC2ContainerRegistryReadOnly
    * AmazonEKS_CNI_Policy
    * AmazonEKSWorkerNodePolicy
* Create Network using CloudFormation
  * Create stack with new resources (standard) named eksLab
    * Prepare Template: Choose an existing template
    * Specify template: Amazon S3 URL
      * Url: https://s3.us-west-2.amazonaws.com/amazon-eks/cloudformation/2020-10-29/amazon-eks-vpc-private-subnets.yaml
* Create EKS (Elastic Kubernetes Service)
  * Add Cluster - Create
    * Select
      * Cluster Service Role: eksClusterRole
      * VPC: eksLab
      * Security Group: eksLab
      * Cluster endpoint access: Public and private

AWS CLI Terminal

```
> aws eks update-kubeconfig --name eksLab
Added new context arn:aws:eks:us-east-1:010438461932:cluster/eksLab to C:\Users\marce\.kube\config
```

```
> kubectl get pod
No resources found in default namespace.

> kubectl get nodes
No resources found
```

* Create the Nodes for EKS at Compute
  * Add Node Group named default for Node IAM Role ec2WorkerNode only for Private Networks

```
> kubectl get nodes
NAME                              STATUS   ROLES    AGE   VERSION
ip-192-168-153-42.ec2.internal    Ready    <none>   18m   v1.30.0-eks-036c24b
ip-192-168-156-239.ec2.internal   Ready    <none>   18m   v1.30.0-eks-036c24b
ip-192-168-245-30.ec2.internal    Ready    <none>   18m   v1.30.0-eks-036c24b
```

```
> cd <projeto>

> kubectl apply -f .\k8s\deployment.yaml
deployment.apps/postgre created
service/postgre created
deployment.apps/reviewfilmes created
service/reviewfilmes created
```

```
> kubectl get all
NAME                                READY   STATUS    RESTARTS      AGE
pod/postgre-59b4fbfd54-nrl56        1/1     Running   0             59s
pod/reviewfilmes-5d7bc44b98-65bls   1/1     Running   2 (40s ago)   58s
pod/reviewfilmes-5d7bc44b98-9md7h   1/1     Running   2 (42s ago)   58s
pod/reviewfilmes-5d7bc44b98-c9p76   1/1     Running   3 (25s ago)   58s
pod/reviewfilmes-5d7bc44b98-hsch4   1/1     Running   2 (39s ago)   58s
pod/reviewfilmes-5d7bc44b98-hsslr   1/1     Running   2 (40s ago)   58s
pod/reviewfilmes-5d7bc44b98-kzhpw   1/1     Running   2 (42s ago)   58s
pod/reviewfilmes-5d7bc44b98-l5zjw   1/1     Running   2 (41s ago)   58s
pod/reviewfilmes-5d7bc44b98-mcm7c   1/1     Running   3 (26s ago)   58s
pod/reviewfilmes-5d7bc44b98-phftj   1/1     Running   2 (40s ago)   58s
pod/reviewfilmes-5d7bc44b98-rqnkv   1/1     Running   2 (39s ago)   58s

NAME                   TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/kubernetes     ClusterIP   10.100.0.1       <none>        443/TCP        39m
service/postgre        ClusterIP   10.100.179.170   <none>        5432/TCP       60s
service/reviewfilmes   NodePort    10.100.167.112   <none>        80:30000/TCP   59s

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/postgre        1/1     1            1           60s
deployment.apps/reviewfilmes   10/10   10           10          59s

NAME                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/postgre-59b4fbfd54        1         1         1       60s
replicaset.apps/reviewfilmes-5d7bc44b98   10        10        10      59s
```

k8s/deploytment.yaml

```yaml
...
      #nodePort: 30000
  #type: NodePort
  type: LoadBalancer
```

```
> kubectl apply -f .\k8s\deployment.yaml
deployment.apps/postgre unchanged
service/postgre unchanged
deployment.apps/reviewfilmes unchanged
service/reviewfilmes configured
```

```
> kubectl get all
NAME                                READY   STATUS    RESTARTS        AGE
pod/postgre-59b4fbfd54-nrl56        1/1     Running   0               4m52s
pod/reviewfilmes-5d7bc44b98-65bls   1/1     Running   2 (4m33s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-9md7h   1/1     Running   2 (4m35s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-c9p76   1/1     Running   3 (4m18s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-hsch4   1/1     Running   2 (4m32s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-hsslr   1/1     Running   2 (4m33s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-kzhpw   1/1     Running   2 (4m35s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-l5zjw   1/1     Running   2 (4m34s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-mcm7c   1/1     Running   3 (4m19s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-phftj   1/1     Running   2 (4m33s ago)   4m51s
pod/reviewfilmes-5d7bc44b98-rqnkv   1/1     Running   2 (4m32s ago)   4m51s

NAME                   TYPE           CLUSTER-IP       EXTERNAL-IP                                                              PORT(S)        AGE
service/kubernetes     ClusterIP      10.100.0.1       <none>                                                                   443/TCP        42m
service/postgre        ClusterIP      10.100.179.170   <none>                                                                   5432/TCP       4m53s
service/reviewfilmes   LoadBalancer   10.100.167.112   a72d47d9c35454dd2bf641fce4c632fa-567411167.us-east-1.elb.amazonaws.com   80:30000/TCP   4m52s

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/postgre        1/1     1            1           4m53s
deployment.apps/reviewfilmes   10/10   10           10          4m52s

NAME                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/postgre-59b4fbfd54        1         1         1       4m53s
replicaset.apps/reviewfilmes-5d7bc44b98   10        10        10      4m52s
```

http://a72d47d9c35454dd2bf641fce4c632fa-567411167.us-east-1.elb.amazonaws.com/

--- 

```
> kubectl delete -f k8s/deployment.yaml
deployment.apps "postgre" deleted
service "postgre" deleted
deployment.apps "reviewfilmes" deleted
service "reviewfilmes" deleted
```

* Delete Node Group "default" from EKS
* Delete Cluster eksLab from EKS
* Delete Stack eksLab from Cloud Formation
