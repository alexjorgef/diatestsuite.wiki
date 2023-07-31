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

### Development Specific

* Ping jobs
* Prepare job (when install does not depend on external image)

### Additional

* Grafana
  * Loki
  * Influx

---

## Helms being tested (WIP)

* DIA Helm chart: DIA platform
* Influx: Timeseries db
* Grafana: Dashboard for monitoring
* Loki: Logging the services
* [Jaeger Tracing](https://www.jaegertracing.io/): Tracing system for services
* kube-prometheus: Monitoring Minikube cluster