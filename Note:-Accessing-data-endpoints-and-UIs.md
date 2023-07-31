## Accessing UIs and data endpoints

### Kubernetes Dashboard

To start the Kubernetes Dashboard, use the following command:

```shell
minikube dashboard --url=true --port=8083
```

Once the dashboard service is ready, you can visit the web interface in your browser.

### Data stores

Forward the ports of the data stores services to localhost:

* PostgreSQL Database: `kubectl port-forward deployment/postgres 5432:5432`
* Redis Cache: `kubectl port-forward deployment/redis 6379:6379`
* InfluxDB Database: `kubectl port-forward deployment/influx 8086:8086`

### Other routes available after forward:

* REST Server: port 8081
* GraphQL: port 1111, and [Web UI](http://localhost:1111/)
* Kafka: port 8080, and [AKHQ Web UI](http://localhost:8080/)
* Grafana: port 3000, and [Web UI](http://localhost:3000/)