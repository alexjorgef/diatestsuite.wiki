# Developing, Testing, and Building the DIA platform with Minikube

## Preparing the local files

1. Clone the DIA repository:

```shell
git clone git@github.com:diadata-org/diadata.git
```

2. Change directory:

```shell
cd diadata
```

## Preparing a local cluster

> Note: Minikube runs on a virtualization layer on the host. The [docker](https://minikube.sigs.k8s.io/docs/drivers/docker/) driver is usually the recommended and default option and should be seen as a requirement. For other supported drivers, please refer to [Minikube's official documentation](https://minikube.sigs.k8s.io/docs/drivers/). You can also check [Minikube's handbook](https://minikube.sigs.k8s.io/docs/handbook/) for advanced command usage.

1. First, install dependencies: [Minikube](https://github.com/kubernetes/minikube#installation) and [Docker](https://www.docker.com/).

2. Next, start the development environment by running the following command to start a Minikube node:

```shell
./testenv.sh start
```

3. Build the necessary service containers by executing the following commands:

```shell
./testenv.sh build
```

4. Run the installation script to set up the necessary services (Redis cache, Kafka streams, PostgreSQL, and InfluxDB databases) by executing the following commands:

```shell
./testenv.sh install
```

Now that you have the local cluster running, you are ready to start.

## Other useful commands

To stop the cluster:

```shell
./testenv.sh stop
```

To delete the cluster node:

```shell
./testenv.sh delete
```