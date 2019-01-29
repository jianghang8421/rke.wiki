# Creating an ARM64 k8s cluster using RKE

## Supported Version
- Kubernetes - 1.11.6 & 1.12.4 & 1.12.5
- CNI - Flannel

## ARM64 System Images
The default system images that arm64 used is in [rancher/types](https://github.com/jianghang8421/types/blob/rke-multiarch-support/apis/management.cattle.io/v3/k8s_arm64_defaults.go)
For example, the v1.11.6 version used following images.
```go
"v1.11.6-rancher1-1": {
			Etcd:                      m("jianghang8421/coreos-etcd-arm64:v3.2.18"),
			Kubernetes:                m("jianghang8421/hyperkube:v1.11.6-rancher1"),
			Alpine:                    m("jianghang8421/rke-tools:v0.1.18"),
			NginxProxy:                m("jianghang8421/rke-tools:v0.1.18"),
			CertDownloader:            m("jianghang8421/rke-tools:v0.1.18"),
			KubernetesServicesSidecar: m("jianghang8421/rke-tools:v0.1.18"),
			KubeDNS:                   m("jianghang8421/k8s-dns-kube-dns-arm64:1.14.10"),
			DNSmasq:                   m("jianghang8421/k8s-dns-dnsmasq-nanny-arm64:1.14.10"),
			KubeDNSSidecar:            m("jianghang8421/k8s-dns-sidecar-arm64:1.14.10"),
			KubeDNSAutoscaler:         m("jianghang8421/cluster-proportional-autoscaler-arm64:1.0.0"),
			Flannel:                   m("jianghang8421/coreos-flannel-arm64:v0.10.0"),
			FlannelCNI:                m("jianghang8421/coreos-flannel-cni-arm64:v0.3.0"),
			CalicoNode:                m("quay.io/calico/node:v3.1.3"),
			CalicoCNI:                 m("quay.io/calico/cni:v3.1.3"),
			CalicoCtl:                 m("quay.io/calico/ctl:v2.0.0"),
			CanalNode:                 m("quay.io/calico/node:v3.1.3"),
			CanalCNI:                  m("quay.io/calico/cni:v3.1.3"),
			CanalFlannel:              m("quay.io/coreos/flannel:v0.10.0"),
			WeaveNode:                 m("weaveworks/weave-kube:2.1.2"),
			WeaveCNI:                  m("weaveworks/weave-npc:2.1.2"),
			PodInfraContainer:         m("jianghang8421/pause-arm64:3.1"),
			Ingress:                   m("jianghang8421/nginx-ingress-controller:0.21.0-rancher1"),
			IngressBackend:            m("jianghang8421/nginx-ingress-controller-defaultbackend-arm64:1.4"),
			MetricsServer:             m("jianghang8421/metrics-server-arm64:v0.2.1"),
		}
```

**Now the images are still using my own test images. We need to merge all related repo's PR and publish the images to rancher official docker hub, then modify the system images tag to the official images.**

## Related PRs
- [rancher/rke-tools](https://github.com/rancher/rke-tools/pull/33)
- [rancher/hyperkube v1.11](https://github.com/rancher/hyperkube/pull/13)
- [rancher/hyperkube v1.12](https://github.com/rancher/hyperkube/pull/14)
- [rancher/hyperkube v1.13](https://github.com/rancher/hyperkube/pull/15)
- [rancher/ingress-nginx](https://github.com/rancher/ingress-nginx/pull/16)
- [rancher/types](https://github.com/rancher/types/pull/690)
- [rancher/rke](https://github.com/rancher/rke/pull/1107)


## Using RKE to create arm64 kubernetes
For example, the config should be like this
```yaml
nodes:
    - address: 1.2.3.4
      user: ubuntu
      role:
        - controlplane
        - etcd
        - worker
architecture: arm64
services:
    etcd:
        extra_env:
            - ETCD_UNSUPPORTED_ARCH=arm64
network:
    plugin: flannel
```
Now we only support flannel network plugin.
The enviroment variable `ETCD_UNSUPPORTED_ARCH` needs to be set to start the arm64 etcd.