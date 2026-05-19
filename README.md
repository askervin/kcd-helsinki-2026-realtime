# Trying out Balloons with cpuClasses

## Install NRI Balloons policy with cpuClasses (nri-plugins PR #667)

```bash
helm install \
    --devel \
    -n kube-system \
    balloons \
    oci://ghcr.io/askervin/nri-plugins/helm-charts/nri-resource-policy-balloons \
    --version v0.12-pr667-unstable \
    --set image.name=ghcr.io/askervin/nri-plugins/nri-resource-policy-balloons \
    --set image.tag=v0.12-pr667-unstable \
    --set image.pullPolicy=Always \
    --set config.control.rdt.enable=true # RDT not used, but it gives CAP_SYS_ADMIN for C-state disabling
```


## Replace the default balloons configuration

```yaml
kubectl apply -f - <<EOF

apiVersion: config.nri/v1alpha1
kind: BalloonsPolicy
metadata:
  name: default
  namespace: kube-system
spec:
  agent:
    nodeResourceTopology: true
  allocatorTopologyBalancing: true

  control:
    rdt:
      enable: false

  cpuClasses:
  - name: realtime-cpuclass
    disabledCstates: [C6, C8]
    turboPriority: 1
    maxFreq: turbo
    minFreq: turbo

  - name: default
    minFreq: min
    maxFreq: turbo

  schedulingClasses:
  - name: realtime-schedclass
    policy: fifo
    ioClass: rt

  balloonTypes:
  - name: realtime
    cpuClass: realtime-cpuclass
    schedulingClass: realtime-schedclass
    preferNewBalloons: true

  - name: dedicated-cpus
    matchExpressions:
    - key: qosclass
      operator: In
      values:
      - Guaranteed
    preferNewBalloons: true

  - name: default
    maxBalloons: 2
    shareIdleCPUsInSame: numa

  log:
    debug:
    - policy
    - cpu
    klog:
      skip_headers: true
    source: true
  pinCPU: true
  pinMemory: false
  reservedPoolNamespaces:
  - kube-system
  reservedResources:
    cpu: 1000m
EOF
```

## Create a realtime pod

```yaml
kubectl create -f - <<EOF

apiVersion: v1
kind: Pod
metadata:
  name: pod0
  annotations:
    balloon.balloons.resource-policy.nri.io: realtime
  labels:
    app: pod0
spec:
  containers:
  - name: pod0c0
    image: quay.io/prometheus/busybox
    imagePullPolicy: IfNotPresent
    command:
      - sh
      - -c
      - echo pod0c0 \$(sleep inf)
    resources:
      requests:
        cpu: 4
        memory: '100M'
      limits:
        cpu: 4
        memory: '100M'
  terminationGracePeriodSeconds: 1
EOF
```

## Verify

Check CPUs allowed for the realtime pod

```bash
kubectl exec pod0 -- grep Cpus_allowed_list /proc/1/status
```

Check disabled C-states

```
grep 1 /sys/devices/system/cpu/cpu*/cpuidle/state*/disable
```

Check effective minimum, current and maximum CPU frequencies

```bash
for i in $(seq 0 $(( $(nproc) - 1 )) ); do \
    echo cpu$i $(grep . /sys/devices/system/cpu/cpu$i/cpufreq/scaling_{min,cur,max}_freq \
    | sed -e "s/.*scaling_//g" -e "s/_freq//g"); \
done
```

Below is an example output on an old i9 desktop.

```
$ kubectl exec pod0 -- grep Cpus_allowed_list /proc/1/status
Cpus_allowed_list:      2-3,12-13

$ grep 1 /sys/devices/system/cpu/cpu*/cpuidle/state*/disable
/sys/devices/system/cpu/cpu12/cpuidle/state3/disable:1
/sys/devices/system/cpu/cpu13/cpuidle/state3/disable:1
/sys/devices/system/cpu/cpu2/cpuidle/state3/disable:1
/sys/devices/system/cpu/cpu3/cpuidle/state3/disable:1

$ for i in $(seq 0 $(( $(nproc) - 1 )) ); do \
    echo cpu$i $(grep . /sys/devices/system/cpu/cpu$i/cpufreq/scaling_{min,cur,max}_freq \
    | sed -e "s/.*scaling_//g" -e "s/_freq//g"); \
done
cpu0 min:1200000 cur:1200174 max:3300000
cpu1 min:1200000 cur:1200000 max:3300000
cpu2 min:4300000 cur:4058773 max:4300000
cpu3 min:4300000 cur:4098842 max:4300000
cpu4 min:1200000 cur:1200366 max:3300000
cpu5 min:1200000 cur:1299999 max:3300000
cpu6 min:1200000 cur:1300013 max:3300000
cpu7 min:1200000 cur:1200000 max:3300000
cpu8 min:1200000 cur:1200003 max:3300000
cpu9 min:1200000 cur:1200007 max:3300000
cpu10 min:1200000 cur:1200130 max:3300000
cpu11 min:1200000 cur:1199941 max:3300000
cpu12 min:4300000 cur:4300000 max:4300000
cpu13 min:4300000 cur:4300000 max:4300000
cpu14 min:1200000 cur:1200000 max:3300000
cpu15 min:1200000 cur:1200000 max:3300000
cpu16 min:1200000 cur:1200000 max:3300000
cpu17 min:1200000 cur:1200021 max:3300000
cpu18 min:1200000 cur:1199667 max:3300000
cpu19 min:1200000 cur:1200000 max:3300000
```

CPU pairs (2, 12), and (3, 13) are two hyperthreads of the same
physical CPU cores. That is, full physical cores were given to the
realtime container, isolating it from interference with other
workloads running on a neighboring hyperthread. Other balloonType
options to consider include `hideHyperthreads: true` (show only one
hyperthread per core to the realtime container), and `minBalloons: 1;
minCPUs: 4` (pre-allocate CPUs for the realtime workload).

Refer to [Balloons
documentation](https://containers.github.io/nri-plugins/stable/docs/resource-policy/policy/balloons.html)
for more details.

## Cleanup and uninstall

Delete the realtime pod.

```bash
kubectl delete pod pod0
```

Apply a balloons configuration that will let every running container
run on every CPU in the system and configure all CPUs scale on any
frequency without any C-states disabled.

```bash
kubectl apply -f - <<EOF

apiVersion: config.nri/v1alpha1
kind: BalloonsPolicy
metadata:
  name: default
  namespace: kube-system
spec:
  control:
    rdt:
      enable: false
  cpuClasses:
  - name: default
    minFreq: min
    maxFreq: turbo
  balloonTypes:
  - name: reserved
    namespaces:
    - "*"
    shareIdleCPUsInSame: system
  reservedResources:
    cpu: 1000m
  pinCPU: true
  pinMemory: true
EOF
```

Uninstall the balloons policy.

```bash
helm uninstall -n kube-system balloons
```

Delete related CRDs installed by helm.
```
kubectl delete crd balloonspolicies.config.nri
kubectl delete crd noderesourcetopologies.topology.node.k8s.io
```
