```sh
go mod edit -replace github.com/diadata-org/diadata=/mnt/env-context
```



## Liquidity

```sh
go mod tidy -go=1.16 && go mod tidy -go=1.17 && go install && liquidityScraper -exchange=ExchangeName
```

## Foreign

```sh
go mod tidy -go=1.16 && go mod tidy -go=1.17 && go install && foreignscraper -foreignType=ForeignType
```