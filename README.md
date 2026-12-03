Create a YAML file at /root/web-pod.yaml with the following specifications:

Pod Name: web-pod
Container Name: nginx-container
Image: nginx
Labels:
    app: web
    env: prod

Apply the YAML file to create the Pod.

```bash
controlplane ~ ➜  vim web-pod.yaml
```
```bash
controlplane ~ ➜  cat web-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
      app: web
      env: prod
spec:
  containers:
    - name: nginx-container
      image: nginx
```
```bash
controlplane ~ ➜  kubectl create -f web-pod.yaml
pod/web-pod created
```
```bash
controlplane ~ ➜  kubectl get pods
NAME      READY   STATUS    RESTARTS   AGE
web-pod   1/1     Running   0          6s
```
```bash
controlplane ~ ✖ kubectl describe pod web-pod
Name:             web-pod
Namespace:        default
Priority:         0
Service Account:  default
Node:             controlplane/192.168.99.189
Start Time:       Thu, 03 Dec 2026 13:08:57 +0000
Labels:           app=web
                  env=prod
Annotations:      <none>
Status:           Running
IP:               10.22.0.10
IPs:
  IP:  10.22.0.10
Containers:
  nginx-container:
    Container ID:   containerd://eb682c25f5f6b16c33e5c17c830cef64904b1574d38e140289db583d58cf0015
    Image:          nginx
    Image ID:       docker.io/library/nginx@sha256:6a3df739b6312289e87d70947d900669c1b3087474ece5814b9c01bbf2e6dde3
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Thu, 03 Dec 2026 13:09:02 +0000
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-hpjbh (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-hpjbh:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  29s   default-scheduler  Successfully assigned default/web-pod to controlplane
  Normal  Pulling    30s   kubelet            spec.containers{nginx-container}: Pulling image "nginx"
  Normal  Pulled     26s   kubelet            spec.containers{nginx-container}: Successfully pulled image "nginx" in 3.876s (3.877s including waiting). Image size: 63922276 bytes.
  Normal  Created    26s   kubelet            spec.containers{nginx-container}: Container created
  Normal  Started    25s   kubelet            spec.containers{nginx-container}: Container started
```
Create a YAML file at /root/redis-pod.yaml with the following specifications:

Pod Name: redis-pod
Container Name: redis-container
Image: redis
Labels:
    app: cache
    env: dev

Once the YAML file is created, proceed to apply it in order to create the Pod.
```bash
controlplane ~ ➜  vim redis-pod.yaml
```
```bash
controlplane ~ ➜  cat redis-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis-pod
  labels:
      app: cache
      env: dev
spec:
  containers:
    - name: redis-container
      image: redis
```
```bash
controlplane ~ ➜  kubectl create -f redis-pod.yaml
pod/redis-pod created
```
```bash
controlplane ~ ➜  kubectl get pods
NAME        READY   STATUS    RESTARTS   AGE
redis-pod   1/1     Running   0          6s
web-pod     1/1     Running   0          5m49s
```
```bash
controlplane ~ ➜  kubectl describe pod redis-pod
Name:             redis-pod
Namespace:        default
Priority:         0
Service Account:  default
Node:             controlplane/192.168.99.189
Start Time:       Thu, 03 Dec 2026 13:14:40 +0000
Labels:           app=cache
                  env=dev
Annotations:      <none>
Status:           Running
IP:               10.22.0.11
IPs:
  IP:  10.22.0.11
Containers:
  redis-container:
    Container ID:   containerd://bbeff7ff812c48ce4cfad376686796c775b6a38c4c7b7ec3060a5a3ed5534532
    Image:          redis
    Image ID:       docker.io/library/redis@sha256:56a1737794e36c3ebe8a4544a8ab421af3ab1a6488fb2238aec228c404933fed
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Thu, 03 Dec 2026 13:14:43 +0000
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-p2cxx (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-p2cxx:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  19s   default-scheduler  Successfully assigned default/redis-pod to controlplane
  Normal  Pulling    19s   kubelet            spec.containers{redis-container}: Pulling image "redis"
  Normal  Pulled     18s   kubelet            spec.containers{redis-container}: Successfully pulled image "redis" in 1.711s (1.711s including waiting). Image size: 58894953 bytes.
  Normal  Created    17s   kubelet            spec.containers{redis-container}: Container created
  Normal  Started    17s   kubelet            spec.containers{redis-container}: Container started
```
How many pods exist in the default namespace?

Count every pod in the default namespace, including the ones you created in the previous tasks.

5 pods
```bash
controlplane ~ ➜  kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
newpods-59wx4   1/1     Running   0          14s
newpods-6kcxx   1/1     Running   0          14s
newpods-hx6qg   1/1     Running   0          14s
redis-pod       1/1     Running   0          84s
web-pod         1/1     Running   0          7m7s
```
You have been provided with the following YAML file located at /root/broken-pod.yaml. This file is intended to create a Pod named static-web using the httpd image. However, the file contains multiple issues. Fix the issues and deploy the pod.

The file contains multiple issues, so your task is to identify and resolve these issues and then deploy the Pod successfully. Keep the Pod name and the labels the file intends (app: static, env: prod); the Pod must reach the Running state.
```bash
controlplane ~ ➜  ls
broken-pod.yaml  redis-pod.yaml   web-pod.yaml
```
```bash
controlplane ~ ➜  cat broken-pod.yaml
apiVersion: apps/v1
kind: pod
metadata:
  name: static-web
  labels:
    app static
    env: prod
spec:
  container:
    - name: httpd-container
      image httpd
```
```bash
controlplane ~ ➜  vim broken-pod.yaml
```
```bash
controlplane ~ ➜  cat broken-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-web
  labels:
      app: static
      env: prod
spec:
  containers:
    - name: httpd-container
      image: httpd
```
```bash
controlplane ~ ➜  kubectl create -f broken-pod.yaml
pod/static-web created
```
```bash
controlplane ~ ➜  kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
newpods-59wx4   1/1     Running   0          4m56s
newpods-6kcxx   1/1     Running   0          4m56s
newpods-hx6qg   1/1     Running   0          4m56s
redis-pod       1/1     Running   0          6m6s
static-web      1/1     Running   0          70s
web-pod         1/1     Running   0          11m
```
```bash
controlplane ~ ➜  kubectl describe pod static-web
Name:             static-web
Namespace:        default
Priority:         0
Service Account:  default
Node:             controlplane/192.168.99.189
Start Time:       Thu, 03 Dec 2026 13:19:36 +0000
Labels:           app=static
                  env=prod
Annotations:      <none>
Status:           Running
IP:               10.22.0.15
IPs:
  IP:  10.22.0.15
Containers:
  httpd-container:
    Container ID:   containerd://7ff1627a68744362e81ee40047a0eb41537ef53683693908205209f62d21a00c
    Image:          httpd
    Image ID:       docker.io/library/httpd@sha256:eef26a140e2817b6d9fa9b9eba883eb79b5a40032ca988503c8f7e40f90d0959
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Thu, 03 Dec 2026 13:19:38 +0000
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-f75xl (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-f75xl:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  109s  default-scheduler  Successfully assigned default/static-web to controlplane
  Normal  Pulling    109s  kubelet            spec.containers{httpd-container}: Pulling image "httpd"
  Normal  Pulled     107s  kubelet            spec.containers{httpd-container}: Successfully pulled image "httpd" in 1.199s (1.199s including waiting). Image size: 45328379 bytes.
  Normal  Created    107s  kubelet            spec.containers{httpd-container}: Container created
  Normal  Started    107s  kubelet            spec.containers{httpd-container}: Container started
```
A Pod named node-api has been deployed. The container within this Pod contains an environment variable named APP_COLOR.

Identify the value of the APP_COLOR environment variable configured inside the container.

APP_COLOR: green
```bash
controlplane ~ ➜  kubectl describe pod node-api
Name:             node-api
Namespace:        default
Priority:         0
Service Account:  default
Node:             controlplane/192.168.99.189
Start Time:       Thu, 03 Dec 2026 13:21:50 +0000
Labels:           <none>
Annotations:      <none>
Status:           Running
IP:               10.22.0.16
IPs:
  IP:  10.22.0.16
Containers:
  webapp-color:
    Container ID:   containerd://e99e57a4c709037abfa790c76e2a4cf212508f63493c9953a6da813bddaa0a64
    Image:          kodekloud/webapp-color:v1
    Image ID:       docker.io/kodekloud/webapp-color@sha256:27b1e0cbd55a646824c231c896bf77f8278f2d335c4f2b47cbb258edf8281ceb
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Thu, 03 Dec 2026 13:21:54 +0000
    Ready:          True
    Restart Count:  0
    Environment:
      APP_COLOR:  green
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-8c747 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-8c747:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  45s   default-scheduler  Successfully assigned default/node-api to controlplane
  Normal  Pulling    45s   kubelet            spec.containers{webapp-color}: Pulling image "kodekloud/webapp-color:v1"
  Normal  Pulled     42s   kubelet            spec.containers{webapp-color}: Successfully pulled image "kodekloud/webapp-color:v1" in 2.776s (2.776s including waiting). Image size: 31741738 bytes.
  Normal  Created    42s   kubelet            spec.containers{webapp-color}: Container created
  Normal  Started    42s   kubelet            spec.containers{webapp-color}: Container started
```
