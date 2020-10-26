# Metrics Data Retrieval

The following code shows how metrics can be stored on the Data Platform.

```python
from ferris_cli.ferris_cli import MetricMessage
from ferris_cli.ferris_cli import MetricsAPI


# Create and send a MetricMessage
mm = MetricMessage('some_metric',28)
print(mm.toJSON())
mapi = MetricsAPI().send(mm)
```

Each metric message is sent to Kafka and consists of the following attributes
* metric_key: A identifier for the specific namespace represented in a dotted like 'dataplatfrom.data.hive.curatedzone.record_counts.crm'
* metric_value: The metric value is an integer value. 
* update_time : The update timestamp is injected by the ferris cli library. 