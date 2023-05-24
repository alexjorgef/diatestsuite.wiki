# Developing, Testing, and Building the DIA platform with Minikube

## Preparing a local cluster

> Minikube runs on a virtualization layer on the host, the [docker](https://minikube.sigs.k8s.io/docs/drivers/docker/) driver is usually the recommended and default option, therefore should be seen as a requirement. For other supported drivers check [the Minikube's official documentation](https://minikube.sigs.k8s.io/docs/drivers/). Also, check [Minikube's handbook](https://minikube.sigs.k8s.io/docs/handbook/) for advanced usage of commands.

* First, [install Minikube](https://github.com/kubernetes/minikube#installation).

* Next, we will start the development environment by starting a Minikube's node:

```shell
minikube start
```

* With the DIA's repository cloned, and at the root directory of the project, build the necessary containers:

```shell
minikube image build -t us.icr.io/dia-registry/devops/build:latest -f build/build/Dockerfile-DiadataBuild .
minikube image build -t us.icr.io/dia-registry/devops/build-117:latest -f build/build/Dockerfile-DiadataBuild-117 .
minikube image build -t diadata.filtersblockservice:latest -f build/Dockerfile-filtersBlockService .
minikube image build -t diadata.tradesblockservice:latest -f build/Dockerfile-tradesBlockService .
minikube image build -t diadata.pairdiscoveryservice:latest -f build/Dockerfile-pairDiscoveryService .
minikube image build -t diadata.exchangescrapercollector:latest -f build/Dockerfile-genericCollector .
```

* Run the initialization script to set up the necessary services (the Redis cache, the Kafka streams, and the PostgreSQL and InfluxDB databases):

```shell
kubectl create -f deployments/k8s-yaml/influx.yaml
kubectl create -f deployments/k8s-yaml/redis.yaml
kubectl create -f deployments/k8s-yaml/postgres.yaml
kubectl create -f deployments/k8s-yaml/kafka.yaml
kubectl create -f deployments/k8s-yaml/tradesblockservice.yaml
kubectl create -f deployments/k8s-yaml/filtersblockservice.yaml
```

## Guides and tutorials

Now that you have the local cluster running, you are ready to start.

### How to add a new exchange scraper

#### Add your scraper

Before you begin writing a scraper, please check if the exchange offers integration through WebSockets. If it does, implement the scraper using the WebSocket protocol instead of a RESTful API.

To scrape data from an exchange data source, called "**MySource**" for instance, the first step is to create a new file in the directory `pkg/dia/scraper/exchange-scrapers/` with the filename `MySourceScraper.go`.

Next, to allow us to call your scraper from our system, you should introduce a struct that implements the [APIScraper](https://github.com/diadata-org/diadata/blob/master/pkg/dia/scraper/exchange-scrapers/APIScraper.go#L81) interface from the *scrapers* package:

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

Finally, in order to make the scraper visible to our system, it is necessary to add a reference to it in `Config.go` in the *dia* package:

```go
const (
  MySourceExchange = "MySource"
)
```

And to the switch statement in `APIScraper.go` file:

```go
func NewAPIScraper(exchange string, key string, secret string) APIScraper {
	switch exchange {
	case dia.MySourceExchange:
		return NewMySourceScraper(key, secret, dia.MySourceExchange)
	}
}
```

> For a better understanding of how to set up a scraper, you can refer to the [`KrakenScraper.go`](https://github.com/diadata-org/diadata/blob/master/pkg/dia/scraper/exchange-scrapers/KrakenScraper.go) file, as it provides an example of an existing exchange scraper and its overall structure and logic.

#### Steps to run the scraper locally

* Set up a manifest for the new exchange scraper by creating a new `deployments/k8s-yaml/<YOUR_SCRAPER>.yaml` file. You can use the following template:

```yaml
apiVersion: "v1"
kind: Pod
metadata:
  name: "exchangescraper-coinbase"
spec:
  containers:
  - name: exchangescraper-coinbase
    image: diadata.exchangescrapercollector:latest
    imagePullPolicy: Never
    command: ["collector"]
    args: ["-exchange=CoinBase", "-mode=current", "-pairsfile=true"]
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
  - name: pairdiscovery-coinbase
    image: diadata.pairdiscoveryservice:latest
    imagePullPolicy: Never
    command: ["pairDiscoveryService"]
    args: ["-exchange=CoinBase", "-mode=verification"]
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

* Deploy the definition you created in the previous step using *kubectl*:

```shell
kubectl create -f "deployments/k8s-yaml/<YOUR_SCRAPER>.yaml"
```

Hooray 🎉 By this moment your scraper should be running

---

Add JSON object at `config/exchanges/exchanges.json`:

```json
{
  "Exchanges": [
    {
      "Name": "MySourceExchange",
      "Centralized": true,
      "Bridge": false,
      "Contract": "",
      "Blockchain": {
        "Name": ""
      },
      "RestAPI": "",
      "WsAPI": "",
      "pairsAPI": "",
      "WatchdogDelay": 1200
    }
    // ... and all other exchanges
  ]
}
```

Add pairs to `config/MySourceExchange.json` config:

```json
{
  "Coins": [
    {
      "Exchange": "MySourceExchange",
      "ForeignName": "QUICK-USD",
      "Ignore": false,
      "Symbol": "QUICK"
    }
    // ... and all other pairs
  ]
}
```

And Git verified coin tokens to `config/gitcoinverified/MySourceExchange.json` config:

```json
{
  "Tokens": [
    {
      "Symbol": "WBTC",
      "Exchange": "MySourceExchange",
      "Blockchain": "Ethereum",
      "Address": "0x2260FAC5E5542a773Aa44fBCfeDf7C193bc2C599"
    }
    // ... and all other pairs
  ]
}
```

Now just add a [**Go**](go.md) file to implement the scraper class at `pkg/dia/scraper/exchange-scrapers/MySourceExchangeScraper.go` with this template:

```go
type APIScraper interface {
	io.Closer
	// ScrapePair returns a PairScraper that continuously scrapes trades for a
	// single pair from this APIScraper
	ScrapePair(pair dia.Pair) (PairScraper, error) // only for centralized exchanges
	// FetchAvailablePairs returns a list with all available trade pairs (usually
	// fetched from an exchange's API)
	FetchAvailablePairs() (pairs []dia.Pair, err error)
	// Channel returns a channel that can be used to receive trades
	Channel() chan *dia.Trade
  // TODO
  FillSymbolData(symbol string) (asset dia.Asset, err error)
  // TODO
  NormalizePair(pair dia.ExchangePair) (dia.ExchangePair, error)
}
type PairScraper interface {
	io.Closer
	// Error returns an error when the channel Channel() is closed
	// and nil otherwise
	Error() error
	// Pair returns the pair this scraper is subscribed to
	Pair() dia.ExchangePair
}
```

Furthermore, in order for our system to see your scraper, add a reference to it in Config.go in the dia package, and to the switch statement in `pkg/dia/scraper/exchange-scrapers/APIScraper.go` in the scrapers package:

```go
func NewAPIScraper(exchange string, key string, secret string) APIScraper {
	switch exchange {
	case dia.MySourceExchange:
		return NewMySourceScraper(key, secret, dia.MySourceExchange)
	}
}
```

Other common methods (totally optional):

```go
//  ExchangeScraper
func (s *ExchangeScraper) mainLoop() {}
  -> func (s *ExchangeScraper) cleanup() {}
func (s *ExchangeScraper) ping() {}
func (s *ExchangeScraper) subscribe(pair dia.ExchangePair) error {}
func (s *ExchangeScraper) unsubscribe(pair dia.ExchangePair) error {}
func (s *ExchangeScraper) isClosed() bool {}
func (s *ExchangeScraper) close() {}
func (s *ExchangeScraper) error() error {}
func (s *ExchangeScraper) setError(err error) {}
```

## Accessing UIs and data endpoints

### Kubernetes Dashboard

Also, you can start the Kubernetes Dashboard with the following command:

```shell
minikube dashboard --url=true --port=8083
```

After the dashboard service is ready, you can visit the web interface on your browser.

### Delivery services

Forward data delivery service's ports to localhost:

```shell
# REST Server
kubectl port-forward diadata-clusterdev-http-restserver 8081:8081

# GraphQL Server
kubectl port-forward diadata-clusterdev-http-graphqlserver 1111:1111
```

The routes available after you forward them to the host machine:

* **REST Server**: localhost:8081
* **GraphQL**:
  * **Server**: localhost:1111
  * **Web UI**: [http://localhost:1111/](http://localhost:1111/)

### Data stores

Forward data stores:

```shell
# PostgreSQL Database
kubectl port-forward diadata-clusterdev-db-postgres 5432:5432

# Redis Cache
kubectl port-forward deployment/redis 6379:6379

# InfluxDB Datastore
kubectl port-forward diadata-influx 8086:8086
kubectl port-forward diadata-clusterdev-db-influx-migration2 8086:8086
kubectl port-forward influxdb-0 8086:8086
```

The routes available after you forward them to the host machine:

* **PostgreSQL Database**: localhost:5432
* **Redis Cache**: localhost:6379
* **InfluxDB Datastore**: localhost:8086

## Other useful commands

You can stop and delete the cluster with these two scripts:

```shell
./scripts/minikubeStop.sh
./scripts/minikubeDelete.sh
```

Clean unused resources on docker:

```shell
docker system prune -af
```