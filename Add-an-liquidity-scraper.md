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