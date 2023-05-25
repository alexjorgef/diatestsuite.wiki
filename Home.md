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

## How to add a new exchange scraper

### Add your scraper

> Before you begin writing a scraper, please check if the exchange offers integration through WebSockets. If it does, implement the scraper using the WebSocket protocol instead of a RESTful API.

To scrape data from an exchange data source, called "**MySource**" for instance, follow these steps:

1. Create a new file in the directory `pkg/dia/scraper/exchange-scrapers/` with the filename `MySourceScraper.go`.
2. To allow the platform to call your scraper, implement a scraper that conforms to the [APIScraper](https://github.com/diadata-org/diadata/blob/master/pkg/dia/scraper/exchange-scrapers/APIScraper.go#L81) interface from the *scrapers* package:

```go
type APIScraper interface {
	io.Closer
	ScrapePair(pair dia.Pair) (PairScraper, error)
	FetchAvailablePairs() (pairs []dia.Pair, err error)
	Channel() chan *dia.Trade
}
```

Start building your scraper by writing a function with the signature `NewMySourceScraper(exchangeName string) *MySourceScraper`. We suggest that this function calls a `mainLoop()` method in a go routine, constantly receiving trade information through the trade channel of *MySourceScraper* as long as the channel is open.

In order to implement the interface, it is necessary to include the `ScrapePair` method, which returns a *MySourcePairScraper* for a specific pair, so our main collection method can iterate over all possible trading pairs. Note that *MySourcePairScraper* should respect and implement the [`PairScraper`](https://github.com/diadata-org/diadata/blob/master/pkg/dia/scraper/exchange-scrapers/APIScraper.go#L103) interface

Also, to ensure proper error handling and cleanup, it is recommended to include a method `Error()`, which returns an error as soon as the scraper's channel closes. Additionally, `Close()` and `cleanup()` methods should be included to handle the closing and shutting down of channels.

> For a better understanding of how to set up a scraper, you can refer to the [`CoinBaseScraper.go`](https://github.com/diadata-org/diadata/blob/master/pkg/dia/scraper/exchange-scrapers/CoinBaseScraper.go) file, as it provides an example of an existing exchange scraper and its overall structure and logic.

3. To make the scraper visible to the system, add a reference to it in `Config.go` in the *dia* package:

```go
const (
  MySourceExchange = "MySource"
)
```

4. Add a case for your scraper in the switch statement in the `pkg/dia/scraper/exchange-scrapers/APIScraper.go` file:

```go
func NewAPIScraper(exchange string, key string, secret string) APIScraper {
	switch exchange {
	case dia.MySourceExchange:
		return NewMySourceScraper(key, secret, dia.MySourceExchange)
	}
}
```

5. Finally, add exchange's pairs to `config/MySourceExchange.json` config:

```json
{
  "Coins": [
    {
      "Exchange": "MySource",
      "ForeignName": "QUICK-USD",
      "Ignore": false,
      "Symbol": "QUICK"
    }
  ]
}
```

### Steps to run the scraper locally

1. Modify the `build/Dockerfile-genericCollector` and `build/Dockerfile-pairDiscoveryService` files and add the following two lines before the `RUN go mod tidy` step:

```dockerfile
COPY . /diadata
RUN go mod edit -replace github.com/diadata-org/diadata=/diadata
```

2. Build the necessary service containers by running the following commands:

```shell
minikube image build -t diadata.pairdiscoveryservice:latest -f build/Dockerfile-pairDiscoveryService .
minikube image build -t diadata.exchangescrapercollector:latest -f build/Dockerfile-genericCollector .
```

3. Create a manifest for the new exchange scraper by creating a new `mysource.yaml` file. You can refer to existing files for guidance or use the following template:

```yaml
apiVersion: "v1"
kind: Pod
metadata:
  name: "exchangescraper-mysource"
spec:
  containers:
  - name: exchangescraper-mysource
    image: diadata.exchangescrapercollector:latest
    imagePullPolicy: Never
    command: ["collector"]
    args: ["-exchange=MySource", "-mode=current", "-pairsfile=true"]
    env:
    - name: USE_ENV
      value: "true"
    - name: POSTGRES_USER
      value: "postgres"
    - name: POSTGRES_PASSWORD
      value: "password"
    - name: POSTGRES_DB
      value: "postgres"
    - name: POSTGRES_HOST
      value: "postgres.default.svc.cluster.local"
    - name: INFLUXURL
      value: "http://influx.default.svc.cluster.local:8086"
    - name: INFLUXUSER
      value: "test"
    - name: INFLUXPASSWORD
      value: "testtest"
    - name: REDISURL
      value: "redis.default.svc.cluster.local:6379"
    - name: KAFKAURL
      value: "kafka.default.svc.cluster.local:9094"
  initContainers:
  - name: pairdiscovery-mysource
    image: diadata.pairdiscoveryservice:latest
    imagePullPolicy: Never
    command: ["pairDiscoveryService"]
    args: ["-exchange=MySource", "-mode=verification"]
    env:
    - name: USE_ENV
      value: "true"
    - name: POSTGRES_USER
      value: "postgres"
    - name: POSTGRES_PASSWORD
      value: "password"
    - name: POSTGRES_DB
      value: "postgres"
    - name: POSTGRES_HOST
      value: "postgres.default.svc.cluster.local"
    - name: INFLUXURL
      value: "http://influx.default.svc.cluster.local:8086"
    - name: INFLUXUSER
      value: "test"
    - name: INFLUXPASSWORD
      value: "testtest"
    - name: REDISURL
      value: "redis.default.svc.cluster.local:6379"
    - name: KAFKAURL
      value: "kafka.default.svc.cluster.local:9094"
```

4. Before running the manifest, you should create a new entry on database for the new exchange:

```shell
kubectl exec -it deployment/postgres -- psql -U postgres -c "INSERT INTO exchange (exchange_id, "name", centralized, bridge, contract, blockchain, rest_api, ws_api, pairs_api, watchdog_delay, scraper_active) VALUES(gen_random_uuid(), 'MySource', true, false, '', '', '', 'wss://mysource.com', 'https://mysource.com', 300, true);"
```

5. Deploy the manifest you created in the previous step using _kubectl_ command:

```shell
kubectl create -f mysource.yaml
```

Hooray 🎉 By this moment your scraper should be running

## Accessing UIs and data endpoints

### Kubernetes Dashboard

Also, you can start the Kubernetes Dashboard with the following command:

```shell
minikube dashboard --url=true --port=8083
```

After the dashboard service is ready, you can visit the web interface on your browser.

### Data stores

Forward data stores service's ports to localhost:

* PostgreSQL Database: `kubectl port-forward deployment/postgres 5432:5432`
* Redis Cache: `kubectl port-forward deployment/redis 6379:6379`
* InfluxDB Database: `kubectl port-forward deployment/influx 8086:8086`

## Other useful commands

To stop the cluster:

```shell
minikube stop
```

Also, the command for deleting the node's cluster:

```shell
minikube delete
```