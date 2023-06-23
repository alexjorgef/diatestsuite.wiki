```sh
go mod edit -replace github.com/diadata-org/diadata=/mnt/env-context
```

CEX

```sh
pairDiscoveryService -exchange=ExchangeName -mode=verification
collector -exchange=ExchangeName -mode=current -pairsfile=true
```

DEX

```sh
collector -exchange=ExchangeName -mode=current -pairsfile=true
```