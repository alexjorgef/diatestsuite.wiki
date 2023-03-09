## Add your own scraper

Before you begin writing a scraper, please check if the exchange offers integration through WebSockets. If it does, implement the scraper using the WebSocket protocol instead of a RESTful API.

Assuming you want to scrape an exchange data source that provides trade information, create a new file called `MySourceScraper.go` in `pkg/dia/scraper/exchange-scrapers/`. The file should implement the [*APIScraper*](https://github.com/diadata-org/diadata/blob/master/pkg/dia/scraper/exchange-scrapers/APIScraper.go#L81) interface from the *scrapers* package.

Now, let's assume you want to scrape a data source that provides trade information. Create a new file in `pkg/dia/scraper/exchange-scrapers/` and call it `MySourceScraper.go` for instance. In order for us to be able to call your scraper from our system, you should introduce a `type MySourceScraper struct` that implements the `APIScraper` interface from the *scrapers* package:

```go
type APIScraper interface {
	io.Closer
	// ScrapePair returns a PairScraper that continuously scrapes trades for a
	// single pair from this APIScraper
	ScrapePair(pair dia.Pair) (PairScraper, error)
	// FetchAvailablePairs returns a list with all available trade pairs (usually
	// fetched from an exchange's API)
	FetchAvailablePairs() (pairs []dia.Pair, err error)
	// Channel returns a channel that can be used to receive trades
	Channel() chan *dia.Trade
}
```

From the `MySourceScraper` type you derive a `MySourcePairScraper` type which restricts the scraper to a specific pair.

Next, you should write a function with signature  `NewMySourceScraper(exchangeName string) *MySourceScraper` initializing a scraper. We suggest that this function calls a method `func (s *MySourceScraper) mainLoop()`  in a go routine, constantly receiving trade information through the trade channel of `MySourceScraper`  as long as the channel is open. The collection of new trading information inside the `mainLoop()` should be done by an update method with signature `func (s *MySourceScraper) Update()`.

Finally, in order to implement the interface `APIScraper` you should include `ScrapePair` returning a `MySourcePairScraper`  for a specific pair, so our main collection method can iterate over all possible trading pairs.

Also, please take care of proper error handling and cleanup. More precisely, you should include a method `Error()` which returns an error as soon as the scraper's channel closes, and methods `Close()` and `cleanup()` handling the closing/shutting down of channels.

Furthermore, in order for our system to see your scraper, add a reference to it in `Config.go`  in the dia package, and to the switch statement in `APIScraper.go`  in the scrapers package:

```go
func NewAPIScraper(exchange string, key string, secret string) APIScraper {
	switch exchange {
	case dia.MySourceExchange:
		return NewMySourceScraper(key, secret, dia.MySourceExchange)
	}
}
```

## Steps to run a scraper locally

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

To get a better understanding of how to set up a scraper, you can refer to the `KrakenScraper.go` file, as it provides an example of an existing scraper and its overall structure and logic.

---

> Reference: https://docs.diadata.org/contribute/tutorials/exchangescrapers

---

Add exchange at `pkg/dia/Config.go`:

```go
const (
  MySourceExchangeExchange           = "MySourceExchange"
  // ... and all other exchanges
)
```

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

Check the quotations by typing this using `influxdb` CLI:

```
USE dia
SELECT * FROM assetQuotations WHERE time > now() - 4m
```