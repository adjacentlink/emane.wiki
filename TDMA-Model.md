## <a name='Contents'></a>Contents
* [Features](#Features)
* [Configuration Parameters](#Configuration Parameters)
* [Example XML](#Example XML)
* [Statistics](#Statistics)
* [Statistic Tables](#Statistic Tables)

---
##<a name='Features'></a>Features


---
##<a name='Configuration Parameters'></a>Configuration Parameters
The following configuration parameters are available to tailor layer functionality:
* [enablepromiscuousmode](\#enablepromiscuousmode)
* [flowcontrolenable](\#flowcontrolenable)
* [flowcontroltokens](\#flowcontroltokens)
* [fragmentcheckthreshold](\#fragmentcheckthreshold)
* [fragmenttimeoutthreshold](\#fragmenttimeoutthreshold)
* [neighbormetricdeletetime](\#neighbormetricdeletetime)
* [neighbormetricupdateinterval](\#neighbormetricupdateinterval)
* [pcrcurveuri](\#pcrcurveuri)
* [queue.aggregationenable](\#queue.aggregationenable)
* [queue.aggregationslotthreshold](\#queue.aggregationslotthreshold)
* [queue.depth](\#queue.depth)
* [queue.fragmentationenable](\#queue.fragmentationenable)
* [queue.strictdequeueenable](\#queue.strictdequeueenable)

###<a name='enablepromiscuousmode'></a>**enablepromiscuousmode**
Defines whether promiscuous mode is enabled or not. If promiscuous mode is enabled, all received packets (intended for the given node or not) that pass the probability of reception check are sent upstream to the transport.

*Type:* bool   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   

###<a name='flowcontrolenable'></a>**flowcontrolenable**
Defines whether flow control is enabled. Flow control only works with the virtual transport and the setting must match the setting within the virtual transport configuration.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   

###<a name='flowcontroltokens'></a>**flowcontroltokens**
Defines the maximum number of flow control tokens (packet transmission units) that can be processed from the virtual transport without being refreshed. The number of available tokens at any given time is coordinated with the virtual transport and when the token count reaches zero, no further packets are transmitted causing application socket queues to backup.

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 10   

###<a name='fragmentcheckthreshold'></a>**fragmentcheckthreshold**
Defines the rate in seconds a check is performed to see if any packet fragment reassembly efforts should be abandoned.

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 2   

###<a name='fragmenttimeoutthreshold'></a>**fragmenttimeoutthreshold**
Defines the threshold in seconds to wait for another packet fragment for an existing reassembly effort before abandoning the effort.

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 5   

###<a name='neighbormetricdeletetime'></a>**neighbormetricdeletetime**
Defines the time in seconds of no RF receptions from a given neighbor before it is removed from the neighbor table.

*Type:* float   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1.000000,3660.000000]   
*Default Value(s):* 60.000000   

###<a name='neighbormetricupdateinterval'></a>**neighbormetricupdateinterval**
Defines the neighbor table update interval in seconds.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.100000,60.000000]   
*Default Value(s):* 1.000000   

###<a name='pcrcurveuri'></a>**pcrcurveuri**
Defines the absolute URI of the Packet Completion Rate (PCR) curve file. The PCR curve file contains probability of reception curves as a function of Signal to Interference plus Noise Ratio (SINR).

*Type:* string   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1]   

###<a name='queue.aggregationenable'></a>**queue.aggregationenable**
Defines whether packet aggregation is enabled for transmission. When enabled, multiple packets can be sent in the same transmission when there is additional room within the slot.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* yes   

###<a name='queue.aggregationslotthreshold'></a>**queue.aggregationslotthreshold**
Defines the percentage of a slot that must be filled in order to conclude aggregation when queue.aggregationenable is enabled.

*Type:* double   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,100.000000]   
*Default Value(s):* 90.000000   

###<a name='queue.depth'></a>**queue.depth**
Defines the size of the per service class downstream packet queues (in packets). Each of the 5 queues (control + 4 service classes) will be 'queuedepth' size.

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 256   

###<a name='queue.fragmentationenable'></a>**queue.fragmentationenable**
Defines whether packet fragmentation is enabled. When enabled, a single packet will be fragmented into multiple message components to be sent over multiple transmissions when the slot is too small.  When disabled and the packet matches the traffic class for the transmit slot as defined in the TDMA schedule, the packet will be discarded.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* yes   

###<a name='queue.strictdequeueenable'></a>**queue.strictdequeueenable**
Defines whether packets will be dequeued from a queue other than what has been specified when there are no eligible packets for dequeue in the specified queue. Queues are dequeued highest priority first.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   


---
##<a name='Example XML'></a>Example XML


---
##<a name='Statistics'></a>Available Statistics
The below statistics can be accessed using *emanesh*.

Name|Type|Clearable|Description
:--|:--:|:--:|:--
|avgProcessAPIQueueDepth|double|yes|Average API queue depth for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent.|
|avgProcessAPIQueueWait|double|yes|Average API queue wait for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent in microseconds.|
|avgTimedEventLatency|double|yes||
|avgTimedEventLatencyRatio|double|yes|Average ratio of the delta between the scheduled timer expiration and the actual firing over the requested duration. An average ratio approaching 1 indicates that timer latencies are large in comparison to the requested durations.|
|processedConfiguration|uint64|yes||
|processedDownstreamControl|uint64|yes||
|processedDownstreamPackets|uint64|yes||
|processedEvents|uint64|yes||
|processedTimedEvents|uint64|yes||
|processedUpstreamControl|uint64|yes||
|processedUpstreamPackets|uint64|yes||
|scheduler.scheduleAcceptFull|uint64|yes|Number of full schedules accepted.|
|scheduler.scheduleAcceptUpdate|uint64|yes|Number of update schedules accepted.|
|scheduler.scheduleRejectFrameIndexRange|uint64|yes|Number of schedules rejected due to out of range frame index.|
|scheduler.scheduleRejectSlotIndexRange|uint64|yes|Number of schedules rejected due to out of range slot index.|
|scheduler.scheduleRejectUpdateBeforeFull|uint64|yes|Number of schedules rejected due to an update before full schedule.|

---
##<a name='Statistic Tables'></a>Statistic Tables
The below statistics can be accessed using *emanesh*.

Name|Clearable|Description
:--|:--:|:--
BroadcastByteAcceptTable0|yes|Broadcast bytes accepted
BroadcastByteAcceptTable1|yes|Broadcast bytes accepted
BroadcastByteAcceptTable2|yes|Broadcast bytes accepted
BroadcastByteAcceptTable3|yes|Broadcast bytes accepted
BroadcastByteAcceptTable4|yes|Broadcast bytes accepted
BroadcastByteDropTable0|yes|Broadcast bytes dropped
BroadcastByteDropTable1|yes|Broadcast bytes dropped
BroadcastByteDropTable2|yes|Broadcast bytes dropped
BroadcastByteDropTable3|yes|Broadcast bytes dropped
BroadcastByteDropTable4|yes|Broadcast bytes dropped
EventReceptionTable|yes|Received event counts
NeighborMetricTable|no|Neighbor Metric Table
NeighborStatusTable|no|Neighbor Status Table
QueueFragmentHistogram|no|Shows a per queue histogram of the number of message components required to transmit packets.
QueueStatusTable|no|Shows for each queue the number of packets enqueued, dequeued, dropped due to queue overflow (enqueue), dropped due to too big (dequeue) and which slot classes fragments are being transmitted.
RxSlotStatusTable|no|Shows the number of Rx slot receptions that were valid or missed based on slot timing deadlines
TxSlotStatusTable|no|Shows the number of Tx slot opportunities that were valid or missed based on slot timing deadlines
UnicastByteAcceptTable0|yes|Unicast bytes accepted
UnicastByteAcceptTable1|yes|Unicast bytes accepted
UnicastByteAcceptTable2|yes|Unicast bytes accepted
UnicastByteAcceptTable3|yes|Unicast bytes accepted
UnicastByteAcceptTable4|yes|Unicast bytes accepted
UnicastByteDropTable0|yes|Unicast bytes dropped
UnicastByteDropTable1|yes|Unicast bytes dropped
UnicastByteDropTable2|yes|Unicast bytes dropped
UnicastByteDropTable3|yes|Unicast bytes dropped
UnicastByteDropTable4|yes|Unicast bytes dropped
scheduler.ScheduleInfoTable|no|Shows the current TDMA schedule.
scheduler.StructureInfoTable|no|Shows the current TDMA structure: slot size, slot overhead, number of slots per frame, number of frames per multiframe and transceiver bandwidth.

