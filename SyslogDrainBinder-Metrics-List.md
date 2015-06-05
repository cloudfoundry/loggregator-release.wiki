## SyslogDrainBinder Metrics List

| /varz metric name | Metron-shimmed-to-/varz name | Description |
|---|---|---|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.logSenderTotalMessagesRead|Unused (Dropsonde contains a LogSender; SyslogDrainBinder does not use it)|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.memoryStats.lastGCPauseTimeNS|Duration of the last Garbage Collector pause in nanoseconds|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.memoryStats.numBytesAllocated|Instantaneous count of bytes allocated and still in use|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.memoryStats.numBytesAllocatedHeap|Instantaneous count of bytes allocated on the main heap and still in use|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.memoryStats.numBytesAllocatedStack|Instantaneous count of bytes used by the stack allocator|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.memoryStats.numFrees|Lifetime number of memory deallocations|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.memoryStats.numMallocs|Lifetime number of memory allocations|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.numCPUS|Number of CPUs on the machine|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.numGoRoutines|Instantaneous number of active Goroutines in the Doppler process|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.pollCount|Number of times the syslog drain binder has polled the cloud controller for syslog drain bindings|
|None|cf.collector.MetronAgent.forwarder.syslog_drain_binder.totalDrains|Number of syslog drains returned by cloud controller|