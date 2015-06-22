## Metron Metrics List

| /varz metric name | Metron-shimmed-to-/varz name | Description |
|---|---|---|
|cf.collector.MetronAgent.MessageAggregator.counterEventReceived|No change|Lifetime number of CounterEvents aggregated in Metron|
|cf.collector.MetronAgent.MessageAggregator.httpStartReceived|No change|Lifetime number of HTTPStart aggregated in Metron|
|cf.collector.MetronAgent.MessageAggregator.httpStartStopEmitted|No change|Lifetime number of HTTPStartStop events emitted by Metron (created by combining HTTPStart and HTTPStop events)|
|cf.collector.MetronAgent.MessageAggregator.httpStopReceived|No change|Lifetime number of HTTPStop aggregated in Metron|
|cf.collector.MetronAgent.MessageAggregator.httpUnmatchedStartReceived|No change|Lifetime number of HTTPStart events for which no HTTPStop was received|
|cf.collector.MetronAgent.MessageAggregator.httpUnmatchedStopReceived|No change|Lifetime number of HTTPStop events for which no HTTPStart was received|
|cf.collector.MetronAgent.MessageAggregator.uncategorizedEvents|No change|Lifetime number of non-(CounterEvent, HTTPStart, HTTPStop) events processed by aggregator|
|cf.collector.MetronAgent.dropsondeAgentListener.currentBufferCount|No change|Instantaneous number of Dropsonde messages read by UDP socket, but not yet unmarshalled|
|cf.collector.MetronAgent.dropsondeAgentListener.receivedByteCount|No change|Lifetime number of bytes of Dropsonde messages read by UDP socket|
|cf.collector.MetronAgent.dropsondeAgentListener.receivedMessageCount|No change|Lifetime number of Dropsonde messages read by UDP socket|
|cf.collector.MetronAgent.dropsondeMarshaller.containerMetricMarshalled|No change|Lifetime number of ContainerMetric messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.counterEventMarshalled|No change|Lifetime number of CounterEvent messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.errorMarshalled|No change|Lifetime number of Error messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.heartbeatMarshalled|No change|Lifetime number of Heartbeat messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.httpStartMarshalled|No change|Lifetime number of HttpStart messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.httpStartStopMarshalled|No change|Lifetime number of HttpStartStop messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.httpStopMarshalled|No change|Lifetime number of HttpStop messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.logMessageMarshalled|No change|Lifetime number of LogMessage messages marshalled|
|cf.collector.MetronAgent.dropsondeMarshaller.marshalErrors|No change|Lifetime number of errors when marshalling messages|
|cf.collector.MetronAgent.dropsondeMarshaller.valueMetricMarshalled|No change|Lifetime number of ValueMetric messages marshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.containerMetricReceived|No change|Lifetime number of ContainerMetric messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.counterEventReceived|No change|Lifetime number of CounterEvent messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.errorReceived|No change|Lifetime number of Error messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.heartbeatReceived|No change|Lifetime number of Heartbeat messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.httpStartReceived|No change|Lifetime number of HttpStart messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.httpStartStopReceived|No change|Lifetime number of HttpStartStop messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.httpStopReceived|No change|Lifetime number of HttpStop messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.logMessageReceived|No change|Lifetime number of LogMessage messages unmarshalled, broken out by app ID|
|cf.collector.MetronAgent.dropsondeUnmarshaller.logMessageTotal|No change|Lifetime number of LogMessage messages unmarshalled|
|cf.collector.MetronAgent.dropsondeUnmarshaller.unmarshalErrors|No change|Lifetime number of errors when unmarshalling messages|
|cf.collector.MetronAgent.dropsondeUnmarshaller.valueMetricReceived|No change|Lifetime number of ValueMetric messages unmarshalled|
|cf.collector.MetronAgent.legacyAgentListener.currentBufferCount|No change|Instantaneous number of Legacy messages read by UDP socket, but not yet unmarshalled|
|cf.collector.MetronAgent.legacyAgentListener.receivedByteCount|No change|Lifetime number of bytes of Legacy messages read by UDP socket|
|cf.collector.MetronAgent.legacyAgentListener.receivedMessageCount|No change|Lifetime number of Legacy messages read by UDP socket|
|cf.collector.MetronAgent.memoryStats.lastGCPauseTimeNS|No change|Duration of the last Garbage Collector pause in nanoseconds|
|cf.collector.MetronAgent.memoryStats.numBytesAllocated|No change|Instantaneous count of bytes allocated and still in use|
|cf.collector.MetronAgent.memoryStats.numBytesAllocatedHeap|No change|Instantaneous count of bytes allocated on the main heap and still in use|
|cf.collector.MetronAgent.memoryStats.numBytesAllocatedStack|No change|Instantaneous count of bytes used by the stack allocator|
|cf.collector.MetronAgent.memoryStats.numFrees|No change|Lifetime number of memory deallocations|
|cf.collector.MetronAgent.memoryStats.numMallocs|No change|Lifetime number of memory allocations|
|cf.collector.MetronAgent.numCpus|No change|Number of CPUs on the machine|
|cf.collector.MetronAgent.numGoRoutines|No change|Instantaneous number of active Goroutines in the Doppler process|