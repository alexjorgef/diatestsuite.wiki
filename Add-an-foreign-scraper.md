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

### Add an liquidity scraper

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