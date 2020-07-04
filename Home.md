# Introduction
Ferris-cli is a python library that simplifies and standardises interactions with the Ferris.ai platform. 

It's main goals are
* Simplified access to infrastructure supported capabilities such as logging and metrics capture
* Transparent set up of infrastructure components required by platform applications
* Mediation across different implementations of the platform cluster.

# Dependencies

* Consul : For configuration Storage
* Kafka Cluster: For logging and event transport
* Graphyte: For metrics storage

# Installation
Ferris-cli can be installed using pip

```shell
pip install ferris-cli
```


# Set Up
The Ferris/cli lib utilises Consul for configuration management. Prior to using the platform the following key is required to be set up in the Consul Host.

Please set up the following key and values in your consul host.

```
{"KAFKA_BOOTSTRAP_SERVER": "broker",
"KAFKA_PORT": "29092",
"GRAPHYTE_SERVER": "graphite",
}
```

Before starting the application set the environ variables
* CONSUL_HOST
* CONSUL_PORT

# How Set Up works
The Ferris-Cli retrieves the configuration of the cluster environment from Consul. Therefore on launching the application the ferris-cli retrieves the Key in Consul 'ferris.cluster.environment' to retrieve the cluster settings.

# Configuration API
When a configuration key is retrieved the Ferris-Cli picks up the configuration from Consul. The consul library is deployed by the Ferris-Cli when it is installed.

# Logging API
Logging is by default sent to the 'pylog' Kafka topic. The cli also enforces JSON logging. The logs are separately (not by the CLI) also loaded into HDFS/Hive in most environments. 

# Metrics API
The metrics that are sent through the CLI are stored within the Ferris Platform Graphite Server. The metrics are stored under the 'ai.ferris' path on Graphyte. From here they may be retrieved for dash-boarding using the standard Graphyte APIs.

# CloudEvents API
The CLoudEvents API send CloudEvents to the 'ferris.cloudevents' topic of the platform's Kafka cluster.

# Sample Code of Provided APIs

```python
from ferris_cli.ferris_cli import MetricMessage
from ferris_cli.ferris_cli import MetricsAPI
from ferris_cli.ferris_cli import ApplicationConfigurator
from ferris_cli.ferris_cli import CloudEventsAPI

from datetime import datetime
from cloudevents.sdk.event import v03
import json
import uuid


# Get a config from consul
configs = ApplicationConfigurator().get('ferris.apps.dataloader.minio-adapter')
print(configs)

# Set up logging
logger = logging.getLogger('kafka_logging')
kh = FerrisKafkaLoggingHandler("pylog")
kh.setLevel(logging.INFO)
self.logger.addHandler(kh
logger.info('my log message')

# Create and send a MetricMessage
mm = MetricMessage('some_metric',28)
print(mm.toJSON())
mapi = MetricsAPI().send(mm)

# CloudEvents API

event = (
    v03.Event()
    .SetContentType("application/json")
    .SetData('{"name":"john"}')
    .SetEventID(uuid.uuid1().hex)
    .SetSource("from-galaxy-far-far-away")
    .SetEventTime("tomorrow")
    .SetEventType("cloudevent.greet.you")
)

print(json.dumps(event.Properties()))
print (event.Properties()['source'])
CloudEventsAPI().send(event)

```




 




