
##Throughput Tests

###Summary
We used the [ouroboros-release](https://github.com/cloudfoundry-incubator/ouroboros-release) to redirect PWS firehose data into a standalone Loggregator deployment (described below). 
There were two clients (`volley` job from `ouroboros-release`) reading from our TrafficController.
The maximum throughput of data between Doppler and TrafficController was **1 Million envelopes per 60 secs** as seen by our Datadog Dashboard.

For more info, refer to [this tracker story](https://www.pivotaltracker.com/story/show/130295181)


###Environment
AWS - PWS

c3.large

###Deployment
Firehose Connection (`ouroboros`) -> 1 Metron -> 1 Doppler -> 1 TrafficController -> 2 Firehose Connections (`volley`)

