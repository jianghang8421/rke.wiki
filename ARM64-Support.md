# Use RKE to deploy ARM64 platform Kubernetes

When RKE is deploying Kubernetes, there are several images that are pulled.  
We need to replace these images with the ARM64 version to deploy an ARM64 platform Kubernetes.  
The following table lists the docker images used to deploy Kubernetes through RKE.

> Note：  
> The kubernetes version is **1.11.3**  
> CNI plugin using **flannel**

|Docker Image|Tag|Is ARM64 Image Provided|ARM64 Image|
|---|----|----|---|
|quay.io/coreos/etcd|v3.2.18|Yes|quay.io/coreos/etcd:v3.2.18-arm64|
|rancher/rke-tools|v0.1.16|No|None|
|rancher/hyperkube|v1.11.3-rancher1|No|None|
|gcr.io/google_containers/k8s-dns-kube-dns-amd64|1.14.10|Yes|gcr.io/google_containers/k8s-dns-kube-dns-arm64:1.14.10|
|gcr.io/google_containers/k8s-dns-dnsmasq-nanny-amd64|1.14.10|Yes|gcr.io/google_containers/k8s-dns-dnsmasq-nanny-arm64:1.14.10|
|gcr.io/google_containers/k8s-dns-sidecar-amd64|1.14.10|Yes|gcr.io/google_containers/k8s-dns-sidecar-arm64:1.14.10|
|gcr.io/google_containers/cluster-proportional-autoscaler-amd64|1.0.0|Yes|gcr.io/google_containers/cluster-proportional-autoscaler-arm64:1.0.0|
|gcr.io/google_containers/pause-amd64|3.1|Yes|gcr.io/google_containers/pause-arm64:3.1|
|rancher/nginx-ingress-controller|0.16.2-rancher1|No|None|
|k8s.gcr.io/defaultbackend|1.4|Yes|gcr.io/google_containers/defaultbackend-arm64:1.4|
|gcr.io/google_containers/metrics-server-amd64|v0.2.1|Yes|gcr.io/google_containers/metrics-server-arm64:v0.2.1|
|quay.io/coreos/flannel|v0.10.0|Yes|quay.io/coreos/flannel:v0.10.0-arm64|
|quay.io/coreos/flannel-cni|v0.3.0|No|None|

If the official already provided the ARM64 version images, we can use the ARM64 version image directly.  
However, if the official did not provide the ARM64 version image，we need to modify the build scripts and build the ARM64 version images.  
The following table lists all the modified repositories and related pull request.

Repository|Pull Request|
|---|----|
rancher/rke-tools|[PR]()|
rancher/hyperkube|[PR]()|
rancher/nginx-ingress-controller|[PR]()|
cores/flannel-cni|[Forked Repository]()|


## Known Issues:  
Because of the [Ingress-nginx bug #2802](https://github.com/kubernetes/ingress-nginx/issues/2802).Ingress-nginx version 0.16.2 cannot run on the ARM64 platform.  
You can use a lower version 0.10.2 instead until the bug is fixed.