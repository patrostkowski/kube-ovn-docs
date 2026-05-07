# Kube-OVN + KubeVirt Practical Guide

This guide explains how to run KubeVirt virtual machines on Kube-OVN, with copy-paste examples for fixed IP, subnet selection, dual-stack DHCP/RA with managedTap, and secondary NIC hotplug.

## Quick Start: 2-node kind + Kube-OVN + KubeVirt

This is a full bootstrap path you can run end-to-end on a local machine.

### A) Create a 2-node kind cluster

```bash
kind create cluster --name kubeovn-kubevirt --config - <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
networking:
  disableDefaultCNI: true
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
EOF
kubectl cluster-info
kubectl get nodes -o wide
```

### B) Install Kube-OVN

If you already have a local `kube-ovn` repo next to this docs repo:

```bash
bash ../kube-ovn/dist/images/install.sh
```

Or clone and install:

```bash
git clone https://github.com/kubeovn/kube-ovn.git ../kube-ovn
bash ../kube-ovn/dist/images/install.sh
```

Wait for readiness:

```bash
kubectl -n kube-system get pods -w
```

Quick verify:

```bash
kubectl get crd | grep kubeovn.io
kubectl -n kube-system get pod -l app=ovn-central
kubectl -n kube-system get pod -l app=ovs
```

### C) Install KubeVirt (operator + CR)

```bash
export VERSION=$(curl -s https://storage.googleapis.com/kubevirt-prow/release/kubevirt/kubevirt/stable.txt)
echo "$VERSION"
kubectl create -f "https://github.com/kubevirt/kubevirt/releases/download/${VERSION}/kubevirt-operator.yaml"
kubectl create -f "https://github.com/kubevirt/kubevirt/releases/download/${VERSION}/kubevirt-cr.yaml"
```

If nested virtualization is not available, enable emulation (you said you have nested KVM, so you can skip this):

```bash
kubectl -n kubevirt patch kubevirt kubevirt --type=merge --patch '{"spec":{"configuration":{"developerConfiguration":{"useEmulation":true}}}}'
```

Wait for KubeVirt components:

```bash
kubectl -n kubevirt wait kv kubevirt --for=condition=Available --timeout=10m
kubectl get kubevirt.kubevirt.io/kubevirt -n kubevirt -o=jsonpath="{.status.phase}"; echo
kubectl get all -n kubevirt
```

### D) Smoke test VM on Kube-OVN

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-quickstart
  namespace: default
spec:
  runStrategy: Always
  template:
    metadata:
      labels:
        kubevirt.io/domain: vm-quickstart
      annotations:
        kubevirt.io/allow-pod-bridge-network-live-migration: "true"
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              bridge: {}
          disks:
            - name: containerdisk
              disk:
                bus: virtio
        resources:
          requests:
            memory: 256Mi
      networks:
        - name: default
          pod: {}
      volumes:
        - name: containerdisk
          containerDisk:
            image: quay.io/kubevirt/cirros-container-disk-demo
EOF
kubectl get vm,vmi -n default -o wide
kubectl get ip | grep vm-quickstart
```

### E) Optional cleanup

```bash
kubectl delete vm vm-quickstart -n default --ignore-not-found
kind delete cluster --name kubeovn-kubevirt
```

## 1) What Kube-OVN adds to KubeVirt

- Keeps VM addresses stable across VM restart and live migration in `bridge` and `managedTap` modes.
- Supports static VM IP/MAC assignment using annotations.
- Supports explicit subnet selection per VM.
- Enables advanced DHCP/DHCPv6/IPv6 RA behavior (mainly effective with `managedTap`, not classic `bridge`).
- Works with Multus for secondary interfaces and KubeVirt network hotplug.

## 2) Prerequisites

- Kubernetes cluster with Kube-OVN installed and healthy.
- KubeVirt installed.
- Optional for secondary NIC/hotplug: Multus Thick plugin + Multus Dynamic Networks Controller.

Quick checks:

```bash
kubectl get pods -n kube-system
kubectl get crd | grep -E 'subnets.kubeovn.io|ips.kubeovn.io'
kubectl get kubevirt -A
```

## 3) Baseline VM in `bridge` mode

Apply a simple VM first:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-bridge
  namespace: default
spec:
  runStrategy: Always
  template:
    metadata:
      labels:
        kubevirt.io/domain: vm-bridge
      annotations:
        kubevirt.io/allow-pod-bridge-network-live-migration: "true"
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              bridge: {}
          disks:
            - name: containerdisk
              disk:
                bus: virtio
        resources:
          requests:
            memory: 256Mi
      networks:
        - name: default
          pod: {}
      volumes:
        - name: containerdisk
          containerDisk:
            image: quay.io/kubevirt/cirros-container-disk-demo
EOF
kubectl get vm,vmi -n default
```

## 4) Fixed VM IP/MAC with Kube-OVN annotations

Use annotations on VM template metadata:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-static
  namespace: default
spec:
  runStrategy: Always
  template:
    metadata:
      labels:
        kubevirt.io/domain: vm-static
      annotations:
        ovn.kubernetes.io/ip_address: 10.16.0.115
        ovn.kubernetes.io/mac_address: 00:00:00:53:6B:B6
        kubevirt.io/allow-pod-bridge-network-live-migration: "true"
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              bridge: {}
          disks:
            - name: containerdisk
              disk:
                bus: virtio
        resources:
          requests:
            memory: 256Mi
      networks:
        - name: default
          pod: {}
      volumes:
        - name: containerdisk
          containerDisk:
            image: quay.io/kubevirt/cirros-container-disk-demo
EOF
```

Validate:

```bash
kubectl get vm,vmi vm-static -n default -o wide
kubectl get ip | grep vm-static
```

If VM launch fails with `no address allocated to pod`:

```bash
# Stop VM
kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Halted"}}'

# Remove static IP/MAC annotations to let IPAM allocate a free address
kubectl annotate vm vm-static -n default ovn.kubernetes.io/ip_address- ovn.kubernetes.io/mac_address- --overwrite

# Delete old launcher pods for this VM
kubectl -n default delete pod -l kubevirt.io/domain=vm-static --ignore-not-found

# Start VM
kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Always"}}'

# Verify
kubectl get vmi vm-static -n default -o wide
kubectl get ip | grep vm-static
```

Set a new static IP/MAC after successful dynamic allocation:

```bash
kubectl annotate vm vm-static -n default \
  ovn.kubernetes.io/ip_address=10.16.0.250 \
  ovn.kubernetes.io/mac_address=00:00:00:AA:BB:CC --overwrite

kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Halted"}}'
kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Always"}}'
```

Important:

- Do not set only `interfaces[].macAddress` in VM spec for Kube-OVN-managed addressing; use Kube-OVN annotations to avoid MAC mismatch and traffic drop.

## 5) Bind VM to a specific Kube-OVN Subnet

If you only need subnet selection:

```bash
kubectl annotate vm vm-static -n default \
  ovn.kubernetes.io/logical_switch=subnet1 --overwrite
kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Halted"}}'
kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Always"}}'
```

Validate:

```bash
kubectl get vm vm-static -n default -o yaml | grep logical_switch
kubectl get ip | grep vm-static
```

## 6) Restart and live migration behavior

Verify IP lifecycle binding:

```bash
kubectl get vmi vm-static -n default -o wide
kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Halted"}}'
kubectl patch vm vm-static -n default --type=merge -p '{"spec":{"runStrategy":"Always"}}'
kubectl get vmi vm-static -n default -o wide
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachineInstanceMigration
metadata:
  name: vm-static-mig
  namespace: default
spec:
  vmiName: vm-static
EOF
kubectl get vmi vm-static -n default -o wide
kubectl get ip | grep vm-static
```

Expected:

- VM Pod may change, but Kube-OVN IP allocation for VM lifecycle remains stable.

## 7) Dual-stack auto-addressing with `managedTap`

Why: In classic `bridge`, KubeVirt DHCP handling can prevent Kube-OVN DHCP/RA from taking effect. `managedTap` allows Kube-OVN DHCP/RA behavior.

### 7.1 Create dual-stack subnet with DHCP/RA

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: dual-stack-subnet
spec:
  cidrBlock: "10.244.0.0/16,fd00:10:244::/64"
  protocol: Dual
  enableDHCP: true
  enableIPv6RA: true
EOF
kubectl get subnet dual-stack-subnet -o yaml
```

### 7.2 Register managedTap binding in KubeVirt

```bash
kubectl patch kubevirts -n kubevirt kubevirt --type=json -p='[
  {"op":"add","path":"/spec/configuration/network","value":{
    "binding":{"managedtap":{"domainAttachmentType":"managedTap"}}
  }}
]'
```

### 7.3 Create VM using managedTap

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-dual
  namespace: default
spec:
  runStrategy: Always
  template:
    metadata:
      annotations:
        ovn.kubernetes.io/logical_switch: dual-stack-subnet
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              binding:
                name: managedtap
      networks:
        - name: default
          pod: {}
      volumes:
        - name: containerdisk
          containerDisk:
            image: quay.io/kubevirt/cirros-container-disk-demo
EOF
kubectl get vm,vmi vm-dual -n default -o wide
```

## 8) Advanced DHCP options

You can define DHCP options on Subnet:

```bash
kubectl patch subnet dual-stack-subnet --type=merge -p '{
  "spec": {
    "dhcpV4Options": "lease_time=3600,router=10.244.0.1,server_id=169.254.0.254",
    "dhcpV6Options": "server_id=00:00:00:00:00:01",
    "ipv6RAConfigs": "address_mode=dhcpv6_stateful,max_interval=30,min_interval=5,send_periodic=true"
  }
}'
kubectl get subnet dual-stack-subnet -o yaml
```

Priority rule:

- Pod-level DHCP annotations (provider-scoped) override subnet-level DHCP options.

## 9) Secondary NIC with Multus + Kube-OVN

Install Multus Thick plugin and dynamic networks controller:

```bash
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/refs/heads/master/deployments/multus-daemonset-thick.yml
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-dynamic-networks-controller/refs/heads/main/manifests/dynamic-networks-controller.yaml
```

Create NAD and matching Kube-OVN subnet (`provider` must end with `.ovn`):

```bash
kubectl apply -f - <<'EOF'
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: attachnet
  namespace: default
spec:
  config: '{"cniVersion":"0.3.0","type":"kube-ovn","server_socket":"/run/openvswitch/kube-ovn-daemon.sock","provider":"attachnet.default.ovn"}'
---
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: attachnet
spec:
  protocol: IPv4
  provider: attachnet.default.ovn
  cidrBlock: 172.17.0.0/16
  gateway: 172.17.0.1
  excludeIps:
    - 172.17.0.0..172.17.0.10
EOF
```

## 10) VM NIC hotplug workflow

Start a VM, then add/remove secondary NIC without full VM restart.

Patch to add NIC:

```bash
kubectl patch vm vm-bridge -n default --type=merge -p '{
  "spec":{
    "template":{
      "spec":{
        "domain":{
          "devices":{
            "interfaces":[
              {"name":"default","bridge":{}},
              {"name":"dyniface1","bridge":{}}
            ]
          }
        },
        "networks":[
          {"name":"default","pod":{}},
          {"name":"dyniface1","multus":{"networkName":"attachnet"}}
        ]
      }
    }
  }
}'
```

Patch to remove NIC (`state: absent`):

```bash
kubectl patch vm vm-bridge -n default --type=merge -p '{
  "spec":{
    "template":{
      "spec":{
        "domain":{
          "devices":{
            "interfaces":[
              {"name":"default","bridge":{}},
              {"name":"dyniface1","state":"absent","bridge":{}}
            ]
          }
        },
        "networks":[
          {"name":"default","pod":{}},
          {"name":"dyniface1","multus":{"networkName":"attachnet"}}
        ]
      }
    }
  }
}'
```

## 11) Useful validation commands

KubeVirt objects:

```bash
kubectl get vm,vmi -A -o wide
kubectl describe vmi vm-static -n default
```

Kube-OVN IP/Subnet state:

```bash
kubectl get subnet -A
kubectl get ip -A | grep -E 'vm-|virt-launcher'
```

OVN direct checks:

```bash
OVN_CENTRAL_POD=$(kubectl -n kube-system get pod -l app=ovn-central -o jsonpath='{.items[0].metadata.name}')
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl ls-list
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lsp-list <logical-switch-name>
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list port_binding | grep -E 'virt-launcher|vm-'
```

## 12) Common pitfalls

- `bridge` mode and advanced DHCP/RA: may not work as expected due to KubeVirt DHCP behavior; use `managedTap` for Kube-OVN DHCP/RA features.
- Static MAC mismatch: prefer `ovn.kubernetes.io/mac_address` annotation instead of only VM interface `macAddress` field.
- Subnet selection changes: restart VM after changing logical switch/IP annotations.
- Static IP/MAC conflicts can block virt-launcher sandbox creation (`no address allocated to pod`). Use the recovery block in section 4, then re-apply a known free IP/MAC.
- Optional CRDs/features may differ by installed Kube-OVN/KubeVirt versions; validate with `kubectl get crd` and `kubectl explain`.
