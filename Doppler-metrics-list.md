## Doppler metrics list
| /varz metric name | Metron-shimmed-to-/varz name | Description |
|---|---|---|
|cf.collector.DopplerServer.dropsondeListener.currentBufferCount||"Instantaneous number of messages read by UDP socket| but not yet unmarshalled"|
|cf.collector.DopplerServer.dropsondeListener.receivedByteCount|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeListener.receivedByteCount|Lifetime number of bytes read by UDP socket|
|cf.collector.DopplerServer.dropsondeListener.receivedMessageCount|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeListener.receivedMessageCount|Lifetime number of messages read by UDP socket|
|cf.collector.DopplerServer.dropsondeUnmarshaller.containerMetricReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.containerMetricReceived|Lifetime number of ContainerMetric messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.counterEventReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.counterEventReceived|Lifetime number of CounterEvent messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.errorReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.errorReceived|Lifetime number of Error messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.heartbeatReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.heartbeatReceived|Lifetime number of Heartbeat messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.httpStartReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.httpStartReceived|Lifetime number of HttpStart messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.httpStartStopReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.httpStartStopReceived|Lifetime number of HttpStartStop messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.httpStopReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.httpStopReceived|Lifetime number of HttpStop messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.logMessageReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.logMessageReceived|**Deprecated** "Lifetime number of LogMessage messages unmarshalled, broken out by app ID"|
|cf.collector.DopplerServer.dropsondeUnmarshaller.logMessageTotal|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.logMessageTotal|Lifetime number of LogMessage messages unmarshalled|
|cf.collector.DopplerServer.dropsondeUnmarshaller.unmarshalErrors|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.unmarshalErrors|Lifetime number of errors when unmarshalling messages|
|cf.collector.DopplerServer.dropsondeUnmarshaller.valueMetricReceived|cf.collector.MetronAgent.forwarder.DopplerServer.dropsondeUnmarshaller.valueMetricReceived|Lifetime number of ValueMetric messages unmarshalled|
|cf.collector.DopplerServer.httpServer.numberOfMessagesDroppedInParseEnvelopes||Unused in recent history (all graphs show solid 0)|
|cf.collector.DopplerServer.httpServer.numberOfMessagesUnmarshalErrorsInParseEnvelopes||Unused in recent history (all graphs show solid 0)|
|cf.collector.DopplerServer.httpServer.numberOfMessagesUnmarshalledInParseEnvelopes||Unused in recent history (all graphs show solid 0)|
|cf.collector.DopplerServer.httpServer.receivedMessages|cf.collector.MetronAgent.forwarder.DopplerServer.httpServer.receivedMessages|Number of messages received by Doppler's internal MessageRouter|
|cf.collector.DopplerServer.memoryStats.lastGCPauseTimeNS|cf.collector.MetronAgent.forwarder.DopplerServer.memoryStats.lastGCPauseTimeNS|Duration of the last Garbage Collector pause in nanoseconds|
|cf.collector.DopplerServer.memoryStats.numBytesAllocated|cf.collector.MetronAgent.forwarder.DopplerServer.memoryStats.numBytesAllocated|Instantaneous count of bytes allocated and still in use|
|cf.collector.DopplerServer.memoryStats.numBytesAllocatedHeap|cf.collector.MetronAgent.forwarder.DopplerServer.memoryStats.numBytesAllocatedHeap|Instantaneous count of bytes allocated on the main heap and still in use|
|cf.collector.DopplerServer.memoryStats.numBytesAllocatedStack|cf.collector.MetronAgent.forwarder.DopplerServer.memoryStats.numBytesAllocatedStack|Instantaneous count of bytes used by the stack allocator|
|cf.collector.DopplerServer.memoryStats.numFrees|cf.collector.MetronAgent.forwarder.DopplerServer.memoryStats.numFrees|Lifetime number of memory deallocations|
|cf.collector.DopplerServer.memoryStats.numMallocs|cf.collector.MetronAgent.forwarder.DopplerServer.memoryStats.numMallocs|Lifetime number of memory allocations||
|cf.collector.DopplerServer.messageRouter.numberOfDumpSinks|cf.collector.MetronAgent.forwarder.DopplerServer.messageRouter.numberOfDumpSinks|Instantaneous number of dump sinks known to the SinkManager||
|cf.collector.DopplerServer.messageRouter.numberOfFirehoseSinks|cf.collector.MetronAgent.forwarder.DopplerServer.messageRouter.numberOfFirehoseSinks|Instantaneous number of firehose sinks known to the SinkManager||
|cf.collector.DopplerServer.messageRouter.numberOfSyslogDrainErrors||**Deprecated** Lifetime number of errors writing to a syslogd drain per app ID and drain URL|
|cf.collector.DopplerServer.messageRouter.numberOfSyslogSinks|cf.collector.MetronAgent.forwarder.DopplerServer.messageRouter.numberOfSyslogSinks|Instantaneous number of syslog sinks known to the SinkManager|
|cf.collector.DopplerServer.messageRouter.numberOfWebsocketSinks|cf.collector.MetronAgent.forwarder.DopplerServer.messageRouter.numberOfWebsocketSinks|Instantaneous number of websocket sinks known to the SinkManager|
|cf.collector.DopplerServer.messageRouter.totalDroppedMessages|cf.collector.MetronAgent.forwarder.DopplerServer.messageRouter.totalDroppedMessages|"Lifetime number of messages dropped inside Doppler for various reasons (downstream consumer can't keep up, internal object wasn't ready for message, etc.)"|
|cf.collector.DopplerServer.numCpus|cf.collector.MetronAgent.forwarder.DopplerServer.numCPUS|Number of CPUs on the machine|
|cf.collector.DopplerServer.numGoRoutines|cf.collector.MetronAgent.forwarder.DopplerServer.numGoRoutines|Instantaneous number of active Goroutines in the Doppler process|
|cf.collector.DopplerServer.signatureVerifier.invalidSignatureErrors|cf.collector.MetronAgent.forwarder.DopplerServer.signatureVerifier.invalidSignatureErrors|Lifetime number of messages received with an invalid signature|
|cf.collector.DopplerServer.signatureVerifier.missingSignatureErrors|cf.collector.MetronAgent.forwarder.DopplerServer.signatureVerifier.missingSignatureErrors|Lifetime number of messages received that are too small to contain a signature|
|cf.collector.DopplerServer.signatureVerifier.validSignatures|cf.collector.MetronAgent.forwarder.DopplerServer.signatureVerifier.validSignatures|Lifetime number of messages received with valid signatures|
||cf.collector.MetronAgent.forwarder.DopplerServer.logSenderTotalMessagesRead|Unused (Dropsonde contains a LogSender; Doppler does not use it)|