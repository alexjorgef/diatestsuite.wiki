> Reference: https://docs.diadata.org/contribute/tutorials/exchangescrapers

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