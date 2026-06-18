# Valkey on Kubernetes with Helm, Command Cheat Sheet


Helm Repo

```bash
# Add the official Valkey Helm repo
helm repo add valkey https://valkey.io/valkey-helm/

# Sync the latest chart index
helm repo update

# Confirm the repo was added
helm repo list
# Output
NAME  	URL                           
valkey	https://valkey.io/valkey-helm/


helm search repo valkey/
# Output
NAME                  	CHART VERSION	APP VERSION	DESCRIPTION                         
valkey/valkey         	0.9.4        	9.0.2      	A Helm chart for Kubernetes         
valkey/valkey-operator	0.2.0        	v0.2.0     	A Helm chart for the Valkey Operator


# List all available chart versions
helm search repo valkey/valkey --versions
# Output
NAME                  	CHART VERSION	APP VERSION	DESCRIPTION                         
valkey/valkey         	0.9.4        	9.0.2      	A Helm chart for Kubernetes         
valkey/valkey         	0.9.3        	9.0.1      	A Helm chart for Kubernetes         
valkey/valkey         	0.9.2        	9.0.1      	A Helm chart for Kubernetes         
valkey/valkey         	0.9.1        	9.0.1      	A Helm chart for Kubernetes         
valkey/valkey         	0.9.0        	9.0.1      	A Helm chart for Kubernetes         
valkey/valkey         	0.8.1        	8.1.4      	A Helm chart for Kubernetes         
valkey/valkey         	0.8.0        	8.1.4      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.7        	8.1.4      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.6        	8.1.4      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.5        	8.1.4      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.4        	8.1.3      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.3        	8.1.3      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.2        	8.1.3      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.1        	8.1.3      	A Helm chart for Kubernetes         
valkey/valkey         	0.7.0        	8.1.3      	A Helm chart for Kubernetes         
valkey/valkey         	0.6.0        	8.1.3      	A Helm chart for Kubernetes         
valkey/valkey         	0.5.1        	8.1.3      	A Helm chart for Kubernetes         
valkey/valkey         	0.5.0        	8.1.0      	A Helm chart for Kubernetes         
valkey/valkey         	0.4.0        	8.1.1      	A Helm chart for Kubernetes         
valkey/valkey         	0.3.0        	8.1.0      	A Helm chart for Kubernetes         
valkey/valkey         	0.2.0        	8.1.0      	A Helm chart for Kubernetes         
valkey/valkey         	0.1.0        	8.1.0      	A Helm chart for Kubernetes         
valkey/valkey-operator	0.2.0        	v0.2.0     	A Helm chart for the Valkey Operator
valkey/valkey-operator	0.1.1        	v0.1.0     	A Helm chart for the Valkey Operator
valkey/valkey-operator	0.1.0        	v0.1.0     	A Helm chart for the Valkey Operator


# Preview all default chart values
helm show values valkey/valkey

# Remove the repo
helm repo remove valkey
```

Chart Inspection
```bash
# Download and extract the full chart locally
helm pull valkey/valkey --untar

# Preview all Kubernetes resources Helm will create without deploying
helm template valkey valkey/valkey \
  --namespace valkey \
  -f values.yaml
```

Namespace
```bash
# Create the namespace
kubectl create namespace valkey

# Delete the namespace and everything in it
kubectl delete namespace valkey
```

Install / Upgrade / Uninstall

```bash
# Install Valkey using your values file
helm install valkey valkey/valkey \
  --namespace valkey \
  -f values.yaml

# Upgrade an existing release with new values
helm upgrade valkey valkey/valkey \
  --namespace valkey \
  -f values.yaml

# Uninstall the release
helm uninstall valkey --namespace valkey

# List all Helm releases across all namespaces
helm list -A
```

Verify Deployment
```bash
# Watch pods come up
kubectl get pods -n valkey -w

# Check which Kubernetes node each pod landed on
kubectl get pods -n valkey -o wide
# Output
NAME       READY   STATUS    RESTARTS   AGE     IP           NODE                         NOMINATED NODE   READINESS GATES
valkey-0   1/1     Running   0          6h29m   10.0.9.39    ip-10-0-8-46.ec2.internal    <none>           <none>
valkey-1   1/1     Running   0          6h29m   10.0.5.129   ip-10-0-5-90.ec2.internal    <none>           <none>
valkey-2   1/1     Running   0          6h29m   10.0.2.41    ip-10-0-1-130.ec2.internal   <none>           <none>



# Check the three services
kubectl get svc -n valkey
# Output
NAME              TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
valkey            ClusterIP   172.20.141.197   <none>        6379/TCP   6h30m
valkey-headless   ClusterIP   None             <none>        6379/TCP   6h30m
valkey-read       ClusterIP   172.20.221.18    <none>        6379/TCP   6h30m

# Check PVCs were created and bound
kubectl get pvc -n valkey
# Output
NAME                   STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
valkey-data-valkey-0   Bound    pvc-07162757-212f-405d-a769-9d84cab5d2e4   5Gi        RWO            gp2            <unset>                 6h30m
valkey-data-valkey-1   Bound    pvc-fafa3d34-13b2-4f5c-9d15-f861982f314c   5Gi        RWO            gp2            <unset>                 6h30m
valkey-data-valkey-2   Bound    pvc-bf7db4ad-df21-4c09-9be9-d5647550c8c4   5Gi        RWO            gp2            <unset>                 6h30m

```
```bash
# Describe a pod — useful for debugging scheduling issues
kubectl describe pod valkey-0 -n valkey
```

```yaml
Name:             valkey-0
Namespace:        valkey
Priority:         0
Service Account:  valkey
Node:             ip-10-0-8-46.ec2.internal/10.0.8.46
Start Time:       Thu, 18 Jun 2026 10:04:03 +0200
Labels:           app.kubernetes.io/instance=valkey
                  app.kubernetes.io/name=valkey
                  apps.kubernetes.io/pod-index=0
                  controller-revision-hash=valkey-669f7c7f64
                  statefulset.kubernetes.io/pod-name=valkey-0
Annotations:      checksum/config: b541e089c7c68bfdb2b1d4ed5debbf52
                  checksum/initconfig: 68c0271a427cd2c8b92c1b37b45e41c0
Status:           Running
SeccompProfile:   RuntimeDefault
IP:               10.0.9.39
IPs:
  IP:           10.0.9.39
Controlled By:  StatefulSet/valkey
Init Containers:
  valkey-init:
    Container ID:  containerd://292bf32a68a79d473ef918761cd70fb55f9ea6f6553d0685b64c7da2a521de37
    Image:         docker.io/valkey/valkey:9.0.2
    Image ID:      docker.io/valkey/valkey@sha256:930b41430fb727f533c5982fe509b6f04233e26d0f7354e04de4b0d5c706e44e
    Port:          <none>
    Host Port:     <none>
    Command:
      /scripts/init.sh
    State:          Terminated
      Reason:       Completed
      Exit Code:    0
      Started:      Thu, 18 Jun 2026 10:04:06 +0200
      Finished:     Thu, 18 Jun 2026 10:04:06 +0200
    Ready:          True
    Restart Count:  0
    Environment:
      POD_INDEX:   (v1:metadata.labels['apps.kubernetes.io/pod-index'])
    Mounts:
      /data from valkey-data (rw)
      /etc/valkey from valkey-acl (rw)
      /scripts from scripts (rw)
      /usr/local/etc/valkey/valkey.conf from valkey-config (rw,path="valkey.conf")
      /valkey-auth-secret from valkey-auth-secret (ro)
Containers:
  valkey:
    Container ID:  containerd://49651fa66f8f08f19f0e591efc965c108265569800c45a83a5169776983f1d65
    Image:         docker.io/valkey/valkey:9.0.2
    Image ID:      docker.io/valkey/valkey@sha256:930b41430fb727f533c5982fe509b6f04233e26d0f7354e04de4b0d5c706e44e
    Port:          6379/TCP (tcp)
    Host Port:     0/TCP (tcp)
    Command:
      valkey-server
    Args:
      /data/conf/valkey.conf
    State:          Running
      Started:      Thu, 18 Jun 2026 10:04:07 +0200
    Ready:          True
    Restart Count:  0
    Liveness:       exec [sh -c valkey-cli ping] delay=0s timeout=1s period=10s #success=1 #failure=3
    Startup:        exec [sh -c valkey-cli ping] delay=0s timeout=1s period=10s #success=1 #failure=3
    Environment:
      POD_INDEX:         (v1:metadata.labels['apps.kubernetes.io/pod-index'])
      VALKEY_LOGLEVEL:  notice
    Mounts:
      /data from valkey-data (rw)
      /etc/valkey from valkey-acl (rw)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  valkey-data:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  valkey-data-valkey-0
    ReadOnly:   false
  scripts:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      valkey-init-scripts
    Optional:  false
  valkey-acl:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:     Memory
    SizeLimit:  <unset>
  valkey-config:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      valkey-config
    Optional:  false
  valkey-auth-secret:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  valkey-auth
    Optional:    false
QoS Class:       BestEffort
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:          <none>

```

valkey-cli: Primary
```bash
# Connect to the primary
kubectl exec -it valkey-0 \
  -n valkey \
  -c valkey -- \
  valkey-cli -a str0ngPassw0rd! \ # Password just for demo
  --no-auth-warning

# Verify topology — role, connected replicas, replication offset
INFO replication

# Output
127.0.0.1:6379> 
127.0.0.1:6379> 
127.0.0.1:6379> INFO replication
# Replication
role:master
connected_slaves:2
min_slaves_good_slaves:2
slave0:ip=valkey-1.valkey-headless.valkey.svc.cluster.local,port=6379,state=online,offset=32375,lag=0,type=replica
slave1:ip=valkey-2.valkey-headless.valkey.svc.cluster.local,port=6379,state=online,offset=32375,lag=0,type=replica
replicas_waiting_psync:0
master_failover_state:no-failover
master_replid:673073e1b18f6d15858453ccf3fccb805c9e9000
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:32375
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:10485760
repl_backlog_first_byte_offset:1
repl_backlog_histlen:32375


# Confirm values.yaml config landed
CONFIG GET maxmemory-policy
# Output
1) "maxmemory-policy"
2) "allkeys-lru"


CONFIG GET appendonly
# Output
1) "appendonly"
2) "yes"

# Write a key
SET demo:counter 42

# Atomically increment a key
INCR demo:counter

# Read a key
GET demo:counter

```
valkey-cli, Replica
```bash
# Connect to replica
kubectl exec -it valkey-1 \
  -n valkey \
  -c valkey -- \
  valkey-cli -a str0ngPassw0rd! \  Password just for demo
  --no-auth-warning

# Verify replica status — role, master link, sync status
INFO replication
# Output
# Replication
role:slave
master_host:valkey-0.valkey-headless.valkey.svc.cluster.local
master_port:6379
master_link_status:up
master_last_io_seconds_ago:7
master_sync_in_progress:0
slave_read_repl_offset:32529
slave_repl_offset:32529
replicas_repl_buffer_size:0
replicas_repl_buffer_peak:0
slave_priority:100
slave_read_only:1
replica_announced:1
connected_slaves:0
min_slaves_good_slaves:0
replicas_waiting_psync:0
master_failover_state:no-failover
master_replid:673073e1b18f6d15858453ccf3fccb805c9e9000
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:32529
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:10485760
repl_backlog_first_byte_offset:15
repl_backlog_histlen:32515


# Confirm data replicated from primary
GET demo:counter
```


Debugging
```bash
# Check pod logs
kubectl logs valkey-0 -n valkey
#-- Output --
Defaulted container "valkey" out of: valkey, valkey-init (init)
1:M 18 Jun 2026 08:04:07.904 * oO0OoO0OoO0Oo Valkey is starting oO0OoO0OoO0Oo
1:M 18 Jun 2026 08:04:07.904 * Valkey version=9.0.2, bits=64, commit=00000000, modified=0, pid=1, just started
1:M 18 Jun 2026 08:04:07.904 * Configuration loaded
1:M 18 Jun 2026 08:04:07.905 * monotonic clock: POSIX clock_gettime
1:M 18 Jun 2026 08:04:07.905 * Running mode=standalone, port=6379.
1:M 18 Jun 2026 08:04:07.906 * Server initialized
1:M 18 Jun 2026 08:04:07.908 * Creating AOF base file appendonly.aof.1.base.rdb on server start
1:M 18 Jun 2026 08:04:07.910 * Creating AOF incr file appendonly.aof.1.incr.aof on server start
1:M 18 Jun 2026 08:04:07.910 * Ready to accept connections tcp
1:M 18 Jun 2026 08:04:27.639 * Replica valkey-1.valkey-headless.valkey.svc.cluster.local:6379 asks for synchronization
1:M 18 Jun 2026 08:04:27.639 * Full resync requested by replica valkey-1.valkey-headless.valkey.svc.cluster.local:6379
1:M 18 Jun 2026 08:04:27.639 * Replication backlog created, my new replication IDs are '673073e1b18f6d15858453ccf3fccb805c9e9000' and '0000000000000000000000000000000000000000'
1:M 18 Jun 2026 08:04:27.639 * Delay next BGSAVE for diskless SYNC
1:M 18 Jun 2026 08:04:32.979 * Starting BGSAVE for SYNC with target: replicas sockets using: normal sync
1:M 18 Jun 2026 08:04:32.979 * Background RDB transfer started by pid 26 to pipe through parent process
26:C 18 Jun 2026 08:04:32.980 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
1:M 18 Jun 2026 08:04:32.980 * Diskless rdb transfer, done reading from pipe, 1 replicas still up.
1:M 18 Jun 2026 08:04:33.080 * Background RDB transfer terminated with success
1:M 18 Jun 2026 08:04:33.080 * Streamed RDB transfer with replica valkey-1.valkey-headless.valkey.svc.cluster.local:6379 succeeded (socket). Waiting for REPLCONF ACK from replica to enable streaming
1:M 18 Jun 2026 08:04:33.080 * Synchronization with replica valkey-1.valkey-headless.valkey.svc.cluster.local:6379 succeeded
1:M 18 Jun 2026 08:04:51.321 * Replica valkey-2.valkey-headless.valkey.svc.cluster.local:6379 asks for synchronization
1:M 18 Jun 2026 08:04:51.321 * Full resync requested by replica valkey-2.valkey-headless.valkey.svc.cluster.local:6379
1:M 18 Jun 2026 08:04:51.321 * Delay next BGSAVE for diskless SYNC
1:M 18 Jun 2026 08:04:56.067 * Starting BGSAVE for SYNC with target: replicas sockets using: normal sync
1:M 18 Jun 2026 08:04:56.067 * Background RDB transfer started by pid 41 to pipe through parent process
41:C 18 Jun 2026 08:04:56.068 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
1:M 18 Jun 2026 08:04:56.068 * Diskless rdb transfer, done reading from pipe, 1 replicas still up.
1:M 18 Jun 2026 08:04:56.169 * Background RDB transfer terminated with success
1:M 18 Jun 2026 08:04:56.169 * Streamed RDB transfer with replica valkey-2.valkey-headless.valkey.svc.cluster.local:6379 succeeded (socket). Waiting for REPLCONF ACK from replica to enable streaming
1:M 18 Jun 2026 08:04:56.169 * Synchronization with replica valkey-2.valkey-headless.valkey.svc.cluster.local:6379 succeeded
1:M 18 Jun 2026 09:04:08.061 * 1 changes in 3600 seconds. Saving...
1:M 18 Jun 2026 09:04:08.062 * Background saving started by pid 2545
2545:C 18 Jun 2026 09:04:08.065 * DB saved on disk
2545:C 18 Jun 2026 09:04:08.066 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
1:M 18 Jun 2026 09:04:08.162 * Background saving terminated with success

# Check init container logs
kubectl logs valkey-0 -n valkey -c valkey-init

#-- Output --
➜  valkey kubectl logs valkey-0 -n valkey -c valkey-init
Thu Jun 18 08:04:06 UTC 2026 Creating configuration in /data/conf...
Thu Jun 18 08:04:06 UTC 2026 Generating base valkey.conf
Thu Jun 18 08:04:06 UTC 2026 Creating /etc/valkey directory for ACL file
Thu Jun 18 08:04:06 UTC 2026 Preparing ACL file at /etc/valkey/users.acl
Thu Jun 18 08:04:06 UTC 2026 Generating ACL entries for users
Thu Jun 18 08:04:06 UTC 2026 Using inline password for user default
Thu Jun 18 08:04:06 UTC 2026 Using inline password for user replication-user
Thu Jun 18 08:04:06 UTC 2026 ACL file created with 0400 permissions
Thu Jun 18 08:04:06 UTC 2026 Configuring replication mode
Thu Jun 18 08:04:06 UTC 2026 This pod (index 0) is configured as MASTER
Thu Jun 18 08:04:06 UTC 2026 Configured write safety: require 1 replicas with max 10s lag
Thu Jun 18 08:04:06 UTC 2026 Appending /usr/local/etc/valkey/valkey.conf


# Check storage classes available on the cluster
kubectl get storageclass

# Unset a broken kubeconfig environment variable
unset KUBECONFIG
```