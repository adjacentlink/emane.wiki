## <a name='Contents'></a>Contents
* [Configuration Parameters](#configuration-parameters)

---
## Configuration Parameters
The following configuration parameters are available to tailor layer functionality:
* [antennaprofilemanifesturi](\#antennaprofilemanifesturi)
* [controlportendpoint](\#controlportendpoint)
* [eventservicedevice](\#eventservicedevice)
* [eventservicegroup](\#eventservicegroup)
* [eventservicettl](\#eventservicettl)
* [otamanagerchannelenable](\#otamanagerchannelenable)
* [otamanagerdevice](\#otamanagerdevice)
* [otamanagergroup](\#otamanagergroup)
* [otamanagerloopback](\#otamanagerloopback)
* [otamanagerttl](\#otamanagerttl)

### **antennaprofilemanifesturi**
Absolute URI of the antenna profile manifest to load. The antenna profile manifest contains a list of antenna profile entries. Each entry contains a unique profile identifier, an antenna pattern URI and an antenna blockage URI. This parameter is required when antennaprofileenable is on or if any other NEM participating in the emulation has antennaprofileenable set on, even in the case where antennaprofileenable is off locally.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

### **controlportendpoint**
IPv4 or IPv6 control port endpoint.

*Type:* inetaddr   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1]   

### **eventservicedevice**
Device to associate with the Event Service channel multicast endpoint.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

### **eventservicegroup**
IPv4 or IPv6 Event Service channel multicast endpoint.

*Type:* inetaddr   
*Running-State Modifiable:* no   
*Value Required:* yes   
*Occurrence Range:* [1,1]   

### **eventservicettl**
Device to associate with the Event Service channel multicast endpoint.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 1   

### **otamanagerchannelenable**
Enable OTA channel multicast communication.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* yes   

### **otamanagerdevice**
Device to associate with the OTA channel multicast endpoint.

*Type:* string   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

### **otamanagergroup**
IPv4 or IPv6 Event Service OTA channel endpoint.

*Type:* inetaddr   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   

### **otamanagerloopback**
Enable multicast loopback on the OTA channel multicast channel.

*Type:* bool   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [no,yes]   
*Default Value(s):* no   

### **otamanagerttl**
OTA channel multicast message TTL.

*Type:* uint8   
*Running-State Modifiable:* no   
*Occurrence Range:* [1,1]   
*Value Range:* [0,255]   
*Default Value(s):* 1   






