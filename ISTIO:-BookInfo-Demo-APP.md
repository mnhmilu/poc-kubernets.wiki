
### To Start

`minikube start --memory 8192 --cpus 4 `

**If you are using minikube, you can easily start an external load balancer (recommended) by running the following command in a different terminal:**

`minikube tunnel`

`kubectl get svc istio-ingressgateway -n istio-system`

`http://10.98.6.188/productpage#`


### Troubleshoot

**for imagepullbackoff error**

`kubectl describe pod reviews-v1-56f6655686-j7lb6`

`kubectl get events`

`minikube ssh docker pull istio/examples-bookinfo-reviews-v1:1.17.0`


`minikube docker-env`

`  minikube config get cpus`

 ` minikube config get memory`

### Reference
[Run the Demo](https://istio.io/latest/docs/setup/getting-started/#download)

[Visualizing the Mesh](https://istio.io/latest/docs/tasks/observability/kiali/)

[bookinfo source code](https://github.com/istio/istio/tree/master/samples/bookinfo)

[bookinfo troubleshooot](https://stackoverflow.com/questions/74320650/istio-bookinfo-sample-application-deployment-failed-for-imagepullbackoff/74321902#74321902)


