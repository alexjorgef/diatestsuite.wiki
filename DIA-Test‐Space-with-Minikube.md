# Developing, Testing, and Building the DIA platform with Minikube

## Preparing a local cluster

> Note: Minikube runs on a virtualization layer on the host. The [docker](https://minikube.sigs.k8s.io/docs/drivers/docker/) driver is usually the recommended and default option and should be seen as a requirement. For other supported drivers, please refer to [Minikube's official documentation](https://minikube.sigs.k8s.io/docs/drivers/). You can also check [Minikube's handbook](https://minikube.sigs.k8s.io/docs/handbook/) for advanced command usage.

1. First, [install Minikube](https://github.com/kubernetes/minikube#installation).

2. Next, start the development environment by running the following command to start a Minikube node:

```shell
minikube start
```

3. Clone the DIA repository and change your directory to the root directory of the project.
4. Build the necessary service containers by executing the following commands:

```shell
minikube image build -t us.icr.io/dia-registry/devops/build:latest -f build/build/Dockerfile-DiadataBuild .
minikube image build -t us.icr.io/dia-registry/devops/build-117:latest -f build/build/Dockerfile-DiadataBuild-117 .
minikube image build -t diadata.filtersblockservice:latest -f build/Dockerfile-filtersBlockService .
minikube image build -t diadata.tradesblockservice:latest -f build/Dockerfile-tradesBlockService .
```

5. Run the initialization script to set up the necessary services (Redis cache, Kafka streams, PostgreSQL, and InfluxDB databases) by executing the following commands:

```shell
kubectl create -f deployments/k8s-yaml/influx.yaml
kubectl create -f deployments/k8s-yaml/redis.yaml
kubectl create -f deployments/k8s-yaml/postgres.yaml
kubectl create -f deployments/k8s-yaml/kafka.yaml
kubectl create -f deployments/k8s-yaml/tradesblockservice.yaml
kubectl create -f deployments/k8s-yaml/filtersblockservice.yaml
```

Now that you have the local cluster running, you are ready to start.

## Accessing UIs and data endpoints

### Kubernetes Dashboard

To start the Kubernetes Dashboard, use the following command:

```shell
minikube dashboard --url=true --port=8083
```

Once the dashboard service is ready, you can visit the web interface in your browser.

### Data stores

Forward the ports of the data stores services to localhost:

* PostgreSQL Database: `kubectl port-forward deployment/postgres 5432:5432`
* Redis Cache: `kubectl port-forward deployment/redis 6379:6379`
* InfluxDB Database: `kubectl port-forward deployment/influx 8086:8086`

## Other useful commands

To stop the cluster:

```shell
minikube stop
```

To delete the cluster node:

```shell
minikube delete
```