## <a name='Contents'></a>Contents
* [Features](#Features)
* [Packet Completion Rate](#Packet Completion Rate)
* [Configuration Parameters](#Configuration Parameters)
* [Example XML](#Example XML)
* [Statistics](#Statistics)
* [Statistic Tables](#Statistic Tables)

---
##<a name='Features'></a>Features
The IEEE 802.11abg radio model provides the following set of features:

1. Supports flow control.

2. Supports the following waveform modes and data rates with the appropriate timing:
  1. 802.11b (DSS rates: 1, 2, 5.5 and 11 Mbps)
  2. 802.11a/g (OFDM rates: 6, 9, 12, 18, 24, 36, 48 and 54 Mbps)
  3. 802.11b/g (DSS and OFDM rates)

3. Supports only the DCF channel access function. PCF and beacon transmissions are not supported.

4. Supports both unicast and broadcast transmissions. Unicast transmissions include the ability to emulate control message (RTS/CTS) behavior as well as retries without actually transmitting the control messages or the re-transmission of the data message. The emulation of unicast does not replicate exponential growth of the contention window as a result of detected failures.

5. Supports Wi-Fi multimedia (WMM) capabilities. The initial implementation supports the ability to classify four different traffic classes (Background, Best Effort, Video and Voice) where the higher priority classes (voice and video) are serviced first.

6. Supports user defined Packet Completion Rate curves as a function of SINR.

7. Default curves are provided for each of the supported 802.11 modulation and data rate combinations. Default curves are based on theoretical equations for determining Bit Error Rate (BER) in an Additive White Gaussian Noise (AWGN) channel.

8. The IEEE 802.11abg radio model does adjust the interference on a per packet basis based on detected collisions and as such supports negative SINR values as can be seen in the default curves

---
##<a name='Packet Completion Rate'></a>Packet Completion Rate

The IEEE 802.11abg Packet Completion Rate is specified as curves defined via XML. The curve definitions are comprised of a series SINR values along with their corresponding probability of reception. A curve definition must contain a minimum of two points with one SINR representing *POR = 0* and one SINR representing *POR = 100*. Linear interpolation is preformed when an exact SINR match is not found.

Specifying a packet size (*\<table\>* attribute *pktsize*) in the curve file will adjust the POR based on received packet size. Specifying a *pktsize* of 0 disregards received packet size when computing the POR.

The POR is obtained using the following calculation when a non-zero *pktsize* is specified:

*POR* = *POR0*^(*S1*/*S0*)

Where,

*POR0* is the POR value determined from the PCR curve for the given SINR value  
*S0* is the packet size specified in the curve file (*pktsize*)  
*S1* is the received packet size

The emulator provides the following default RF Pipe PCR curve definition. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE pcr SYSTEM "file:///usr/share/emane/dtd/ieee80211pcr.dtd">
<pcr>
  <table pktsize="128">

    <!-- 1Mpbs -->
    <datarate index="1">
      <row sinr="-9.0"  por="0.0"/>
      <row sinr="-8.0"  por="1.4"/>
      <row sinr="-7.0"  por="21.0"/>
      <row sinr="-6.0"  por="63.5"/>
      <row sinr="-5.0"  por="90.7"/>
      <row sinr="-4.0"  por="98.6"/>
      <row sinr="-3.0"  por="99.9"/>
      <row sinr="-2.0"  por="100.0"/>
    </datarate>

    <!-- 2Mpbs -->
    <datarate index="2">
      <row sinr="-6.0"  por="0"/>
      <row sinr="-5.0"  por="1.4"/>
      <row sinr="-4.0"  por="20.6"/>
      <row sinr="-3.0"  por="63.1"/>
      <row sinr="-2.0"  por="90.5"/>
      <row sinr="-1.0"  por="98.5"/>
	    <row sinr="0.0"   por="99.9"/>
      <row sinr="1.0"   por="100.0"/>
    </datarate>

    <!-- 5.5Mpbs -->
    <datarate index="3">
      <row sinr="-2.0"  por="0.0"/>
      <row sinr="-1.0"  por="0.2"/>
      <row sinr="0.0"   por="9.1"/>
      <row sinr="1.0"   por="46.2"/>
      <row sinr="2.0"   por="82.8"/>
      <row sinr="3.0"   por="96.7"/>
      <row sinr="4.0"   por="99.6"/>
      <row sinr="5.0"   por="100.0"/>
    </datarate>

    <!-- 11Mpbs -->
    <datarate index="4">
      <row sinr="1.0"   por="0.0"/>
      <row sinr="2.0"   por="0.2"/>
      <row sinr="3.0"   por="8.9"/>
      <row sinr="4.0"   por="45.8"/>
      <row sinr="5.0"   por="82.5"/>
      <row sinr="6.0"   por="96.7"/>
      <row sinr="7.0"   por="99.6"/>
      <row sinr="8.0"   por="100.0"/>
    </datarate>

    <!-- 6Mpbs -->
    <datarate index="5">
      <row sinr="-2.0"  por="0.0"/>
      <row sinr="-1.0"  por="5.5"/>
      <row sinr="0.0"   por="39.8"/>
      <row sinr="1.0"   por="79.0"/>
      <row sinr="2.0"   por="96.0"/>
      <row sinr="3.0"   por="99.5"/>
      <row sinr="4.0"   por="100.0"/>
    </datarate>

    <!-- 9Mpbs -->
    <datarate index="6">
      <row sinr="-1.0"  por="0.0"/>
      <row sinr="0.0"   por="0.3"/>
      <row sinr="1.0"   por="10.5"/>
      <row sinr="2.0"   por="50.3"/>
      <row sinr="3.0"   por="84.9"/>
      <row sinr="4.0"   por="97.5"/>
      <row sinr="5.0"   por="99.7"/>
      <row sinr="6.0"   por="100.0"/>
    </datarate>

    <!-- 12Mpbs -->
    <datarate index="7">
      <row sinr="3.0"   por="0.0"/>
      <row sinr="4.0"   por="14.3"/>
      <row sinr="5.0"   por="55.2"/>
      <row sinr="6.0"   por="87.5"/>
      <row sinr="7.0"   por="97.8"/>
      <row sinr="8.0"   por="99.8"/>
      <row sinr="9.0"   por="100.0"/>
    </datarate>

    <!-- 18Mpbs -->
    <datarate index="8">
      <row sinr="4.0"   por="0.0"/>
      <row sinr="5.0"   por="1.7"/>
      <row sinr="6.0"   por="21.5"/>
      <row sinr="7.0"   por="65.0"/>
      <row sinr="8.0"   por="91.2"/>
      <row sinr="9.0"   por="98.7"/>
      <row sinr="10.0"  por="99.9"/>
      <row sinr="11.0"  por="100.0"/>
    </datarate>

    <!-- 24Mpbs -->
    <datarate index="9">
      <row sinr="9.0"   por="0.0"/>
      <row sinr="10.0"  por="2.2"/>
      <row sinr="11.0"  por="23.8"/>
      <row sinr="12.0"  por="64.4"/>
      <row sinr="13.0"  por="90.4"/>
      <row sinr="14.0"  por="98.4"/>
      <row sinr="15.0"  por="99.8"/>
      <row sinr="16.0"  por="100.0"/>
    </datarate>

    <!-- 36Mpbs -->
    <datarate index="10">
      <row sinr="10.0"  por="0.0"/>
      <row sinr="11.0"  por="0.1"/>
      <row sinr="12.0"  por="4.6"/>
      <row sinr="13.0"  por="32.4"/>
      <row sinr="14.0"  por="72.8"/>
      <row sinr="15.0"  por="93.4"/>
      <row sinr="16.0"  por="99.0"/>
      <row sinr="17.0"  por="99.9"/>
      <row sinr="18.0"  por="100.0"/>
    </datarate>

    <!-- 48Mpbs -->
    <datarate index="11">
      <row sinr="16.0"  por="0.0"/>
      <row sinr="17.0"  por="1.3"/>
      <row sinr="18.0"  por="15.8"/>
      <row sinr="19.0"  por="53.5"/>
      <row sinr="20.0"  por="84.9"/>
      <row sinr="21.0"  por="96.8"/>
      <row sinr="22.0"  por="99.6"/>
      <row sinr="23.0"  por="100.0"/>
    </datarate>

    <!-- 54Mpbs -->
    <datarate index="12">
      <row sinr="17.0"  por="0.0"/>
      <row sinr="18.0"  por="0.2"/>
      <row sinr="19.0"  por="5.7"/>
      <row sinr="20.0"  por="32.4"/>
      <row sinr="21.0"  por="71.3"/>
      <row sinr="22.0"  por="92.4"/>
      <row sinr="23.0"  por="99.9"/>
      <row sinr="24.0"  por="100.0"/>
    </datarate>
  </table> 
</pcr>
```

The above definition produces the following PCR curves for IEEE 802.11b (DSS):
[[images/ieee80211pcr-b.png]]

The above definition produces the following PCR curves for IEEE 802.11ag (OFDM):
[[images/ieee80211pcr-ag.png]]

---
##<a name='Configuration Parameters'></a>Configuration Parameters
The following configuration parameters are available to tailor layer functionality:
* [aifs0](\#aifs0)
* [aifs1](\#aifs1)
* [aifs2](\#aifs2)
* [aifs3](\#aifs3)
* [channelactivityestimationtimer](\#channelactivityestimationtimer)
* [cwmax0](\#cwmax0)
* [cwmax1](\#cwmax1)
* [cwmax2](\#cwmax2)
* [cwmax3](\#cwmax3)
* [cwmin0](\#cwmin0)
* [cwmin1](\#cwmin1)
* [cwmin2](\#cwmin2)
* [cwmin3](\#cwmin3)
* [distance](\#distance)
* [enablepromiscuousmode](\#enablepromiscuousmode)
* [flowcontrolenable](\#flowcontrolenable)
* [flowcontroltokens](\#flowcontroltokens)
* [mode](\#mode)
* [msdu0](\#msdu0)
* [msdu1](\#msdu1)
* [msdu2](\#msdu2)
* [msdu3](\#msdu3)
* [multicastrate](\#multicastrate)
* [neighbormetricdeletetime](\#neighbormetricdeletetime)
* [neighbortimeout](\#neighbortimeout)
* [pcrcurveuri](\#pcrcurveuri)
* [queuesize0](\#queuesize0)
* [queuesize1](\#queuesize1)
* [queuesize2](\#queuesize2)
* [queuesize3](\#queuesize3)
* [radiometricenable](\#radiometricenable)
* [radiometricreportinterval](\#radiometricreportinterval)
* [retrylimit0](\#retrylimit0)
* [retrylimit1](\#retrylimit1)
* [retrylimit2](\#retrylimit2)
* [retrylimit3](\#retrylimit3)
* [rtsthreshold](\#rtsthreshold)
* [txop0](\#txop0)
* [txop1](\#txop1)
* [txop2](\#txop2)
* [txop3](\#txop3)
* [unicastrate](\#unicastrate)
* [wmmenable](\#wmmenable)

###<a name='aifs0'></a>**aifs0**
Defines the arbitration inter frame spacing time for category 0 and contributes to the calculation of channel access overhead when transmitting category 0 packets.  If WMM is disabled, aifs0 is used for all traffic.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,0.000255]   
*Default Value(s):* 0.000002   

###<a name='aifs1'></a>**aifs1**
Defines the arbitration inter frame spacing time for category 1 and contributes to the calculation of channel access overhead when transmitting category 1 packets.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,0.000255]   
*Default Value(s):* 0.000002   

###<a name='aifs2'></a>**aifs2**
Defines the arbitration inter frame spacing time for category 2 and contributes to the calculation of channel access overhead when transmitting category 2 packets.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,0.000255]   
*Default Value(s):* 0.000002   

###<a name='aifs3'></a>**aifs3**
Defines the arbitration inter frame spacing time for category 3 and contributes to the calculation of channel access overhead when transmitting category 3 packets.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,0.000255]   
*Default Value(s):* 0.000001   

###<a name='channelactivityestimationtimer'></a>**channelactivityestimationtimer**
Defines the channel activity estimation timer in seconds. The timer determines the lag associated with the statistical model used to estimate number of transmitting common and hidden neighbors based on channel activity.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.001000,1.000000]   
*Default Value(s):* 0.100000   

###<a name='cwmax0'></a>**cwmax0**
Defines the maximum contention window size in slots for category 0.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 1024   

###<a name='cwmax1'></a>**cwmax1**
Defines the maximum contention window size in slots for category 1.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 1024   

###<a name='cwmax2'></a>**cwmax2**
Defines the maximum contention window size in slots for category 2.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 64   

###<a name='cwmax3'></a>**cwmax3**
Defines the maximum contention window size in slots for category 3.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 16   

###<a name='cwmin0'></a>**cwmin0**
Defines the minimum contention window size in slots for category 0.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 32   

###<a name='cwmin1'></a>**cwmin1**
Defines the minimum contention window size in slots for category 1.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 32   

###<a name='cwmin2'></a>**cwmin2**
Defines the minimum contention window size in slots for category 2.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 16   

###<a name='cwmin3'></a>**cwmin3**
Defines the minimum contention window size in slots for category 3.

*Type:* uint16   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,65535]   
*Default Value(s):* 8   

###<a name='distance'></a>**distance**
Defines the max propagation distance in meters used to compute slot size.

Where,

*slotTime = fixedSlotTime + propagationTime*  
*fixedSlotTime = 9*  
*propagationTime = distance/300*  

*Type:* uint32   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,4294967295]   
*Default Value(s):* 1000   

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
*Value Range:* [1,65535]   
*Default Value(s):* 10   

###<a name='mode'></a>**mode**
Defines the 802.11abg mode of operation.  0|2 = 802.11b (DSS), 1 = 802.11a/g (OFDM), and 3 = 802.11b/g (mixed mode).

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,3]   
*Default Value(s):* 0   

###<a name='msdu0'></a>**msdu0**
MSDU category 0

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 65535   

###<a name='msdu1'></a>**msdu1**
MSDU category 1

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 65535   

###<a name='msdu2'></a>**msdu2**
MSDU category 2

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 65535   

###<a name='msdu3'></a>**msdu3**
MSDU category 3

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 65535   

###<a name='multicastrate'></a>**multicastrate**
Defines the data rate to be used when transmitting broadcast/multicast packets. The index (1 through 12) to rate (Mbps) mapping is as follows: [1 2 5.5 11 6 9 12 18 24 36 48 54].  DSS rates [1 2 5.5 11] Mbps are valid when mode is set to 802.11b or 802.11b/g.  OFDM rates [6 9 12 18 24 36 48 54] Mbps are valid when mode is set to 802.11a/g or 802.11b/g.

*Type:* uint8   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,12]   
*Default Value(s):* 1   

###<a name='neighbormetricdeletetime'></a>**neighbormetricdeletetime**
Defines the time in seconds of no RF receptions from a given neighbor before it is removed from the neighbor table.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [1.000000,3660.000000]   
*Default Value(s):* 60.000000   

###<a name='neighbortimeout'></a>**neighbortimeout**
Defines the neighbor timeout in seconds for the neighbor estimation algorithm.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,3600.000000]   
*Default Value(s):* 30.000000   

###<a name='pcrcurveuri'></a>**pcrcurveuri**
Defines the absolute URI of the Packet Completion Rate (PCR) curve file. The PCR curve file contains probability of reception curves as a function of Signal to Interference plus Noise Ratio (SINR) for each data rate.

*Type:* string   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1]   

###<a name='queuesize0'></a>**queuesize0**
Defines the queue size for category 0.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 255   

###<a name='queuesize1'></a>**queuesize1**
Defines the queue size for category 1.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 255   

###<a name='queuesize2'></a>**queuesize2**
Defines the queue size for category 2.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 255   

###<a name='queuesize3'></a>**queuesize3**
Defines the queue size for category 3.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 255   

###<a name='radiometricenable'></a>**radiometricenable**
Defines if radio metrics will be reported up via the Radio to Router Interface (R2RI).

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   

###<a name='radiometricreportinterval'></a>**radiometricreportinterval**
Defines the  metric report interval in seconds in support of the R2RI feature.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.100000,60.000000]   
*Default Value(s):* 1.000000   

###<a name='retrylimit0'></a>**retrylimit0**
Defines the maximum number of retries attempted for category 0.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 2   

###<a name='retrylimit1'></a>**retrylimit1**
Defines the maximum number of retries attempted for category 1.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 2   

###<a name='retrylimit2'></a>**retrylimit2**
Defines the maximum number of retries attempted for category 2.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 2   

###<a name='retrylimit3'></a>**retrylimit3**
Defines the maximum number of retries attempted for category 3.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 2   

###<a name='rtsthreshold'></a>**rtsthreshold**
Defines a threshold in bytes for when RTS/CTS is used as part of the carrier sensing channel access protocol when transmitting unicast packets.

*Type:* uint16   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,65535]   
*Default Value(s):* 255   

###<a name='txop0'></a>**txop0**
Defines the transmit opportunity time for category 0.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,1.000000]   
*Default Value(s):* 0.000000   

###<a name='txop1'></a>**txop1**
Defines the transmit opportunity time for category 1.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,1.000000]   
*Default Value(s):* 0.000000   

###<a name='txop2'></a>**txop2**
Defines the transmit opportunity time for category 2.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,1.000000]   
*Default Value(s):* 0.000000   

###<a name='txop3'></a>**txop3**
Defines the transmit opportunity time for category 3.

*Type:* float   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0.000000,1.000000]   
*Default Value(s):* 0.000000   

###<a name='unicastrate'></a>**unicastrate**
Defines the data rate to be used when transmitting unicast packets. The index (1 through 12) to rate (Mbps) mapping is as follows: [1 2 5.5 11 6 9 12 18 24 36 48 54]. DSS rates [1 2 5.5 11] Mbps are valid when mode is set to 802.11b or 802.11b/g. OFDM rates [6 9 12 18 24 36 48 54] Mbps are valid when mode is set to 802.11a/g or 802.11b/g.

*Type:* uint8   
*Running-State Modifiable:* yes   
*Occurrence Range:* [1,1]   
*Value Range:* [1,12]   
*Default Value(s):* 4   

###<a name='wmmenable'></a>**wmmenable**
Defines if wireless multimedia mode (WMM) is enabled.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   


---
##<a name='Example XML'></a>Example XML

IEEE 802.11abg configuration is specified using two files:
   1. NEM definition file
   2. MAC definition file

The NEM definition file groups the mac definition file along with emulator physical layer configuration and the transport definition file.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nem SYSTEM "file:///usr/share/emane/dtd/nem.dtd">
<nem>
  <mac definition="ieee80211abgmac.xml"/>
  <phy>
    <param name="fixedantennagain"         value="0.0"/>
    <param name="fixedantennagainenable"   value="on"/>
    <param name="bandwidth"                value="20M"/>
    <param name="noisemode"                value="none"/>
    <param name="propagationmodel"         value="precomputed"/>
    <param name="systemnoisefigure"        value="4.0"/>
    <param name="subid"                    value="2"/>
    <param name="txpower"                  value="0.0"/>
    <param name="subid"                    value="1"/>
  </phy>
  <transport definition="transvirtual.xml"/>
</nem>
```
The mac definition file specifies the model DLL the emulator will load and the desired model configuration.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mac SYSTEM "file:///usr/share/emane/dtd/mac.dtd">
<mac library="ieee80211abgmaclayer">
  <param name="mode"                  value="0"/>
  <param name="enablepromiscuousmode" value="off"/>
  <param name="distance"              value="1000"/>
  <param name="unicastrate"           value="4"/>
  <param name="multicastrate"         value="1"/>
  <param name="rtsthreshold"          value="0"/>
  <param name="pcrcurveuri"
         value="file:///usr/share/emane/xml/models/mac/ieee80211abg/ieee80211pcr.xml"/>
  <param name="flowcontrolenable"     value="off"/>
  <param name="flowcontroltokens"     value="10"/>
</mac>
```

---
##<a name='Statistics'></a>Available Statistics
The below statistics can be accessed using *emanesh*.

Name|Type|Clearable|Description
:--|:--:|:--:|:--
|avgDownstreamPacketSizeBroadcastGenerated0|float|yes|Average layer generated downstream broadcast packet size|
|avgDownstreamPacketSizeBroadcastGenerated1|float|yes|Average layer generated downstream broadcast packet size|
|avgDownstreamPacketSizeBroadcastGenerated2|float|yes|Average layer generated downstream broadcast packet size|
|avgDownstreamPacketSizeBroadcastGenerated3|float|yes|Average layer generated downstream broadcast packet size|
|avgDownstreamPacketSizeBroadcastRx0|float|yes|Average downstream broadcast packet size received|
|avgDownstreamPacketSizeBroadcastRx1|float|yes|Average downstream broadcast packet size received|
|avgDownstreamPacketSizeBroadcastRx2|float|yes|Average downstream broadcast packet size received|
|avgDownstreamPacketSizeBroadcastRx3|float|yes|Average downstream broadcast packet size received|
|avgDownstreamPacketSizeBroadcastTx0|float|yes|Average downstream broadcast packet size transmitted|
|avgDownstreamPacketSizeBroadcastTx1|float|yes|Average downstream broadcast packet size transmitted|
|avgDownstreamPacketSizeBroadcastTx2|float|yes|Average downstream broadcast packet size transmitted|
|avgDownstreamPacketSizeBroadcastTx3|float|yes|Average downstream broadcast packet size transmitted|
|avgDownstreamPacketSizeGenerated0|float|yes|Average layer generated downstream packet size|
|avgDownstreamPacketSizeGenerated1|float|yes|Average layer generated downstream packet size|
|avgDownstreamPacketSizeGenerated2|float|yes|Average layer generated downstream packet size|
|avgDownstreamPacketSizeGenerated3|float|yes|Average layer generated downstream packet size|
|avgDownstreamPacketSizeRx0|float|yes|Average downstream packet size received|
|avgDownstreamPacketSizeRx1|float|yes|Average downstream packet size received|
|avgDownstreamPacketSizeRx2|float|yes|Average downstream packet size received|
|avgDownstreamPacketSizeRx3|float|yes|Average downstream packet size received|
|avgDownstreamPacketSizeTx0|float|yes|Average downstream packet size transmitted|
|avgDownstreamPacketSizeTx1|float|yes|Average downstream packet size transmitted|
|avgDownstreamPacketSizeTx2|float|yes|Average downstream packet size transmitted|
|avgDownstreamPacketSizeTx3|float|yes|Average downstream packet size transmitted|
|avgDownstreamPacketSizeUnicastGenerated0|float|yes|Average layer generated downstream unicast packet size|
|avgDownstreamPacketSizeUnicastGenerated1|float|yes|Average layer generated downstream unicast packet size|
|avgDownstreamPacketSizeUnicastGenerated2|float|yes|Average layer generated downstream unicast packet size|
|avgDownstreamPacketSizeUnicastGenerated3|float|yes|Average layer generated downstream unicast packet size|
|avgDownstreamPacketSizeUnicastRx0|float|yes|Average downstream unicast packet size received|
|avgDownstreamPacketSizeUnicastRx1|float|yes|Average downstream unicast packet size received|
|avgDownstreamPacketSizeUnicastRx2|float|yes|Average downstream unicast packet size received|
|avgDownstreamPacketSizeUnicastRx3|float|yes|Average downstream unicast packet size received|
|avgDownstreamPacketSizeUnicastTx0|float|yes|Average downstream unicast packet size transmitted|
|avgDownstreamPacketSizeUnicastTx1|float|yes|Average downstream unicast packet size transmitted|
|avgDownstreamPacketSizeUnicastTx2|float|yes|Average downstream unicast packet size transmitted|
|avgDownstreamPacketSizeUnicastTx3|float|yes|Average downstream unicast packet size transmitted|
|avgDownstreamProcessingDelay0|float|yes|Average downstream processing delay|
|avgDownstreamProcessingDelay1|float|yes|Average downstream processing delay|
|avgDownstreamProcessingDelay2|float|yes|Average downstream processing delay|
|avgDownstreamProcessingDelay3|float|yes|Average downstream processing delay|
|avgProcessAPIQueueDepth|double|yes|Average API queue depth for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent.|
|avgProcessAPIQueueWait|double|yes|Average API queue wait for a processUpstreamPacket, processUpstreamControl, processDownstreamPacket, processDownstreamControl, processEvent and processTimedEvent in microseconds.|
|avgTimedEventLatency|double|yes||
|avgTimedEventLatencyRatio|double|yes|Average ratio of the delta between the scheduled timer expiration and the actual firing over the requested duration. An average ratio approaching 1 indicates that timer latencies are large in comparison to the requested durations.|
|avgUpstreamPacketSizeBroadcastRx0|float|yes|Average upstream broadcast packet size received|
|avgUpstreamPacketSizeBroadcastRx1|float|yes|Average upstream broadcast packet size received|
|avgUpstreamPacketSizeBroadcastRx2|float|yes|Average upstream broadcast packet size received|
|avgUpstreamPacketSizeBroadcastRx3|float|yes|Average upstream broadcast packet size received|
|avgUpstreamPacketSizeBroadcastTx0|float|yes|Average upstream broadcast packet size transmitted|
|avgUpstreamPacketSizeBroadcastTx1|float|yes|Average upstream broadcast packet size transmitted|
|avgUpstreamPacketSizeBroadcastTx2|float|yes|Average upstream broadcast packet size transmitted|
|avgUpstreamPacketSizeBroadcastTx3|float|yes|Average upstream broadcast packet size transmitted|
|avgUpstreamPacketSizeRx0|float|yes|Average upstream packet size received|
|avgUpstreamPacketSizeRx1|float|yes|Average upstream packet size received|
|avgUpstreamPacketSizeRx2|float|yes|Average upstream packet size received|
|avgUpstreamPacketSizeRx3|float|yes|Average upstream packet size received|
|avgUpstreamPacketSizeTx0|float|yes|Average upstream packet size|
|avgUpstreamPacketSizeTx1|float|yes|Average upstream packet size|
|avgUpstreamPacketSizeTx2|float|yes|Average upstream packet size|
|avgUpstreamPacketSizeTx3|float|yes|Average upstream packet size|
|avgUpstreamPacketSizeUnicastRx0|float|yes|Average upstream unicast packet size received|
|avgUpstreamPacketSizeUnicastRx1|float|yes|Average upstream unicast packet size received|
|avgUpstreamPacketSizeUnicastRx2|float|yes|Average upstream unicast packet size received|
|avgUpstreamPacketSizeUnicastRx3|float|yes|Average upstream unicast packet size received|
|avgUpstreamPacketSizeUnicastTx0|float|yes|Average upstream unicast packet size transmitted|
|avgUpstreamPacketSizeUnicastTx1|float|yes|Average upstream unicast packet size transmitted|
|avgUpstreamPacketSizeUnicastTx2|float|yes|Average upstream unicast packet size transmitted|
|avgUpstreamPacketSizeUnicastTx3|float|yes|Average upstream unicast packet size transmitted|
|avgUpstreamProcessingDelay0|float|yes|Average upstream processing delay|
|avgUpstreamProcessingDelay1|float|yes|Average upstream processing delay|
|avgUpstreamProcessingDelay2|float|yes|Average upstream processing delay|
|avgUpstreamProcessingDelay3|float|yes|Average upstream processing delay|
|numBroadcastBytesTooLarge0|uint32|yes||
|numBroadcastBytesTooLarge1|uint32|yes||
|numBroadcastBytesTooLarge2|uint32|yes||
|numBroadcastBytesTooLarge3|uint32|yes||
|numBroadcastBytesUnsupported|uint32|yes||
|numBroadcastPacketsTooLarge0|uint32|yes||
|numBroadcastPacketsTooLarge1|uint32|yes||
|numBroadcastPacketsTooLarge2|uint32|yes||
|numBroadcastPacketsTooLarge3|uint32|yes||
|numBroadcastPacketsUnsupported|uint32|yes||
|numDownstreamBroadcastDataDiscardDueToTxop|uint32|yes||
|numDownstreamBytesBroadcastGenerated0|uint64|yes|Number of layer generated downstream broadcast bytes|
|numDownstreamBytesBroadcastGenerated1|uint64|yes|Number of layer generated downstream broadcast bytes|
|numDownstreamBytesBroadcastGenerated2|uint64|yes|Number of layer generated downstream broadcast bytes|
|numDownstreamBytesBroadcastGenerated3|uint64|yes|Number of layer generated downstream broadcast bytes|
|numDownstreamBytesBroadcastRx0|uint64|yes|Number of downstream broadcast bytes received|
|numDownstreamBytesBroadcastRx1|uint64|yes|Number of downstream broadcast bytes received|
|numDownstreamBytesBroadcastRx2|uint64|yes|Number of downstream broadcast bytes received|
|numDownstreamBytesBroadcastRx3|uint64|yes|Number of downstream broadcast bytes received|
|numDownstreamBytesBroadcastTx0|uint64|yes|Number of downstream broadcast bytes transmitted|
|numDownstreamBytesBroadcastTx1|uint64|yes|Number of downstream broadcast bytes transmitted|
|numDownstreamBytesBroadcastTx2|uint64|yes|Number of downstream broadcast bytes transmitted|
|numDownstreamBytesBroadcastTx3|uint64|yes|Number of downstream broadcast bytes transmitted|
|numDownstreamBytesGenerated0|uint64|yes|Number of layer generated downstream bytes|
|numDownstreamBytesGenerated1|uint64|yes|Number of layer generated downstream bytes|
|numDownstreamBytesGenerated2|uint64|yes|Number of layer generated downstream bytes|
|numDownstreamBytesGenerated3|uint64|yes|Number of layer generated downstream bytes|
|numDownstreamBytesRx0|uint64|yes|Number of downstream bytes received|
|numDownstreamBytesRx1|uint64|yes|Number of downstream bytes received|
|numDownstreamBytesRx2|uint64|yes|Number of downstream bytes received|
|numDownstreamBytesRx3|uint64|yes|Number of downstream bytes received|
|numDownstreamBytesTx0|uint64|yes|Number of downstream bytes transmitted|
|numDownstreamBytesTx1|uint64|yes|Number of downstream bytes transmitted|
|numDownstreamBytesTx2|uint64|yes|Number of downstream bytes transmitted|
|numDownstreamBytesTx3|uint64|yes|Number of downstream bytes transmitted|
|numDownstreamBytesUnicastGenerated0|uint64|yes|Number of layer generated downstream unicast bytes|
|numDownstreamBytesUnicastGenerated1|uint64|yes|Number of layer generated downstream unicast bytes|
|numDownstreamBytesUnicastGenerated2|uint64|yes|Number of layer generated downstream unicast bytes|
|numDownstreamBytesUnicastGenerated3|uint64|yes|Number of layer generated downstream unicast bytes|
|numDownstreamBytesUnicastRx0|uint64|yes|Number of downstream unicast bytes received|
|numDownstreamBytesUnicastRx1|uint64|yes|Number of downstream unicast bytes received|
|numDownstreamBytesUnicastRx2|uint64|yes|Number of downstream unicast bytes received|
|numDownstreamBytesUnicastRx3|uint64|yes|Number of downstream unicast bytes received|
|numDownstreamBytesUnicastTx0|uint64|yes|Number of downstream unicast bytes transmitted|
|numDownstreamBytesUnicastTx1|uint64|yes|Number of downstream unicast bytes transmitted|
|numDownstreamBytesUnicastTx2|uint64|yes|Number of downstream unicast bytes transmitted|
|numDownstreamBytesUnicastTx3|uint64|yes|Number of downstream unicast bytes transmitted|
|numDownstreamPacketsBroadcastDrop0|uint64|yes|Number of downstream broadcast packets dropped|
|numDownstreamPacketsBroadcastDrop1|uint64|yes|Number of downstream broadcast packets dropped|
|numDownstreamPacketsBroadcastDrop2|uint64|yes|Number of downstream broadcast packets dropped|
|numDownstreamPacketsBroadcastDrop3|uint64|yes|Number of downstream broadcast packets dropped|
|numDownstreamPacketsBroadcastGenerated0|uint64|yes|Number of layer generated downstream broadcast packets|
|numDownstreamPacketsBroadcastGenerated1|uint64|yes|Number of layer generated downstream broadcast packets|
|numDownstreamPacketsBroadcastGenerated2|uint64|yes|Number of layer generated downstream broadcast packets|
|numDownstreamPacketsBroadcastGenerated3|uint64|yes|Number of layer generated downstream broadcast packets|
|numDownstreamPacketsBroadcastRx0|uint64|yes|Number of downstream broadcast packets received|
|numDownstreamPacketsBroadcastRx1|uint64|yes|Number of downstream broadcast packets received|
|numDownstreamPacketsBroadcastRx2|uint64|yes|Number of downstream broadcast packets received|
|numDownstreamPacketsBroadcastRx3|uint64|yes|Number of downstream broadcast packets received|
|numDownstreamPacketsBroadcastTx0|uint64|yes|Number of downstream broadcast packets transmitted|
|numDownstreamPacketsBroadcastTx1|uint64|yes|Number of downstream broadcast packets transmitted|
|numDownstreamPacketsBroadcastTx2|uint64|yes|Number of downstream broadcast packets transmitted|
|numDownstreamPacketsBroadcastTx3|uint64|yes|Number of downstream broadcast packets transmitted|
|numDownstreamPacketsDrop0|uint64|yes|number of downstream packets dropped|
|numDownstreamPacketsDrop1|uint64|yes|number of downstream packets dropped|
|numDownstreamPacketsDrop2|uint64|yes|number of downstream packets dropped|
|numDownstreamPacketsDrop3|uint64|yes|number of downstream packets dropped|
|numDownstreamPacketsGenerated0|uint64|yes|Number of layer generated downstream packets|
|numDownstreamPacketsGenerated1|uint64|yes|Number of layer generated downstream packets|
|numDownstreamPacketsGenerated2|uint64|yes|Number of layer generated downstream packets|
|numDownstreamPacketsGenerated3|uint64|yes|Number of layer generated downstream packets|
|numDownstreamPacketsRx0|uint64|yes|Number of downstream packets received|
|numDownstreamPacketsRx1|uint64|yes|Number of downstream packets received|
|numDownstreamPacketsRx2|uint64|yes|Number of downstream packets received|
|numDownstreamPacketsRx3|uint64|yes|Number of downstream packets received|
|numDownstreamPacketsTx0|uint64|yes|Number of downstream packets transmitted|
|numDownstreamPacketsTx1|uint64|yes|Number of downstream packets transmitted|
|numDownstreamPacketsTx2|uint64|yes|Number of downstream packets transmitted|
|numDownstreamPacketsTx3|uint64|yes|Number of downstream packets transmitted|
|numDownstreamPacketsUnicastDrop0|uint64|yes|Number of downstream unicast packets dropped|
|numDownstreamPacketsUnicastDrop1|uint64|yes|Number of downstream unicast packets dropped|
|numDownstreamPacketsUnicastDrop2|uint64|yes|Number of downstream unicast packets dropped|
|numDownstreamPacketsUnicastDrop3|uint64|yes|Number of downstream unicast packets dropped|
|numDownstreamPacketsUnicastGenerated0|uint64|yes|Number of layer generated downstream unicast packets|
|numDownstreamPacketsUnicastGenerated1|uint64|yes|Number of layer generated downstream unicast packets|
|numDownstreamPacketsUnicastGenerated2|uint64|yes|Number of layer generated downstream unicast packets|
|numDownstreamPacketsUnicastGenerated3|uint64|yes|Number of layer generated downstream unicast packets|
|numDownstreamPacketsUnicastRx0|uint64|yes|Number of downstream unicast packets received|
|numDownstreamPacketsUnicastRx1|uint64|yes|Number of downstream unicast packets received|
|numDownstreamPacketsUnicastRx2|uint64|yes|Number of downstream unicast packets received|
|numDownstreamPacketsUnicastRx3|uint64|yes|Number of downstream unicast packets received|
|numDownstreamPacketsUnicastTx0|uint64|yes|Number of downstream unicast packets transmitted|
|numDownstreamPacketsUnicastTx1|uint64|yes|Number of downstream unicast packets transmitted|
|numDownstreamPacketsUnicastTx2|uint64|yes|Number of downstream unicast packets transmitted|
|numDownstreamPacketsUnicastTx3|uint64|yes|Number of downstream unicast packets transmitted|
|numDownstreamProcessingDelay0|uint64|yes||
|numDownstreamProcessingDelay1|uint64|yes||
|numDownstreamProcessingDelay2|uint64|yes||
|numDownstreamProcessingDelay3|uint64|yes||
|numDownstreamUnicastDataDiscardDueToRetries|uint32|yes||
|numDownstreamUnicastDataDiscardDueToTxop|uint32|yes||
|numDownstreamUnicastRtsCtsDataDiscardDueToRetries|uint32|yes||
|numHighWaterMark0|uint32|yes||
|numHighWaterMark1|uint32|yes||
|numHighWaterMark2|uint32|yes||
|numHighWaterMark3|uint32|yes||
|numHighWaterMax0|uint32|yes||
|numHighWaterMax1|uint32|yes||
|numHighWaterMax2|uint32|yes||
|numHighWaterMax3|uint32|yes||
|numOneHopNbrHighWaterMark|uint32|yes||
|numRxOneHopNbrListEvents|uint32|yes||
|numRxOneHopNbrListInvalidEvents|uint32|yes||
|numTwoHopNbrHighWaterMark|uint32|yes||
|numTxOneHopNbrListEvents|uint32|yes||
|numUnicastBytesTooLarge0|uint32|yes||
|numUnicastBytesTooLarge1|uint32|yes||
|numUnicastBytesTooLarge2|uint32|yes||
|numUnicastBytesTooLarge3|uint32|yes||
|numUnicastBytesUnsupported|uint32|yes||
|numUnicastPacketsTooLarge0|uint32|yes||
|numUnicastPacketsTooLarge1|uint32|yes||
|numUnicastPacketsTooLarge2|uint32|yes||
|numUnicastPacketsTooLarge3|uint32|yes||
|numUnicastPacketsUnsupported|uint32|yes||
|numUpstreamBroadcastDataDiscardDueToClobberRxDuringTx|uint32|yes||
|numUpstreamBroadcastDataDiscardDueToClobberRxHiddenBusy|uint32|yes||
|numUpstreamBroadcastDataDiscardDueToSinr|uint32|yes||
|numUpstreamBroadcastDataNoiseHiddenRx|uint32|yes||
|numUpstreamBroadcastDataNoiseRxCommon|uint32|yes||
|numUpstreamBytesBroadcastRx0|uint64|yes|Number of upstream broadcast bytes received|
|numUpstreamBytesBroadcastRx1|uint64|yes|Number of upstream broadcast bytes received|
|numUpstreamBytesBroadcastRx2|uint64|yes|Number of upstream broadcast bytes received|
|numUpstreamBytesBroadcastRx3|uint64|yes|Number of upstream broadcast bytes received|
|numUpstreamBytesBroadcastTx0|uint64|yes|Number of updtream broadcast bytes transmitted|
|numUpstreamBytesBroadcastTx1|uint64|yes|Number of updtream broadcast bytes transmitted|
|numUpstreamBytesBroadcastTx2|uint64|yes|Number of updtream broadcast bytes transmitted|
|numUpstreamBytesBroadcastTx3|uint64|yes|Number of updtream broadcast bytes transmitted|
|numUpstreamBytesRx0|uint64|yes|Number of upstream bytes received|
|numUpstreamBytesRx1|uint64|yes|Number of upstream bytes received|
|numUpstreamBytesRx2|uint64|yes|Number of upstream bytes received|
|numUpstreamBytesRx3|uint64|yes|Number of upstream bytes received|
|numUpstreamBytesTx0|uint64|yes|Number of upstream bytes transmitted|
|numUpstreamBytesTx1|uint64|yes|Number of upstream bytes transmitted|
|numUpstreamBytesTx2|uint64|yes|Number of upstream bytes transmitted|
|numUpstreamBytesTx3|uint64|yes|Number of upstream bytes transmitted|
|numUpstreamBytesUnicastRx0|uint64|yes|Number upstream unicast bytes received|
|numUpstreamBytesUnicastRx1|uint64|yes|Number upstream unicast bytes received|
|numUpstreamBytesUnicastRx2|uint64|yes|Number upstream unicast bytes received|
|numUpstreamBytesUnicastRx3|uint64|yes|Number upstream unicast bytes received|
|numUpstreamBytesUnicastTx0|uint64|yes|Number of upstream unicast bytes transmitted|
|numUpstreamBytesUnicastTx1|uint64|yes|Number of upstream unicast bytes transmitted|
|numUpstreamBytesUnicastTx2|uint64|yes|Number of upstream unicast bytes transmitted|
|numUpstreamBytesUnicastTx3|uint64|yes|Number of upstream unicast bytes transmitted|
|numUpstreamPacketsBroadcastDrop0|uint64|yes|Number of upstream broadcast packets dropped|
|numUpstreamPacketsBroadcastDrop1|uint64|yes|Number of upstream broadcast packets dropped|
|numUpstreamPacketsBroadcastDrop2|uint64|yes|Number of upstream broadcast packets dropped|
|numUpstreamPacketsBroadcastDrop3|uint64|yes|Number of upstream broadcast packets dropped|
|numUpstreamPacketsBroadcastRx0|uint64|yes|Number of upstream broadcast packets received|
|numUpstreamPacketsBroadcastRx1|uint64|yes|Number of upstream broadcast packets received|
|numUpstreamPacketsBroadcastRx2|uint64|yes|Number of upstream broadcast packets received|
|numUpstreamPacketsBroadcastRx3|uint64|yes|Number of upstream broadcast packets received|
|numUpstreamPacketsBroadcastTx0|uint64|yes|Number of upstream broadcast packets transmitted|
|numUpstreamPacketsBroadcastTx1|uint64|yes|Number of upstream broadcast packets transmitted|
|numUpstreamPacketsBroadcastTx2|uint64|yes|Number of upstream broadcast packets transmitted|
|numUpstreamPacketsBroadcastTx3|uint64|yes|Number of upstream broadcast packets transmitted|
|numUpstreamPacketsDrop0|uint64|yes|Number upstream packets droppped|
|numUpstreamPacketsDrop1|uint64|yes|Number upstream packets droppped|
|numUpstreamPacketsDrop2|uint64|yes|Number upstream packets droppped|
|numUpstreamPacketsDrop3|uint64|yes|Number upstream packets droppped|
|numUpstreamPacketsRx0|uint64|yes|Number of upstream packets received|
|numUpstreamPacketsRx1|uint64|yes|Number of upstream packets received|
|numUpstreamPacketsRx2|uint64|yes|Number of upstream packets received|
|numUpstreamPacketsRx3|uint64|yes|Number of upstream packets received|
|numUpstreamPacketsTx0|uint64|yes|Number of upstream packets transmitted|
|numUpstreamPacketsTx1|uint64|yes|Number of upstream packets transmitted|
|numUpstreamPacketsTx2|uint64|yes|Number of upstream packets transmitted|
|numUpstreamPacketsTx3|uint64|yes|Number of upstream packets transmitted|
|numUpstreamPacketsUnicastDrop0|uint64|yes|Number of upstream unicast packets dropped|
|numUpstreamPacketsUnicastDrop1|uint64|yes|Number of upstream unicast packets dropped|
|numUpstreamPacketsUnicastDrop2|uint64|yes|Number of upstream unicast packets dropped|
|numUpstreamPacketsUnicastDrop3|uint64|yes|Number of upstream unicast packets dropped|
|numUpstreamPacketsUnicastRx0|uint64|yes|Number upstream unicast packets received|
|numUpstreamPacketsUnicastRx1|uint64|yes|Number upstream unicast packets received|
|numUpstreamPacketsUnicastRx2|uint64|yes|Number upstream unicast packets received|
|numUpstreamPacketsUnicastRx3|uint64|yes|Number upstream unicast packets received|
|numUpstreamPacketsUnicastTx0|uint64|yes|Number of upstream unicast packets transmitted|
|numUpstreamPacketsUnicastTx1|uint64|yes|Number of upstream unicast packets transmitted|
|numUpstreamPacketsUnicastTx2|uint64|yes|Number of upstream unicast packets transmitted|
|numUpstreamPacketsUnicastTx3|uint64|yes|Number of upstream unicast packets transmitted|
|numUpstreamProcessingDelay0|uint64|yes||
|numUpstreamProcessingDelay1|uint64|yes||
|numUpstreamProcessingDelay2|uint64|yes||
|numUpstreamProcessingDelay3|uint64|yes||
|numUpstreamUnicastDataDiscardDueToClobberRxDuringTx|uint32|yes||
|numUpstreamUnicastDataDiscardDueToClobberRxHiddenBusy|uint32|yes||
|numUpstreamUnicastDataDiscardDueToSinr|uint32|yes||
|numUpstreamUnicastDataNoiseHiddenRx|uint32|yes||
|numUpstreamUnicastDataNoiseRxCommon|uint32|yes||
|numUpstreamUnicastRtsCtsDataRxFromPhy|uint32|yes||
|numUpstreamUnicastRtsCtsRxFromPhy|uint32|yes||
|processedConfiguration|uint64|yes||
|processedDownstreamControl|uint64|yes||
|processedDownstreamPackets|uint64|yes||
|processedEvents|uint64|yes||
|processedTimedEvents|uint64|yes||
|processedUpstreamControl|uint64|yes||
|processedUpstreamPackets|uint64|yes||

---
##<a name='Statistic Tables'></a>Statistic Tables
The below statistics can be accessed using *emanesh*.

Name|Clearable|Description
:--|:--:|:--
BroadcastPacketAcceptTable0|yes|Broadcast packets accepted
BroadcastPacketAcceptTable1|yes|Broadcast packets accepted
BroadcastPacketAcceptTable2|yes|Broadcast packets accepted
BroadcastPacketAcceptTable3|yes|Broadcast packets accepted
BroadcastPacketDropTable0|yes|Broadcast packets dropped by reason code
BroadcastPacketDropTable1|yes|Broadcast packets dropped by reason code
BroadcastPacketDropTable2|yes|Broadcast packets dropped by reason code
BroadcastPacketDropTable3|yes|Broadcast packets dropped by reason code
EventReceptionTable|yes|Received event counts
NeighborMetricTable|yes|Neighbor Metric Table
OneHopNeighborTable|no|Current One Hop Neighbors
TwoHopNeighborTable|no|Current Two Hop Neighbors
UnicastPacketAcceptTable0|yes|Unicast packets accepted
UnicastPacketAcceptTable1|yes|Unicast packets accepted
UnicastPacketAcceptTable2|yes|Unicast packets accepted
UnicastPacketAcceptTable3|yes|Unicast packets accepted
UnicastPacketDropTable0|yes|Unicast packets dropped by reason code
UnicastPacketDropTable1|yes|Unicast packets dropped by reason code
UnicastPacketDropTable2|yes|Unicast packets dropped by reason code
UnicastPacketDropTable3|yes|Unicast packets dropped by reason code

