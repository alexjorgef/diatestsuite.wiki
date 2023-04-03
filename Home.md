# Developing, Testing and Building DIA

A toolkit for building and developing DIA platform

## Requirements

* A system with at least 8GB of RAM;
* A minimum of 20GB of disk space available;
* [Docker](https://www.docker.com) installed on your system.

## Running a Minikube cluster

This will setup a [Minikube](https://github.com/kubernetes/minikube) cluster, running on an `diadata` profile.

> Minikube runs on a virtualization layer on the host, the [docker](https://docs.docker.com/get-docker/) driver is usually the recommended and default option. Therefore should be seen as a requirement, but feel free to modify and use another driver (for supported drivers check [the official documentation](https://minikube.sigs.k8s.io/docs/drivers/)).

Because Minikube runs on a virtualization layer on the host (usually Docker), some of the standard build and development Make targets need to be replaced by Minikube specific targets.

First, [install Minikube](https://github.com/kubernetes/minikube#installation).

Next we will create the Agones Minikube cluster. Run `make minikube-test-cluster` to create the `agones` profile,
and a Kubernetes cluster of the supported version under this profile.

First you need to prepare the environment:

```shell
ln -sfn /home/alex/ProgrammingFiles/ghf/diadata-org--diadata/ "$GOPATH/src/github.com/diadata-org/diadata"
go mod edit -replace github.com/diadata-org/diadata="$GOPATH/src/github.com/diadata-org/diadata"
```

Initialize and warmup the cluster:

```shell
./deployments/init.sh
```

### Creating an oracle

> For advanced usage of minikube commands please check the official handbook [here](https://minikube.sigs.k8s.io/docs/handbook/).

Start the cluster's services and scrapers:

```shell
./deployments/start.sh
```

You can stop and delete the entire cluster with:

> Please make sure you know what you are doing

```shell
minikube delete --profile=dia-vmprofile
```

## Accessing UIs and endpoints

### Grafana

Forward the ports of UIs to your machine:

```shell
kubectl port-forward diadata-clusterdev-grafana 3000:3000
```

After that, you can access Grafana at [http://localhost:3000/](http://localhost:3000/)

### Kafka UI

Forward the ports of UIs to your machine:

```shell
kubectl port-forward diadata-clusterdev-db-kafka 8080:8080
```

After that, you can access AKHQ, the Kafka GUI at [http://localhost:8080/](http://localhost:8080/)

### Kubernetes Dashboard UI

Also, you can start the Kubernetes Dashboard UI:

```shell
minikube dashboard --url=true --port=8083
```

After the dashboard service is ready, you can visit the web interface on your browser:

[http://127.0.0.1:8083/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/](http://127.0.0.1:8083/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/)

## Accessing Data Endpoints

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
kubectl port-forward diadata-clusterdev-db-redis 6379:6379

# InfluxDB Datastore
kubectl port-forward diadata-clusterdev-db-influx 8086:8086
kubectl port-forward diadata-clusterdev-db-influx-migration2 8086:8086
kubectl port-forward influxdb-0 8086:8086
```

The routes available after you forward them to the host machine:

* **PostgreSQL Database**: localhost:5432
* **Redis Cache**: localhost:6379
* **InfluxDB Datastore**: localhost:8086

## Monitoring

For monitoring the cluster resources we install a Prometheus operator that has multiple services with user interfaces, please check the [kube-prometheus documentation](https://github.com/prometheus-operator/kube-prometheus/blob/main/docs/access-ui.md).

## Debug & Troubleshooting

In order to show logs from cluster just type the following command:

```sh
kubectl logs <POD_NAME>
```

To debug InfluxDB writes, just change points in batch to see more frequent writes to influx (`pkg/model/db.go`):

```go
influxMaxPointsInBatch = 10
```

## Guides and tutorials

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

1. Navigate to the root directory of the project.
2. Run the initialization script to set up the local development cluster:

```sh
./deployments/init.sh
```

3. Start the required services by running the start script, which will prepare the Redis, PostgreSQL, and InfluxDB databases:

```sh
./deployments/start.sh
```

4. Set up a deployment for the new exchange scraper by creating a new `deployments/k8s-yaml/exchangescraper-mysource.yaml` file and using the following template:

```yaml
apiVersion: "v1"
kind: Pod
metadata:
  name: "exchangescraper-mysource"
spec:
  containers:
  - name: exchangescraper-mysource
    image: dia-exchangescraper-collector:0.1
    command: ["collector"]
    args: ["-exchange=MySource", "-mode=current", "-pairsfile=true"]
    env:
    - name: USE_ENV
      value: true
    - name: POSTGRES_USER
      value: diadata_psql_user
    - name: POSTGRES_PASSWORD
      value: diadata_psql_pass
    - name: POSTGRES_DB
      value: diadata_psql_db
    - name: POSTGRES_HOST
      value: clusterdev-db-postgres-service.default.svc.cluster.local
    - name: INFLUXURL
      value: http://clusterdev-db-influx-service.default.svc.cluster.local:8086
    - name: INFLUXUSER
      value: diadata_user
    - name: INFLUXPASSWORD
      value: diadata_pw
    - name: REDISURL
      value: clusterdev-db-redis-service.default.svc.cluster.local:6379
    - name: KAFKAURL
      value: clusterdev-db-kafka-service.default.svc.cluster.local:9094
```

5. Deploy the definition you created in the previous step using *kubectl*:

```shell
kubectl create -f "deployments/k8s-yaml/exchangescraper-mysource.yaml"
```

Hooray 🎉 You can check if the scraper is properly running by printing the logs:

```sh
kubectl logs -f exchangescraper-mysource
```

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

### How to add a new foreign scraper

Scrapers are all at: `pkg/dia/scraper/foreign-scrapers/` and interfaces are at `pkg/dia/scraper/foreign-scrapers/Scrapper.go`

```go
type ForeignScrapperer interface {
	UpdateQuotation() error
	GetQuoteChannel() chan *models.ForeignQuotation
}
```

1. Add scraper implementation

Add a `MyExchangeScraper.go` Golang file to `pkg/dia/scraper/foreign-scrapers/` folder and add the next implementations:

```go
func (scraper *MyExchangeScraper) Pool() chan dia.Pool {}
func (scraper *MyExchangeScraper) Done() chan bool {}
```

2. Add a constructor

Add a constructor for the scraper:

```go
func NewMyExchangeScraper(exchange dia.Exchange) *MyExchangeScraper {}
```

3. Add MyExchangeScraper to foreign scraper cmd

At `cmd/foreignscraper/foreign.go` add a additional case on main type switch:

```go
// ...
switch *scraperType {
	// ...
	case "CoinMarketCap":
		log.Println("Foreign Scraper: Start scraping data from CoinMarketCap")
		sc = scrapers.NewCoinMarketCapScraper(ds)
	case "MyExchangeScraper": // <-- add your switch-case base on scraper name
		log.Println("Foreign Scraper: Start scraping data from MyExchangeScraper")
		sc = scrapers.NewMyExchangeScraper(ds)
	default:
		sc = scrapers.NewGenericForeignScraper()
}
// ...
```

### How to add a new liquidity scraper

Scrapers are all at: `pkg/dia/scraper/liquidity-scrapers/` and interfaces are at `pkg/dia/scraper/liquidity-scrapers/ScraperInterface.go`

```go
type LiquidityScraper interface {
	Pool() chan dia.Pool
	Done() chan bool
}
```

1. Add scraper implementation

Add a `MySourceExchange.go` Golang file to `pkg/dia/scraper/liquidity-scrapers/` folder and add the next implementations:

```go
func (scraper *MySourceExchangeScraper) Pool() chan dia.Pool {}
func (scraper *MySourceExchangeScraper) Done() chan bool {}
```

2. Add a constructor

Add a constructor for the scraper:

```go
func NewMySourceExchangeScraper(exchange dia.Exchange) *MySourceExchangeScraper {}
```

## Other useful commands

Clean unused resources on docker:

```shell
docker system prune -af
```