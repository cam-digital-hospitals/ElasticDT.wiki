# Creating a new cluster

We can create a new **single-node** cluster using:
```bash
kind create cluster --config Infrastructure/kind.yaml
```

The `kind.yaml` file will look like this:
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: elastic-dt
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30000
        hostPort: 80
      - containerPort: 30001
        hostPort: 9000
        # Limit the traefik dashboard to localhost
        listenAddress: "127.0.0.1"
    extraMounts:
      - hostPath: mnt/data
        containerPath: /data
```

Firstly, since the `kind` cluster is running in a Docker container, we use `extraPortMappings` to expose our [NodePorts](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport) to the host machine.

> [!IMPORTANT]
> Note that by default, services can only use `NodePort` numbers with the range `30000-32767`.

This results in the following networking:
![Generic k8s architecture](images/generic_arch.png)

Directories mounted to the `kind` node can be further mounted within each pod as [persistent volumes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/#create-a-persistentvolume).  An example setup is as follows:

Host | Kind | Pod
-|-|-
`mnt/data/mysql_data` | `/data/mysql_data` | `/var/lib/mysql`
`mnt/data/influxdb_data` | `/data/influxdb_data` | `/var/lib/influxdb2`
`mnt/data/neo4j_data` | `/data/neo4j_data` | `/data`

## Adding services

We can now add services to our cluster using `helm` or `kubectl` directly. For example, the `k8s-monitor.sh` script adds a Kubernetes dashboard to our cluster and makes it available at http://localhost:8443.

> [!NOTE]
> To actually use the dashboard, we create the `default` role in the `monitoring` namespace and grant it the `cluster-admin` role across all cluster namespaces.  We then generate a *token* that can be used to log in as this user(role).

To speed up the loading of an existing configuration to a new `kind` cluster, we can list our deployed Helm charts in a `helmfile.yaml` YAML file and use `helmfile sync helmfile.yaml`.

### Service upgrades

In Kubernetes, a `Service` is linked to a `Deployment` (or `StatefulSet`/`DaemonSet`) using a `selector`.  To update a deployment (for example, to load in a new Docker image), use:
```bash
kubectl rollout restart deploy/my-deployment-name
```
