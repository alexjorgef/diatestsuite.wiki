go mod edit -replace github.com/diadata-org/diadata=/mnt/env-context

CEX

collector -exchange=NewExchangeName -mode=current -pairsfile=true
pairDiscoveryService -exchange=NewExchangeName -mode=verification

DEX

collector -exchange=NewExchangeName -mode=current -pairsfile=true