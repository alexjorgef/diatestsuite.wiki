To debug InfluxDB writes, just change points in batch to see more frequent writes to influx (`pkg/model/db.go`):

```go
influxMaxPointsInBatch = 10
```