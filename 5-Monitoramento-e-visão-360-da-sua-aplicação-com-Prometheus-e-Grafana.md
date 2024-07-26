# Projeto

> Fazer o deploy na AWS: [Deploy Rápido e Seguro na AWS](https://github.com/marcelobarbieri/devops-imersao-devops4devs/wiki/3-Deploy-%C3%A1gil-e-seguro-na-AWS)

```
> cd <projeto>
> code .
```

> k8s/prometheus.yaml

```
> kubectl apply -f k8s/prometheus.yaml
serviceaccount/prometheus-kube-state-metrics created
serviceaccount/prometheus-node-exporter created
serviceaccount/prometheus-server created
configmap/prometheus-server created
clusterrole.rbac.authorization.k8s.io/prometheus-kube-state-metrics created
clusterrole.rbac.authorization.k8s.io/prometheus-server created
clusterrolebinding.rbac.authorization.k8s.io/prometheus-kube-state-metrics created
clusterrolebinding.rbac.authorization.k8s.io/prometheus-server created
service/prometheus-kube-state-metrics created
service/prometheus-node-exporter created
service/prometheus-server created
daemonset.apps/prometheus-node-exporter created
deployment.apps/prometheus-kube-state-metrics created
deployment.apps/prometheus-server created
serviceaccount/grafana-test created
configmap/grafana-test created
role.rbac.authorization.k8s.io/grafana-test created
rolebinding.rbac.authorization.k8s.io/grafana-test created
pod/grafana-test created
serviceaccount/grafana created
secret/grafana created
configmap/grafana created
clusterrole.rbac.authorization.k8s.io/grafana-clusterrole created
clusterrolebinding.rbac.authorization.k8s.io/grafana-clusterrolebinding created
role.rbac.authorization.k8s.io/grafana created
rolebinding.rbac.authorization.k8s.io/grafana created
service/grafana created
deployment.apps/grafana created
```

```
> kubectl get all
NAME                                                READY   STATUS    RESTARTS   AGE
pod/grafana-cb6bbdf6d-tlnvg                         1/1     Running   0          31s
pod/grafana-test                                    0/1     Error     0          34s
pod/prometheus-kube-state-metrics-5548ffc6b-hmtpc   1/1     Running   0          36s
pod/prometheus-node-exporter-cgm8d                  1/1     Running   0          36s
pod/prometheus-node-exporter-kd7vj                  1/1     Running   0          36s
pod/prometheus-node-exporter-qdr2t                  1/1     Running   0          36s
pod/prometheus-server-7db4f496d5-2qt7d              1/2     Running   0          36s

NAME                                    TYPE           CLUSTER-IP       EXTERNAL-IP                                                               PORT(S)        AGE
service/grafana                         LoadBalancer   10.100.221.9     a858e8ba9573b489d964ca69f8533734-82856775.us-east-1.elb.amazonaws.com     80:32364/TCP   32s
service/kubernetes                      ClusterIP      10.100.0.1       <none>                                                                    443/TCP        25m
service/prometheus-kube-state-metrics   ClusterIP      10.100.140.241   <none>                                                                    8080/TCP       38s
service/prometheus-node-exporter        ClusterIP      10.100.39.122    <none>                                                                    9100/TCP       38s
service/prometheus-server               LoadBalancer   10.100.238.103   a79e61a43036040a78163b0beb308ce5-1151900304.us-east-1.elb.amazonaws.com   80:30599/TCP   38s

NAME                                      DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
daemonset.apps/prometheus-node-exporter   3         3         3       3            3           <none>          37s

NAME                                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/grafana                         1/1     1            1           32s
deployment.apps/prometheus-kube-state-metrics   1/1     1            1           37s
deployment.apps/prometheus-server               0/1     1            0           37s

NAME                                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/grafana-cb6bbdf6d                         1         1         1       32s
replicaset.apps/prometheus-kube-state-metrics-5548ffc6b   1         1         1       37s
replicaset.apps/prometheus-server-7db4f496d5              1         1         0       37s
```

# Prometheus

[Link](http://a79e61a43036040a78163b0beb308ce5-1151900304.us-east-1.elb.amazonaws.com/graph?g0.expr=&g0.tab=1&g0.stacked=0&g0.show_exemplars=0&g0.range_input=1h)

> Métricas: http://a79e61a43036040a78163b0beb308ce5-1151900304.us-east-1.elb.amazonaws.com/metrics

* prometheus_http_requests_total{handler="/metrics"}
* prometheus_http_requests_total{handler!="/metrics"}
* prometheus_http_requests_total{handler=~"/(metrics|api/v1/query)"}
* prometheus_http_requests_total{handler!~"/(metrics|api/v1/query)"}
* prometheus_http_requests_total[1m]
* rate(prometheus_http_requests_total[1m])
* rate(prometheus_http_requests_total{handler="/metrics"}[1m])
* sum(rate(prometheus_http_requests_total[1m]))
* sum(rate(prometheus_http_requests_total[1m])) by (handler)

deployment.yaml

```yaml
...
image: marcelodpbarbieri/review-filmes:latest
...
```

```
> kubectl apply -f k8s/deployment.yaml
deployment.apps/postgre created
service/postgre created
deployment.apps/reviewfilmes created
service/reviewfilmes created
```

```
> kubectl get all
NAME                                                READY   STATUS    RESTARTS      AGE
pod/grafana-cb6bbdf6d-tlnvg                         1/1     Running   0             30m
pod/grafana-test                                    0/1     Error     0             30m
pod/postgre-59b4fbfd54-765d9                        1/1     Running   0             23s
pod/prometheus-kube-state-metrics-5548ffc6b-hmtpc   1/1     Running   0             30m
pod/prometheus-node-exporter-cgm8d                  1/1     Running   0             30m
pod/prometheus-node-exporter-kd7vj                  1/1     Running   0             30m
pod/prometheus-node-exporter-qdr2t                  1/1     Running   0             30m
pod/prometheus-server-7db4f496d5-2qt7d              2/2     Running   0             30m
pod/reviewfilmes-58f4f7cd86-26bx5                   0/1     Error     1 (13s ago)   23s
pod/reviewfilmes-58f4f7cd86-42txb                   0/1     Error     1 (13s ago)   23s
pod/reviewfilmes-58f4f7cd86-5rh59                   0/1     Error     1 (13s ago)   23s
pod/reviewfilmes-58f4f7cd86-64dwn                   1/1     Running   1 (9s ago)    23s
pod/reviewfilmes-58f4f7cd86-crgbt                   1/1     Running   1 (9s ago)    23s
pod/reviewfilmes-58f4f7cd86-mpbrk                   1/1     Running   1 (9s ago)    23s
pod/reviewfilmes-58f4f7cd86-n2z4g                   1/1     Running   1 (9s ago)    23s
pod/reviewfilmes-58f4f7cd86-slc8t                   0/1     Error     1 (13s ago)   23s
pod/reviewfilmes-58f4f7cd86-t6zsv                   0/1     Error     1 (14s ago)   23s
pod/reviewfilmes-58f4f7cd86-zfpxp                   0/1     Error     1 (14s ago)   23s

NAME                                    TYPE           CLUSTER-IP       EXTERNAL-IP                                                               PORT(S)        AGE
service/grafana                         LoadBalancer   10.100.221.9     a858e8ba9573b489d964ca69f8533734-82856775.us-east-1.elb.amazonaws.com     80:32364/TCP   30m
service/kubernetes                      ClusterIP      10.100.0.1       <none>                                                                    443/TCP        55m
service/postgre                         ClusterIP      10.100.239.233   <none>                                                                    5432/TCP       24s
service/prometheus-kube-state-metrics   ClusterIP      10.100.140.241   <none>                                                                    8080/TCP       30m
service/prometheus-node-exporter        ClusterIP      10.100.39.122    <none>                                                                    9100/TCP       30m
service/prometheus-server               LoadBalancer   10.100.238.103   a79e61a43036040a78163b0beb308ce5-1151900304.us-east-1.elb.amazonaws.com   80:30599/TCP   30m
service/reviewfilmes                    LoadBalancer   10.100.196.241   a48fde457910840cab224452f2955a01-1462639237.us-east-1.elb.amazonaws.com   80:32667/TCP   24s

NAME                                      DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
daemonset.apps/prometheus-node-exporter   3         3         3       3            3           <none>          30m

NAME                                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/grafana                         1/1     1            1           30m
deployment.apps/postgre                         1/1     1            1           24s
deployment.apps/prometheus-kube-state-metrics   1/1     1            1           30m
deployment.apps/prometheus-server               1/1     1            1           30m
deployment.apps/reviewfilmes                    4/10    10           4           24s

NAME                                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/grafana-cb6bbdf6d                         1         1         1       30m
replicaset.apps/postgre-59b4fbfd54                        1         1         1       24s
replicaset.apps/prometheus-kube-state-metrics-5548ffc6b   1         1         1       30m
replicaset.apps/prometheus-server-7db4f496d5              1         1         1       30m
replicaset.apps/reviewfilmes-58f4f7cd86                   10        10        4       24s
```

[Aplicação](a48fde457910840cab224452f2955a01-1462639237.us-east-1.elb.amazonaws.com)

* Aplicação: http://a48fde457910840cab224452f2955a01-1462639237.us-east-1.elb.amazonaws.com
* Métricas: http://a48fde457910840cab224452f2955a01-1462639237.us-east-1.elb.amazonaws.com/metrics

Program.cs:

```cs
using Prometheus;

app.UseHttpMetrics();

app.UseEndpoints(endpoints =>
{
	endpoints.MapMetrics();
});
```

## Coleta de Métricas

Ajustar o **deployment.yaml**:

```yaml
... 
# Deploy da Aplicação Web
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reviewfilmes
spec:
  replicas: 1
...
  template:
    metadata:
...
      annotations:
        prometheus.io/scrape: 'true'
        prometheus.io/port: '8080'
        prometheus.io/path: '/metrics'
...
```

```
> kubectl apply -f k8s/deployment.yaml
deployment.apps/postgre unchanged
service/postgre unchanged
deployment.apps/reviewfilmes configured
service/reviewfilmes unchanged
```

```
> kubectl get all
NAME                                                READY   STATUS    RESTARTS   AGE
pod/grafana-cb6bbdf6d-tlnvg                         1/1     Running   0          40m
pod/grafana-test                                    0/1     Error     0          40m
pod/postgre-59b4fbfd54-765d9                        1/1     Running   0          10m
pod/prometheus-kube-state-metrics-5548ffc6b-hmtpc   1/1     Running   0          40m
pod/prometheus-node-exporter-cgm8d                  1/1     Running   0          40m
pod/prometheus-node-exporter-kd7vj                  1/1     Running   0          40m
pod/prometheus-node-exporter-qdr2t                  1/1     Running   0          40m
pod/prometheus-server-7db4f496d5-2qt7d              2/2     Running   0          40m
pod/reviewfilmes-8465c6b78-mkq47                    1/1     Running   0          4s

NAME                                    TYPE           CLUSTER-IP       EXTERNAL-IP                                                               PORT(S)        AGE
service/grafana                         LoadBalancer   10.100.221.9     a858e8ba9573b489d964ca69f8533734-82856775.us-east-1.elb.amazonaws.com     80:32364/TCP   40m
service/kubernetes                      ClusterIP      10.100.0.1       <none>                                                                    443/TCP        65m
service/postgre                         ClusterIP      10.100.239.233   <none>                                                                    5432/TCP       10m
service/prometheus-kube-state-metrics   ClusterIP      10.100.140.241   <none>                                                                    8080/TCP       40m
service/prometheus-node-exporter        ClusterIP      10.100.39.122    <none>                                                                    9100/TCP       40m
service/prometheus-server               LoadBalancer   10.100.238.103   a79e61a43036040a78163b0beb308ce5-1151900304.us-east-1.elb.amazonaws.com   80:30599/TCP   40m
service/reviewfilmes                    LoadBalancer   10.100.196.241   a48fde457910840cab224452f2955a01-1462639237.us-east-1.elb.amazonaws.com   80:32667/TCP   10m

NAME                                      DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
daemonset.apps/prometheus-node-exporter   3         3         3       3            3           <none>          40m

NAME                                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/grafana                         1/1     1            1           40m
deployment.apps/postgre                         1/1     1            1           10m
deployment.apps/prometheus-kube-state-metrics   1/1     1            1           40m
deployment.apps/prometheus-server               1/1     1            1           40m
deployment.apps/reviewfilmes                    1/1     1            1           10m

NAME                                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/grafana-cb6bbdf6d                         1         1         1       40m
replicaset.apps/postgre-59b4fbfd54                        1         1         1       10m
replicaset.apps/prometheus-kube-state-metrics-5548ffc6b   1         1         1       40m
replicaset.apps/prometheus-server-7db4f496d5              1         1         1       40m
replicaset.apps/reviewfilmes-58f4f7cd86                   0         0         0       10m
replicaset.apps/reviewfilmes-8465c6b78                    1         1         1       5s
```

[kubernetes-pods (1/1 up)](http://a79e61a43036040a78163b0beb308ce5-1151900304.us-east-1.elb.amazonaws.com/targets?search=#pool-kubernetes-pods) app="reviewfilmes"

![](https://github.com/marcelobarbieri/devops-imersao-devops4devs/blob/main/Assets/Screen%20Shots/SS027.png)

* http_requests_received_total{app="reviewfilmes"}
* http_requests_received_total{controller!=""}

# Grafana

[Grafana](http://a858e8ba9573b489d964ca69f8533734-82856775.us-east-1.elb.amazonaws.com/login)

Email or username: admin
Password: 

Não funcionou:

```
> kubectl get secret --namespace default grafana -o jsonpath="{.data.admin-password}" | base64 --decode
```

Funcionou:

```
> kubectl get secret --namespace default grafana -o jsonpath="{.data.admin-password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```

Adicionar uma nova conexão para o Prometheus:
* Server HTTP: http://prometheus-server  (nome do serviço)
* Salvar e Testar

Menu
* Explore
* Dashboard
* Legenda: {{controller}} - {{action}}

https://grafana.com/

https://grafana.com/grafana/dashboards/

