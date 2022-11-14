
### To Start

`minikube start --memory 8192 --cpus 4 `

**If you are using minikube, you can easily start an external load balancer (recommended) by running the following command in a different terminal:**

`minikube tunnel`

`export INGRESS_HOST=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}')`

`export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].port}')`

`export SECURE_INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="https")].port}')`

`export TCP_INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="tcp")].port}')`

`kubectl exec "$(kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}')" -c ratings -- curl -sS productpage:9080/productpage | grep -o "<title>.*</title>"`



**cd to istio directory**

`export PATH=$PWD/bin:$PATH`

`istioctl dashboard kiali` 

`kubectl get svc istio-ingressgateway -n istio-system`

`http://10.98.6.188/productpage#`

**Generate Graph Metrics**

`while true; do curl -s -o /dev/null "http://$GATEWAY_URL/productpage"; done`

`for i in $(seq 1 1000); do curl -s -o /dev/null "http://$GATEWAY_URL/productpage"; done`


`samples/bookinfo/platform/kube/cleanup.sh`


### Troubleshoot

**for imagepullbackoff error**

`kubectl describe pod reviews-v1-56f6655686-j7lb6`

`kubectl get events`

`minikube ssh docker pull istio/examples-bookinfo-reviews-v1:1.17.0`


`minikube docker-env`

`  minikube config get cpus`

 ` minikube config get memory`

### Reference
[ISTIO Workshop](https://www.istioworkshop.io/09-traffic-management/05-fault-injection/#:~:text=Istio%20enables%20fault%20injection%20to,packets%20at%20the%20TCP%20layer.)

[Run the Demo](https://istio.io/latest/docs/setup/getting-started/#download)

[Generating Graph](https://istio.io/latest/docs/tasks/observability/kiali/)

[Visualizing the Mesh](https://istio.io/latest/docs/tasks/observability/kiali/)

[bookinfo source code](https://github.com/istio/istio/tree/master/samples/bookinfo)

[bookinfo troubleshooot](https://stackoverflow.com/questions/74320650/istio-bookinfo-sample-application-deployment-failed-for-imagepullbackoff/74321902#74321902)


