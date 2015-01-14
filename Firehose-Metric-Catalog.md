## Generic attributes in Firehose logs and metrics

* origin
  * The CF component name that is the source of the message
* timestamp
  * `timestamp` is UNIX timestamp (in nanoseconds)
* eventType
  * [Heartbeat](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#heartbeat)
  * [HttpStartStop](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#httpstartstop)
  * [LogMessage](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#logmessage)
  * [ValueMetric](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#valuemetric)
    * Name
    * Value
    * Unit - Please see http://metrics20.org/spec/#units for ideas; SI units/prefixes are recommended where applicable. Should be consistent for the life of the metric (consumers are expected to report, but not interpret, prefixes).
  * [CounterEvent](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#counterevent)
  * [Error](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#error)

### Heartbeat
The [`Heartbeat`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#heartbeat) is an event type that is emitted by all the CF components.

Example, 

    origin:"dea_logging_agent" eventType:Heartbeat timestamp:1421273192890544618 heartbeat:<sentCount:112925 receivedCount:112925 errorCount:0 controlMessageIdentifier:<low:4991438399231256788 high:16707522625202356844 > >

***

Below are details of the various logs and metrics emitted by CF components.

## DEA Logging Agent

origin:"dea_logging_agent"

The event types emitted from DLA; [`LogMessage`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#logmessage), [`ValueMetric`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#valuemetric), and [`Heartbeat`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#heartbeat)

### LogMessage
Application log messages in the firehose output are represented by this event type and emitted by the DLA.

* message
  * Bytes of the log message. (Note that it is not required to be a single line.)
* message_type
  * OUT or ERR
* timestamp
  * UNIX timestamp (in nanoseconds) when the log was written.
* app_id
  * Application that emitted the message (or to which the application is related)
* source_type
  * Source of the message. For Cloud Foundry, this can be "APP", "RTR", "DEA", "STG", etc.
* source_instance
  * Index of the app instance that emitted the message

Example, 

    origin:"dea_logging_agent" eventType:LogMessage timestamp:1421261513452820416 logMessage:<message:"Tick: 1421261513" message_type:OUT timestamp:1421261513452816866 app_id:"37c4eb88-3651-47fc-9345-11e806691079" source_type:"App" source_instance:"0" >

### ValueMetric
* name: numCPUS, value: \<DATA\>, unit: count
* name: numGoRoutines, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocatedHeap, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocatedStack, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocated, value: \<DATA\>, unit: count
* name: memoryStats.numMallocs, value: \<DATA\>, unit: count
* name: memoryStats.numFrees, value: \<DATA\>, unit: count
* name: memoryStats.lastGCPauseTimeNS, value: \<DATA\>, unit: count

Example,

    origin:"dea_logging_agent" eventType:ValueMetric timestamp:1421261513888659496 valueMetric:<name:"numCPUS" value:4 unit:"count" >

## Router
origin:"router__0"

There are three event types being emitted from Router; [`HttpStartStop`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#httpstartstop), [`ValueMetric`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#valuemetric), and [`Heartbeat`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#heartbeat)

### HttpStartStop

Example,

    origin:"router__0" eventType:HttpStartStop httpStartStop:<startTimestamp:1421274886594855354 stopTimestamp:1421274886661255632 requestId:<low:15298233403959584479 high:18386437995318633290 > peerType:Client method:GET uri:"dora.10.244.0.34.xip.io/" remoteAddress:"10.10.10.10:33333" userAgent:"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.95 Safari/537.36" statusCode:200 contentLength:13 parentRequestId:<low:10540458753683207332 high:17324962342002123603 > applicationId:<low:17673659217304340197 high:13084779808225212317 > instanceId:"78682046c6394e9480e0748ff9dbd8455e7a65a39ca34ca896910dda139b8ba0" >


    origin:"router__0" eventType:HttpStartStop httpStartStop:<startTimestamp:1421274886594669993 stopTimestamp:1421274886662321229 requestId:<low:10540458753683207332 high:17324962342002123603 > peerType:Server method:GET uri:"dora.10.244.0.34.xip.io/" remoteAddress:"10.10.10.10:33333" userAgent:"Mozilla/5.0 (Macintosh;


### ValueMetric
The different types of value metric data emitted from the Router are below:
* name: numCPUS, value: \<DATA\>, unit: count
* name: numGoRoutines, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocatedHeap, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocatedStack, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocated, value: \<DATA\>, unit: count
* name: memoryStats.numMallocs, value: \<DATA\>, unit: count
* name: memoryStats.numFrees, value: \<DATA\>, unit: count
* name: memoryStats.lastGCPauseTimeNS, value: \<DATA\>, unit: count

Example,

    origin:"router__0" eventType:ValueMetric timestamp:1421261516242485703 valueMetric:<name:"numCPUS" value:4 unit:"count" >

## Loggregator TrafficController

origin:"LoggregatorTrafficController"
 
There are two event types being emitted from LTC; [`ValueMetric`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#valuemetric) and [`Heartbeat`](https://github.com/cloudfoundry/dropsonde-protocol/tree/master/events#heartbeat)

### ValueMetric

The different types of value metric data emitted from the LTC are below:
* name: numCPUS, value: \<DATA\>, unit: count
* name: numGoRoutines, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocatedHeap, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocatedStack, value: \<DATA\>, unit: count
* name: memoryStats.numBytesAllocated, value: \<DATA\>, unit: count
* name: memoryStats.numMallocs, value: \<DATA\>, unit: count
* name: memoryStats.numFrees, value: \<DATA\>, unit: count
* name: memoryStats.lastGCPauseTimeNS, value: \<DATA\>, unit: count

Example,

    origin:"LoggregatorTrafficController" eventType:ValueMetric timestamp:1421261503093398906 valueMetric:<name:"memoryStats.numBytesAllocated" value:5.854384e+06 unit:"count" >
