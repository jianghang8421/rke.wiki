# Creating an ARM64 k8s cluster using RKE

## Supported Version
- Kubernetes - 1.11.3 & 1.12.0 & 1.12.1
- CNI - Flannel

## What to prepare for ARM64 K8S
When RKE is deploying Kubernetes, there are several images that are pulled.  
We need to replace these images with ARM64 version to deploy ARM64 platform Kubernetes.  
The following table lists the docker images used to deploy Kubernetes through RKE.

> Note：  
> Kubernetes version is **1.11.3**  
> CNI plugin using **Flannel**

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

If the official did not provide the ARM64 version image, we need to modify the build scripts and build the ARM64 version images.  

The following repositories need to be modified and build the ARM64 images.

- rancher/rke-tools
- rancher/hyperkube
- rancher/nginx-ingress-controller
- cores/flannel-cni


When all ARM64 version images are prepared. Replace all *system_images* settings to ARM64 version in the **cluster.yml** which RKE used.

Here is an example
```
nodes:
    - address: 127.0.0.1
      user: root
      role:
        - controlplane
        - etcd
        - worker
      ssh_key_path: ~/key
ignore_docker_version: true
kubernetes_version: "v1.11.3-rancher1-1"
system_images:
    kubernetes: jianghang8421/hyperkube-arm64:v1.11.3-rancher1
    etcd: jianghang8421/coreos-etcd-arm64:v3.2.18
    alpine: jianghang8421/rke-tools-arm64:v0.1.16
    nginx_proxy: jianghang8421/rke-tools-arm64:v0.1.16
    cert_downloader: jianghang8421/rke-tools-arm64:v0.1.16
    kubernetes_services_sidecar: jianghang8421/rke-tools-arm64:v0.1.16
    kubedns: jianghang8421/k8s-dns-kube-dns-arm64:1.14.10
    dnsmasq: jianghang8421/k8s-dns-dnsmasq-nanny-arm64:1.14.10
    kubedns_sidecar: jianghang8421/k8s-dns-sidecar-arm64:1.14.10
    kubedns_autoscaler: jianghang8421/cluster-proportional-autoscaler-arm64:1.0.0
    pod_infra_container: jianghang8421/pause-arm64:3.1
    metrics_server: jianghang8421/metrics-server-arm64:v0.2.1

    flannel: jianghang8421/coreos-flannel-arm64:v0.10.0
    flannel_cni: jianghang8421/coreos-flannel-cni-arm64:v0.3.0

    ingress: jianghang8421/nginx-ingress-controller-arm64:0.10.2
    ingress_backend: jianghang8421/nginx-ingress-controller-defaultbackend-arm64:1.4
services:
    etcd:
        extra_env: 
            - ETCD_UNSUPPORTED_ARCH=arm64
network:
    plugin: flannel

```
> - ETCD ARM64 version need *ETCD_UNSUPPORTED_ARCH=arm64* to start up.
> - Now only support Flannel CNI

## Pull requests & Preparing Images

Following pull requests are created to build ARM64 images.
- rancher/rke-tools - [Add arm64 image build support](https://github.com/rancher/rke-tools/pull/29)
- rancher/hyperkube - [Add v1.11 ARM64 image build support](https://github.com/rancher/hyperkube/pull/9)  [Add v1.12 ARM64 image build support](https://github.com/rancher/hyperkube/pull/10)
- rancher/nginx-ingress-controller - [Add v0.10.2 ARM64 image build support](https://github.com/rancher/ingress-nginx/pull/13)

Because cores/flannel-cni is not rancher‘s repository, I need to transfer this repository to rancher.
- cores/flannel-cni - [jianghang8421/flannel-cni](https://github.com/jianghang8421/flannel-cni)

After all PRs are merged and the flannel-cni repository transferred. I will build all docker images and push them to rancher's DockerHub. So I need the push permissions to the following DockerHub repositories.
- rancher/rke-tools
- rancher/hyperkube
- rancher/nginx-ingress-controller
- rancher/coreos-etcd
- rancher/coreos-flannel
- rancher/nginx-ingress-controller-defaultbackend
- rancher/coreos-flannel-cni

Following DockerHub repos need to be created and authorize me to push image.
- rancher/k8s-dns-dnsmasq-nanny-arm64
- rancher/k8s-dns-kube-dns-arm64
- rancher/k8s-dns-sidecar-arm64
- rancher/metrics-server-arm64
- rancher/cluster-proportional-autoscaler-arm64
- rancher/pause-arm64
- rancher/metrics-server-arm64

My DokcerHub ID is **jianghang8421** and my Email is **hang.jiang@rancher.com**.

## Deploy Kubernetes 1.12.0 & 1.12.1
According to [Kubernetes image/version used](https://github.com/rancher/types/blob/master/apis/management.cattle.io/v3/k8s_defaults.go), please upgrade following images version for Kubernetes 1.12:  

|Image|For Kubernetes 1.12.0 |For Kubernetes 1.12.1|
|----|----|----|
|coreos-etcd-arm64 |v3.2.24|v3.2.24|
|hyperkube-arm64 |1.12.0-rancher1|1.12.1-rancher1|
|k8s-dns-kube-dns-arm64 |1.14.13|1.14.13|
|k8s-dns-dnsmasq-nanny-arm64 |1.14.13|1.14.13|
|k8s-dns-sidecar-arm64 |1.14.13|1.14.13|
|metrics-server-arm64|v0.3.1|v0.3.1|

## Known Issues: 
#### Ingress-nginx 0.16.2 can not run on arm64
According to [issue#2802](https://github.com/kubernetes/ingress-nginx/issues/2802).Ingress-nginx version 0.16.2 cannot run on ARM64 platform now.  
I used version 0.10.2 instead until the bug is fixed.

#### k8s 1.12 doesn't work with flannel

k8s 1.12 doesn't work with flannel now ([issue#15955](https://github.com/rancher/rancher/issues/15955)).