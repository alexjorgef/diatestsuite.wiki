```sh
go mod edit -replace github.com/diadata-org/diadata=/mnt/env-context
```

CEX

```sh
collector -exchange=NewExchangeName -mode=current -pairsfile=true
pairDiscoveryService -exchange=ExchangeName -mode=verification
```

DEX

```sh
collector -exchange=NewExchangeName -mode=current -pairsfile=true
```