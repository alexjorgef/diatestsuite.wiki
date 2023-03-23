Welcome to the DIA DevKit wiki! DIA Development Toolkit is a toolkit for testing the DIA ecosystem locally.

## Requirements

> For supported minikube's drivers check [the official documentation](https://minikube.sigs.k8s.io/docs/drivers/). The [docker](https://docs.docker.com/get-docker/) driver is the recommended and default option, therefore should be seen as requirement.

* [minikube](https://minikube.sigs.k8s.io/docs/): minikube quickly sets up a local Kubernetes cluster
* [kubectl](https://kubernetes.io/docs/reference/kubectl/kubectl/): kubectl controls the Kubernetes cluster manager

Optional:

* [k9s](https://k9scli.io/): k9s is a terminal based UI to interact with your Kubernetes clusters

## Getting Started

Initialize the cluster:

```shell
./deployments/init.sh
```

Start the cluster's containers:

```shell
./deployments/start.sh
```

## Advanced Usage

> For more information about minikube CLI commands, check the handbook [here](https://minikube.sigs.k8s.io/docs/handbook/).

You can stop the cluster's containers with:

```shell
./deployments/stop.sh
```

Finally, start the Kubernetes Dashboard UI to see your cluster:

```shell
minikube dashboard --url=true --port=8083
```

After the dashboard service is ready, you can visit the web interface on your favorite browser:

```
http://127.0.0.1:8083/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/
```

Stop and delete the entire cluster:

> Be aware, this command delete all minikube nodes you have!

```shell
minikube delete --all --purge
```

Forward ports to localhost:

```shell
# REST Server
kubectl port-forward diadata-clusterdev-http-restserver 8081:8081

# GraphQL Server
kubectl port-forward diadata-clusterdev-http-graphqlserver 1111:1111

# PostgreSQL Database
kubectl port-forward diadata-clusterdev-db-postgres 5432:5432

# Redis Cache
kubectl port-forward diadata-clusterdev-db-redis 6379:6379

# InfluxDB Datastore
kubectl port-forward diadata-clusterdev-db-influx 8086:8086
kubectl port-forward diadata-clusterdev-db-influx-migration2 8086:8086
kubectl port-forward influxdb-0 8086:8086

# Grafana Dashboard
kubectl port-forward diadata-clusterdev-grafana 3000:3000

# Kafka GUI
kubectl port-forward diadata-clusterdev-db-kafka 8080:8080
```

> https://github.com/prometheus-operator/kube-prometheus/blob/main/docs/access-ui.md

### Endpoints

> The routes are only available after you [forward service's ports](#forward-ports-to-localhost) to your host machine.

* **REST Server**: localhost:8081
* **GraphQL Server**: localhost:1111
* **PostgreSQL Database**: localhost:5432
* **Redis Cache**: localhost:6379
* **InfluxDB Datastore**: localhost:8086
* **Grafana Dashboard**: localhost:3000

## Guides

* [Add an exchange scraper](../wiki/Add-an-exchange-scraper)
* [Add an foreign scraper](../wiki/Add-an-foreign-scraper)
* [Add an liquidity scraper](../wiki/Add-an-liquidity-scraper)

## Structure

### Services

| Category | Service | Description |
|---|---|---|
| Source     | services/blockchainservice    | This will initialize the exchange and blockchain metadata |
| Source     | assetCollectionService        | For decentralized exchange scrapers, this service will prepare the assets metadata |
| Source     | services/pairDiscoveryService | For centralized exchange scrapers, this service will prepare pairs metadata |
| Source     | services/supplyService        | ... |
| Source     | exchange-scrapers/collector   | Exchange Collector |
| Processing | services/filtersBlockService  | Aggregate trades and make quotations |
| Processing | services/tradesBlockService   | Pre-processing trades |
| Delivery   | http/restServer               | RESTful API Server |
| Delivery   | http/graphqlServer            | GraphQL Server |

### Overview

![diagram](https://user-images.githubusercontent.com/3478673/223570541-a19b422b-9e1e-4e5d-8af1-350bc7bc5004.png)