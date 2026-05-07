# Kube-OVN End-to-End Guide on a 2-Node kind Cluster

This guide gives you a copy-paste workflow to create a local kind cluster (`master` + `worker`), install Kube-OVN, and exercise the main Kube-OVN custom resources (CRs).

It is written for learning and validation, not production hardening.

## 1) Prerequisites

Install the following tools on your host:

- Docker
- kubectl
- kind
- helm

Quick check:

```bash
docker version
kubectl version --client
kind version
helm version
```

## 2) Create a 2-node kind cluster

Create the cluster:

```bash
kind create cluster --config - <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: kube-ovn-e2e
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
  - role: worker
networking:
  disableDefaultCNI: true
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
EOF
kubectl cluster-info
kubectl get nodes -o wide
```

## 3) Install Kube-OVN (v1.17.0)

Use a local `kube-ovn` clone script (most reliable):

```bash
bash ../kube-ovn/dist/images/install.sh
```

If you do not have a local clone yet:

```bash
git clone https://github.com/kubeovn/kube-ovn.git
cd kube-ovn
git checkout v1.17.0
bash dist/images/install.sh
cd -
```

Optional remote download (only if that tag/path exists in upstream at execution time):

```bash
wget -O install.sh https://raw.githubusercontent.com/kubeovn/kube-ovn/master/dist/images/install.sh
chmod +x install.sh
sudo bash install.sh
```

Wait until Kube-OVN pods are ready:

```bash
kubectl -n kube-system get pods -w
```

Check CRDs are installed:

```bash
kubectl get crd | grep kubeovn.io
```

Set a helper variable for OVN DB commands:

```bash
OVN_CENTRAL_POD=$(kubectl -n kube-system get pod -l app=ovn-central -o jsonpath='{.items[0].metadata.name}')
echo "$OVN_CENTRAL_POD"
```

Set helper variables for OVS checks on each node:

```bash
OVS_MASTER_POD=$(kubectl -n kube-system get pod -l app=ovs -o wide | awk '/control-plane/ {print $1; exit}')
OVS_WORKER_POD=$(kubectl -n kube-system get pod -l app=ovs -o wide | awk '/worker/ {print $1; exit}')
echo "$OVS_MASTER_POD"
echo "$OVS_WORKER_POD"
```

Baseline OVS dataplane checks (run after install, then after each CR apply if needed):

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -c openvswitch -- ovs-vsctl show
kubectl -n kube-system exec "$OVS_WORKER_POD" -c openvswitch -- ovs-vsctl show
kubectl -n kube-system exec "$OVS_MASTER_POD" -c openvswitch -- ovs-vsctl list-br
kubectl -n kube-system exec "$OVS_WORKER_POD" -c openvswitch -- ovs-vsctl list-br
kubectl -n kube-system exec "$OVS_MASTER_POD" -c openvswitch -- ovs-ofctl show br-int
kubectl -n kube-system exec "$OVS_WORKER_POD" -c openvswitch -- ovs-ofctl show br-int
kubectl -n kube-system exec "$OVS_MASTER_POD" -c openvswitch -- ovs-ofctl dump-flows br-int | head -n 30
kubectl -n kube-system exec "$OVS_WORKER_POD" -c openvswitch -- ovs-ofctl dump-flows br-int | head -n 30
```

Useful OVS checks by feature:

```bash
# Ports and interfaces created by OVN
kubectl -n kube-system exec "$OVS_MASTER_POD" -c openvswitch -- ovs-vsctl list interface
kubectl -n kube-system exec "$OVS_WORKER_POD" -c openvswitch -- ovs-vsctl list interface

# Tunnel state (geneve/vxlan depending on install settings)
kubectl -n kube-system exec "$OVS_MASTER_POD" -c openvswitch -- ovs-vsctl find interface type=geneve
kubectl -n kube-system exec "$OVS_WORKER_POD" -c openvswitch -- ovs-vsctl find interface type=geneve

# OVSDB view of bridges, ports, and interfaces
kubectl -n kube-system exec "$OVS_MASTER_POD" -c openvswitch -- ovsdb-client dump Open_vSwitch Bridge Port Interface
kubectl -n kube-system exec "$OVS_WORKER_POD" -c openvswitch -- ovsdb-client dump Open_vSwitch Bridge Port Interface
```

## 4) Base test namespace and workloads

```bash
kubectl create ns e2e
kubectl -n e2e create deployment web --image=nginx --replicas=2
kubectl -n e2e expose deployment web --port=80 --target-port=80 --type=ClusterIP
kubectl -n e2e get pods -o wide
kubectl -n e2e get svc
```

What happens:

- Pods get addresses from Kube-OVN default subnet.
- Kube-OVN creates `IP` CRs for allocated addresses.

---

## 5) CR-by-CR examples

Each section has:

1. A manifest you can copy and apply.
2. Verification commands.
3. Expected behavior.

Note: Some CRs depend on physical/external networking and may be partial/no-op in pure local kind.

### 5.1 `Subnet`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: e2e-subnet
spec:
  cidrBlock: 10.66.0.0/24
  gateway: 10.66.0.1
  protocol: IPv4
  namespaces:
    - e2e
  natOutgoing: true
EOF
kubectl get subnet e2e-subnet -o yaml
kubectl -n e2e get pods -o wide
```

What happens:

- Namespace `e2e` is bound to this subnet.
- New Pods in `e2e` allocate from `10.66.0.0/24`.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl ls-list | grep e2e-subnet
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_switch | grep -E 'name|subnet|exclude_ips'
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl lflow-list | grep e2e-subnet
```

### 5.2 `IP`

Verify IP records:

```bash
kubectl get ip
kubectl get ip -o wide
```

What happens:

- `IP` CRs are controller-managed records of Pod/VM IP/MAC assignment.
- You typically observe them, not manually create them.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lsp-list e2e-subnet
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_switch_port | grep -E 'name|addresses|external_ids'
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list port_binding | grep -E 'logical_port|mac|tunnel_key'
```

### 5.3 `Vpc`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: Vpc
metadata:
  name: e2e-vpc
spec:
  namespaces:
    - e2e
EOF
kubectl get vpc e2e-vpc -o yaml
kubectl get subnet e2e-subnet -o yaml
```

What happens:

- `e2e` namespace can be isolated into this VPC routing domain.
- Subnets can reference this VPC via `spec.vpc`.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-list | grep e2e-vpc
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_router | grep -E 'name|policies|static_routes'
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list datapath_binding | grep -E 'external_ids|tunnel_key'
```

### 5.4 `Vlan` + `ProviderNetwork` (Underlay path)

These are mainly for underlay integration with host NICs. In kind they are mostly structural unless you wire real NICs/bridges.

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: ProviderNetwork
metadata:
  name: e2e-provider
spec:
  defaultInterface: eth0
---
apiVersion: kubeovn.io/v1
kind: Vlan
metadata:
  name: e2e-vlan
spec:
  id: 100
  provider: e2e-provider
EOF
kubectl get providernetwork e2e-provider -o yaml
kubectl get vlan e2e-vlan -o yaml
```

What happens:

- Kube-OVN stores underlay intent (provider and VLAN binding).
- Real packet path effects require a compatible host network setup.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl show
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl show
```

### 5.5 `SecurityGroup`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: SecurityGroup
metadata:
  name: e2e-sg
spec:
  allowSameGroupTraffic: true
  ingressRules:
    - protocol: tcp
      portRangeMin: 80
      portRangeMax: 80
      remoteType: address
      remoteAddress: 0.0.0.0/0
      policy: allow
  egressRules:
    - protocol: all
      remoteType: address
      remoteAddress: 0.0.0.0/0
      policy: allow
EOF
kubectl get securitygroup e2e-sg -o yaml
```

What happens:

- A reusable L3/L4 policy object is created.
- You then associate it through Kube-OVN mechanisms/annotations for workloads.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl find port_group name=e2e-sg
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list acl | grep -E 'priority|match|action|name'
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list port_binding | grep -i security
```

### 5.6 `Vip`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: Vip
metadata:
  name: e2e-vip
spec:
  subnet: e2e-subnet
  v4ip: 10.66.0.200
EOF
kubectl get vip e2e-vip -o yaml
```

What happens:

- `10.66.0.200` is reserved as a virtual IP in subnet `e2e-subnet`.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_switch_port | grep -E 'virtual-ip|addresses|name'
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list dhcp_options | grep 10.66.0.200
```

### 5.7 `SwitchLBRule`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: SwitchLBRule
metadata:
  name: e2e-slr
spec:
  vip: 10.66.0.201
  namespace: e2e
  selector:
    - app:web
  sessionAffinity: None
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
EOF
kubectl get switchlbrule e2e-slr -o yaml
```

What happens:

- Kube-OVN creates a switch-scoped LB rule that maps VIP/port to selected backends.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lb-list
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list load_balancer | grep -E 'name|vips'
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list load_balancer
```

### 5.8 `QoSPolicy`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: QoSPolicy
metadata:
  name: e2e-qos
spec:
  bandwidthLimitRules:
    - name: limit-all
      interface: pod
      rateMax: "10"
      burstMax: "10"
      priority: 100
      direction: egress
      matchType: all
EOF
kubectl get qospolicy e2e-qos -o yaml
```

What happens:

- A QoS policy object is created for later association to traffic/workloads.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list qos
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl --columns=_uuid,direction,priority,match,action list qos
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl lflow-list | grep -i qos
```

### 5.9 `IPPool`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: IPPool
metadata:
  name: e2e-ippool
spec:
  subnet: e2e-subnet
  ips:
    - 10.66.0.50..10.66.0.60
EOF
kubectl get ippool e2e-ippool -o yaml
```

What happens:

- Kube-OVN tracks a constrained allocatable range in that subnet.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lsp-list e2e-subnet
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_switch_port | grep 10.66.0.
```

### 5.10 EIP/FIP/DNAT/SNAT families (`Iptables*` and `Ovn*`)

These CRDs model external NAT. On kind without routable external fabric, treat this as control-plane validation.

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: OvnEip
metadata:
  name: e2e-ovneip
spec:
  v4Ip: 10.66.0.210
  externalSubnet: e2e-subnet
---
apiVersion: kubeovn.io/v1
kind: OvnFip
metadata:
  name: e2e-ovnfip
spec:
  ovnEip: e2e-ovneip
  ipType: ip
  ipName: web
---
apiVersion: kubeovn.io/v1
kind: OvnDnatRule
metadata:
  name: e2e-ovndnat
spec:
  ovnEip: e2e-ovneip
  ipType: ip
  ipName: web
  protocol: tcp
  externalPort: "8080"
  internalPort: "80"
---
apiVersion: kubeovn.io/v1
kind: OvnSnatRule
metadata:
  name: e2e-ovnsnat
spec:
  ovnEip: e2e-ovneip
  v4IpCidr: 10.66.0.0/24
EOF
kubectl get ovneip,ovnfip,ovndnatrule,ovnsnatrule
kubectl get ovneip e2e-ovneip -o yaml
```

What happens:

- You define external IP and translation intent.
- With full external wiring, traffic can be mapped in/out through those rules.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-nat-list e2e-vpc
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list nat | grep -E 'type|external_ip|logical_ip'
```

### 5.11 `VpcNatGateway`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: VpcNatGateway
metadata:
  name: e2e-vpc-natgw
spec:
  vpc: e2e-vpc
  subnet: e2e-subnet
  lanIp: 10.66.0.254
EOF
kubectl get vpcnatgateway e2e-vpc-natgw -o yaml
```

What happens:

- Defines a dedicated NAT gateway object for VPC egress translation.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-list | grep e2e-vpc
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-nat-list e2e-vpc
```

### 5.12 `VpcEgressGateway`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: VpcEgressGateway
metadata:
  name: e2e-vpc-egw
spec:
  vpc: e2e-vpc
  replicas: 1
  internalSubnet: e2e-subnet
  externalSubnet: e2e-subnet
  policies:
    - snat: true
      ipBlocks:
        - 0.0.0.0/0
EOF
kubectl get vpcegressgateway e2e-vpc-egw -o yaml
```

What happens:

- Egress path for VPC traffic is explicitly modeled and controlled.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-policy-list e2e-vpc
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-route-list e2e-vpc
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list chassis
```

### 5.13 `BgpConf` and `EvpnConf`

Use these when integrating with external routers/fabrics.

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: BgpConf
metadata:
  name: e2e-bgp
spec:
  localASN: 65010
  peerASN: 65020
  routerId: 10.0.0.10
  neighbours:
    - 10.0.0.20
---
apiVersion: kubeovn.io/v1
kind: EvpnConf
metadata:
  name: e2e-evpn
spec:
  vni: 10010
  routeTargets:
    - "65010:10010"
EOF
kubectl get bgpconf e2e-bgp -o yaml
kubectl get evpnconf e2e-evpn -o yaml
```

What happens:

- Control-plane policy objects are created for BGP/EVPN behavior.
- Full effect requires compatible external peers and routing setup.

Note: The ASN/neighbour/route-target values here are placeholders to satisfy schema. Replace with real fabric values for functional routing.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-route-list e2e-vpc
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list datapath_binding
```

### 5.14 `DNSNameResolver` and `VpcDns`

Apply and verify:

```bash
kubectl apply -f - <<'EOF'
apiVersion: kubeovn.io/v1
kind: DNSNameResolver
metadata:
  name: e2e-dns-resolver
spec:
  name: "*.example.local."
---
apiVersion: kubeovn.io/v1
kind: VpcDns
metadata:
  name: e2e-vpc-dns
spec:
  vpc: e2e-vpc
  subnet: e2e-subnet
EOF
kubectl get dnsnameresolver e2e-dns-resolver -o yaml
kubectl get vpcdnses.kubeovn.io e2e-vpc-dns -o yaml
```

What happens:

- DNS policy/resolver objects for VPC-scoped name resolution are defined.

Note: `DNSNameResolver` is cluster-scoped and mainly used when domain-name matching features are enabled.

Note: `DNSNameResolver.spec.name` must match Kube-OVN DNS regex; FQDN-style names with trailing dot (for example `*.example.local.`) are accepted. Some installs may not register `VpcDns` CRD; verify with `kubectl get crd | grep -i vpcdns` before applying.

OVN direct validation:

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list address_set
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list acl | grep -i dns
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl lflow-list | grep -i dns
```

## 6) Observe events and status transitions

Useful watch commands while applying CRs:

```bash
kubectl get events -A --sort-by=.lastTimestamp
kubectl get subnet,vpc,ip,ippool,qospolicy,securitygroup,vip -A
kubectl get ovneip,ovnfip,ovndnatrule,ovnsnatrule -A
```

For deep troubleshooting:

```bash
kubectl -n kube-system logs deploy/kube-ovn-controller --tail=200
kubectl -n kube-system get pods -o wide
```

## 7) Cleanup

Delete sample resources:

```bash
kubectl delete -f 13-vpc-dns.yaml --ignore-not-found
kubectl delete -f 12-bgp-evpn.yaml --ignore-not-found
kubectl delete -f 11-vpc-egress-gateway.yaml --ignore-not-found
kubectl delete -f 10-vpc-nat-gateway.yaml --ignore-not-found
kubectl delete -f 09-nat-family.yaml --ignore-not-found
kubectl delete -f 08-ippool.yaml --ignore-not-found
kubectl delete -f 07-qos-policy.yaml --ignore-not-found
kubectl delete -f 06-switch-lb-rule.yaml --ignore-not-found
kubectl delete -f 05-vip.yaml --ignore-not-found
kubectl delete -f 04-security-group.yaml --ignore-not-found
kubectl delete -f 03-provider-vlan.yaml --ignore-not-found
kubectl delete -f 02-vpc.yaml --ignore-not-found
kubectl delete -f 01-subnet.yaml --ignore-not-found
kubectl delete ns e2e --ignore-not-found
```

Delete kind cluster:

```bash
kind delete cluster --name kube-ovn-e2e
```

## 8) Notes and caveats

- This guide is tailored to `v1.17.0` schema from `docs/reference/kube-ovn-api.en.md`.
- Kube-OVN CRD schemas evolve across releases. If a field is rejected, run:

```bash
kubectl explain <resource>.spec
```

Then adjust the manifest to your installed Kube-OVN version.

- In a pure local kind environment, underlay, BGP/EVPN, and some NAT external-connectivity scenarios are mostly control-plane validation unless you add real external routing interfaces.

- For exact field-level definitions, read:
  - `docs/reference/kube-ovn-api.en.md`
  - `docs/reference/kube-ovn-api.md`

## 9) OVN/OVS Vocabulary and Glossary

Use this quick glossary before running deep checks.

- `OVN Northbound (NB)`: Desired logical network intent (what you want), such as logical switches, routers, ACLs, LB, and NAT.
- `OVN Southbound (SB)`: Realized OVN control-plane state (how intent is translated), including chassis bindings, datapaths, and logical flows.
- `OVS`: Per-node dataplane switch that enforces forwarding and flows programmed from OVN.
- `Chassis`: An OVN node identity (usually one per Kubernetes node) that can host logical ports and datapaths.
- `Logical Switch (LS)`: A virtual L2 broadcast domain in OVN (Kube-OVN Subnet usually maps here).
- `Logical Switch Port (LSP)`: A logical endpoint on a logical switch (often a Pod NIC attachment point).
- `Logical Router (LR)`: A virtual L3 router interconnecting logical switches and external networks.
- `Logical Router Port (LRP)`: Router interface connecting LR to LS or another router.
- `Datapath Binding`: SB representation of a logical datapath instance with tunnel keys for realization.
- `Port Binding`: SB binding of a logical port to a chassis and runtime location.
- `ACL`: OVN access control rule attached to logical objects/port groups (allow/drop/reject logic).
- `Port Group`: A reusable group of ports used to apply ACL policy at scale.
- `Load Balancer (LB)`: OVN virtual load balancer object with VIP-to-backend mappings.
- `NAT`: OVN translation rules (`snat`, `dnat`, `dnat_and_snat`) attached to logical routers.
- `QoS`: OVN policy object for traffic shaping/marking behavior on logical ports/switches.
- `Address Set`: Named IP set used by ACLs for scalable matching.
- `Logical Flow`: SB-level pipeline rule generated from NB intent (not yet raw OpenFlow).
- `br-int`: OVS integration bridge where OVN logical networking is realized on each node.
- `OpenFlow rule`: Concrete flow installed in OVS bridges (`ovs-ofctl dump-flows`) to forward/filter traffic.
- `Geneve/VXLAN tunnel interface`: OVS tunnel ports used for encapsulated inter-node overlay traffic.

How to reason quickly:

- CRD (`kubectl get ...`) tells you Kubernetes intent object state.
- NB (`ovn-nbctl`) tells you OVN intended logical config.
- SB (`ovn-sbctl`) tells you OVN realized control-plane placement/flows.
- OVS (`ovs-vsctl`/`ovs-ofctl`) tells you actual node dataplane wiring and rules.

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           KUBERNETES (API / CRDs)                                    │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  Subnet  │  Vpc  │  Vlan  │  SecurityGroup  │  QoSPolicy  │  Vip  │  SwitchLBRule   │
│  IPPool  │  OvnEip/Fip/Dnat/Snat  │  VpcNatGateway  │  VpcEgressGateway            │
│  BgpConf │  EvpnConf │  DNSNameResolver  │  VpcDns                                │
└───────────────────────┬─────────────────────────────────────┬───────────────────────┘
                        │                                       │
                        │  kube-ovn-controller                  │  kube-ovn-cni
                        │  (translates CRDs → OVN NB)          │  (calls OVS/OVN)
                        ▼                                       │
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                         OVN NORTHBOUND (NB DB)                                       │
│  "What you want" — Desired logical network intent                                   │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────────────┐             │
│   │ Logical      │◄────►│ Logical      │      │ Port Group           │             │
│   │ Switch (LS)  │      │ Router (LR)  │      │ (security group port │             │
│   │              │      │              │      │  collection)         │             │
│   │ e2e-subnet   │      │ e2e-vpc      │      └──────────┬───────────┘             │
│   └──────┬───────┘      └──────┬───────┘                 │                         │
│          │                     │                         │                         │
│          │ LSP (Logical        │ LRP (Logical            │ ACL (Access             │
│          │ Switch Port)        │ Router Port)            │ Control List)           │
│          ▼                     ▼                         ▼                         │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────────────┐             │
│   │ LSP (pod-A)  │      │ LRP (to      │      │ ACL: allow tcp 80     │             │
│   │ addresses:   │      │  external)   │      │ ACL: drop all         │             │
│   │ 10.66.0.5    │      └──────────────┘      └──────────────────────┘             │
│   └──────────────┘                                                                  │
│                                                                                      │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐                     │
│   │ Load         │      │ NAT          │      │ QoS          │                     │
│   │ Balancer     │      │ (snat/dnat)  │      │ (rate limit) │                     │
│   │ VIP→backend  │      │ attached to  │      │ attached to  │                     │
│   └──────────────┘      │ router       │      │ LSP          │                     │
│                         └──────────────┘      └──────────────┘                     │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          │ ovn-northd (compiler)
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                         OVN SOUTHBOUND (SB DB)                                       │
│  "How it's realized" — Compiled logical flows + chassis bindings                   │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────────────┐             │
│   │ Datapath     │◄────►│ Port         │◄────►│ Chassis (node)        │             │
│   │ Binding      │      │ Binding      │      │                      │             │
│   │ (tunnel key, │      │ (which node  │      │ kube-ovn-e2e         │             │
│   │  datapath    │      │  hosts port) │      │ -control-plane       │             │
│   │  type)       │      │              │      │ -worker              │             │
│   └──────────────┘      └──────────────┘      └──────────────────────┘             │
│          │                                                                          │
│          │                                                                          │
│          ▼                                                                          │
│   ┌──────────────┐                                                                  │
│   │ Logical      │   Example logical flow:                                          │
│   │ Flow         │   "priority=100, match=(ip4.dst==10.66.0.5),                    │
│   │ (pipeline    │    action=(output to lsp-pod-A)"                                │
│   │  from NB)    │                                                                  │
│   └──────────────┘                                                                  │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          │ ovn-controller (per node)
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                         OVS (Open vSwitch) Dataplane                                 │
│  "Actual packet forwarding" — Per-node kernel/Userspace switching                  │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────┐   │
│   │                              Node: control-plane / worker                    │   │
│   │  ┌─────────────────────────────────────────────────────────────────────┐    │   │
│   │  │                         Bridge: br-int                               │    │   │
│   │  │  (integration bridge — OVN's main pipeline)                          │    │   │
│   │  │                                                                      │    │   │
│   │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐ │    │   │
│   │  │  │ Port:    │  │ Port:    │  │ Port:    │  │ Port: vxlan/geneve   │ │    │   │
│   │  │  │ veth-pod │  │ veth-pod │  │ patch-   │  │ (tunnel to other     │ │    │   │
│   │  │  │ (pod-A)  │  │ (pod-B)  │  │ to-br-   │  │  nodes)              │ │    │   │
│   │  │  └────┬─────┘  └────┬─────┘  │ provider │  └──────────┬───────────┘ │    │   │
│   │  │       │             │        └────┬─────┘             │             │    │   │
│   │  │       │             │             │                   │             │    │   │
│   │  │       ▼             ▼             ▼                   ▼             │    │   │
│   │  │  ┌────────────────────────────────────────────────────────────────┐ │    │   │
│   │  │  │                    OpenFlow Tables (0..255)                    │ │    │   │
│   │  │  │  • Table 0:  ingress port classification                       │ │    │   │
│   │  │  │  • Table 8:  OVN logical datapath lookup                       │ │    │   │
│   │  │  │  • Table 16: OVN logical input (tun_metadata)                  │ │    │   │
│   │  │  │  • Table 32: OVN logical output (output port)                  │ │    │   │
│   │  │  │  • Table 64: egress ACLs, QoS                                  │ │    │   │
│   │  │  │  • ...                                                         │ │    │   │
│   │  │  └────────────────────────────────────────────────────────────────┘ │    │   │
│   │  └─────────────────────────────────────────────────────────────────────┘    │   │
│   │                                                                              │   │
│   │  ┌─────────────────────────────────────────────────────────────────────┐    │   │
│   │  │  Bridge: br-provider (optional — physical NIC for underlay/VLAN)    │    │   │
│   │  └─────────────────────────────────────────────────────────────────────┘    │   │
│   └─────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              KEY MAPPINGS (quick reference)                          │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│  Kubernetes CRD        →  OVN NB Object          →  OVS Artifact                     │
│  ────────────────────────────────────────────────────────────────────────────────   │
│  Subnet                →  Logical Switch         →  br-int + tunnel ports           │
│  Vpc                   →  Logical Router         →  routing table entries           │
│  IP (Pod annotation)   →  Logical Switch Port    →  veth pair + ofport              │
│  SecurityGroup         →  Port Group + ACLs      →  OpenFlow rules (tables 16/64)   │
│  QoSPolicy             →  QoS registry           →  OpenFlow meter/queue            │
│  SwitchLBRule / Vip    →  Load Balancer + VIP    →  load balancer flows             │
│  OvnFip/OvnEip         →  NAT rule (router)      →  DNAT/SNAT OpenFlow              │
│  VpcNatGateway         →  NAT-enabled router     →  gateway chassis binding         │
│  BgpConf/EvpnConf      →  route policies         →  ECMP / VXLAN-EVPN               │
│                                                                                      │
│  OVS Bridge Types:                                                                   │
│  • br-int   – OVN integration bridge (all logical ports)                            │
│  • br-provider – physical NIC bridge (VLAN/tunnel underlay)                         │
│  • br-ex     – external gateway bridge (SNAT/DNAT to physical)                      │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              DATA FLOW (pod → pod across nodes)                      │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│   Pod-A (ctrl-plane)              OVS br-int                Geneve tunnel           │
│   10.66.0.5                      on control-plane          10.244.0.1→10.244.0.2   │
│        │                               │                           │                │
│        │ 1. packet                      │ 2. encap                   │ 3. decap      │
│        ▼                               ▼                           ▼                │
│   ┌─────────┐                    ┌───────────┐                ┌───────────┐         │
│   │  veth   │ ───► │ br-int │ ───► │ geneve   │ ──► ┌─────────┤ br-int    │         │
│   │  pair   │                    │          │    tunnel  │         │ (worker)  │         │
│   └─────────┘                    └───────────┘    ──► └─────────┴───────────┘         │
│                                                           │                          │
│                                                           ▼                          │
│                                                      ┌─────────┐                    │
│                                                      │  veth   │                    │
│                                                      │  pair   │                    │
│                                                      └─────────┘                    │
│                                                           │                          │
│                                                           ▼                          │
│                                                     Pod-B (worker)                   │
│                                                     10.66.0.7                        │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

## 10) OVN/OVS Command Cheat Sheet

Use these helpers first:

```bash
OVN_CENTRAL_POD=$(kubectl -n kube-system get pod -l app=ovn-central -o jsonpath='{.items[0].metadata.name}')
OVS_MASTER_POD=$(kubectl -n kube-system get pod -l app=ovs -o wide | awk '/control-plane/ {print $1; exit}')
OVS_WORKER_POD=$(kubectl -n kube-system get pod -l app=ovs -o wide | awk '/worker/ {print $1; exit}')
```

### `ovn-nbctl` (Northbound DB: desired network intent)

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl show
```

Shows high-level OVN topology (logical switches, routers, and connections).

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl ls-list
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-list
```

Lists logical switches (`ls`) and logical routers (`lr`).

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lsp-list <logical-switch>
```

Lists logical switch ports for a subnet/logical switch.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_switch
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_switch_port
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list logical_router
```

Dumps full object details for deep inspection.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lb-list
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list load_balancer
```

Inspects OVN load balancer objects and VIP/backend mappings.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-nat-list <logical-router>
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list nat
```

Shows NAT rules attached to routers and detailed NAT entries.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-policy-list <logical-router>
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl lr-route-list <logical-router>
```

Shows logical router policies and routes.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl find port_group name=<port-group>
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list acl
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list qos
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-nbctl list address_set
```

Checks security policy (port groups/ACL), QoS, and address-set objects.

Note: In your OVN build, `queue` (NB) and `qos` (SB) tables are not exposed by `ovn-*ctl`. Prefer NB `qos` plus SB `lflow-list` checks.

### `ovn-sbctl` (Southbound DB: realized OVN state)

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl show
```

Shows SB topology and chassis bindings.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl lflow-list
```

Lists logical flows generated from NB intent.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list port_binding
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list datapath_binding
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list chassis
```

Shows port/datapath/chassis realization and placement.

```bash
kubectl -n kube-system exec "$OVN_CENTRAL_POD" -- ovn-sbctl list load_balancer
```

Verifies SB-side load balancer objects.

Note: In your OVN build, `nat` is not an SB table exposed by `ovn-sbctl`; NAT inspection is done via NB (`ovn-nbctl lr-nat-list` and `ovn-nbctl list nat`).

### `ovs-vsctl` / `ovs-ofctl` / `ovsdb-client` (OVS dataplane)

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -- ovs-vsctl show
kubectl -n kube-system exec "$OVS_WORKER_POD" -- ovs-vsctl show
```

Shows bridges, ports, and interface wiring on each node.

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -- ovs-vsctl list-br
kubectl -n kube-system exec "$OVS_WORKER_POD" -- ovs-vsctl list-br
```

Lists OVS bridges (for example `br-int`).

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -- ovs-vsctl list interface
kubectl -n kube-system exec "$OVS_WORKER_POD" -- ovs-vsctl list interface
```

Shows interface-level details (type, options, ofport, admin/link state).

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -- ovs-vsctl find interface type=geneve
kubectl -n kube-system exec "$OVS_WORKER_POD" -- ovs-vsctl find interface type=geneve
```

Confirms tunnel interfaces and their options for overlay transport.

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -- ovs-ofctl show br-int
kubectl -n kube-system exec "$OVS_WORKER_POD" -- ovs-ofctl show br-int
```

Shows OpenFlow switch port table on `br-int`.

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -- ovs-ofctl dump-flows br-int
kubectl -n kube-system exec "$OVS_WORKER_POD" -- ovs-ofctl dump-flows br-int
```

Dumps OpenFlow rules currently programmed into OVS.

```bash
kubectl -n kube-system exec "$OVS_MASTER_POD" -- ovsdb-client dump Open_vSwitch Bridge Port Interface
kubectl -n kube-system exec "$OVS_WORKER_POD" -- ovsdb-client dump Open_vSwitch Bridge Port Interface
```

Raw OVSDB dump for complete bridge/port/interface state.
