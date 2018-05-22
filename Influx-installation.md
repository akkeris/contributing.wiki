Components have been tested with 

influxdb-1.3.5-1.x86_64

on Amazon Linux

change the configuration to enable opentsdb
```
[[opentsdb]]
  enabled = true
```


A little history.

We started out with opentsdb, but hbase, opentsdb, and grafana version differences became unwieldy. Many components had already been written to send data to opentsdb.  Using the opentsdb listener with influx, made the switch-over painless. In the future all components that send data to influx should switch to use native interface.




