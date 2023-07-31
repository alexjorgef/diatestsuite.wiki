## Cluster Stack

### Data

* Influx
* PostgreSQL
* Redis
* Kafka

### Services

* Filterblock
* Tradesblock

### Scrapers

* Foreign
* Liquidity
* Collector

### Additional

* Grafana
  * Loki
  * Influx

### Development Special

* Ping jobs
* Prepare job (when install does not depend on external image)

---

## Helms being tested (WIP)

* DIA Helm chart: DIA platform
* Influx: Timeseries db
* Grafana: Dashboard for monitoring
* Loki: Logging the services
* [Jaeger Tracing](https://www.jaegertracing.io/): Tracing system for services
* kube-prometheus: Monitoring Minikube cluster