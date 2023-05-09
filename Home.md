# Project Name: Indoor Room Occupancy with mmW Radar Tracking
## Short name: Frigg-Indigo

### Team Members
Richa Patel. 
    Contribution:  

David Gaul. 
    Contribution:

Haemin Kim. 
    Contribution:

Gabrielle Wehr. 
    Contribution:

Team Photo....
(image). 

## Project and Scenario Description:(e.g. what is the project)
The project aims to develop a system that can accurately detect and track the number of occupants in a room using mmW radar technology. The system will be interfaced with different devices such as ESP32, STM32 Discovery, Jetson Nano/NX, or Linux/windows-based PCs. A system that uses machine learning algorithms will be developed to provide real-time information of indoor room occupancy.
The system will also relay the information back to an online dashboard accessible via a web browser or mobile app. The online dashboard will display the real-time occupancy count, historical data, and other analytics, such as average occupancy, peak occupancy, and occupancy trends. The mmW radar system used in this project is the AWR1843, and the system will be evaluated based on various technical and non-technical KPIs, such as accuracy, latency, scalability, resolution, and durability. 


## KPIs: atleast 5 Key Performance Indicators - how is the ’success’ of the project measured?
- Accuracy: 
 This KPI measures how accurately the mmW radar system can detect the number of occupants in the room. The accuracy can be expressed as a percentage of correctly detected occupants or as an error rate.(±5%)
- Latency / Response time: 
 This KPI measures the time it takes for the mmW radar system to detect occupancy and relay the information to the online dashboard. A lower latency is desirable to provide real-time monitoring of room occupancy.
- Scalability: 
 This KPI measures the time it takes for the mmW radar system to detect occupancy and relay the information to the online dashboard. A lower latency is desirable to provide real-time monitoring of room occupancy.
- Resolution: 
This KPI measures the ability of the mmW radar system to distinguish between individual occupants and objects in the room. A system with higher resolution can provide more accurate occupancy detection, especially in crowded or complex environments.
- Durability: 
This KPI measures the ability of the mmW radar system to withstand physical or environmental stresses, such as shock, vibration, or temperature variations. A durable system can increase the system's lifespan.

## System Overview 
* (Hardware Architecture - block diagram of the system, Top-level flow chart of software implementation (mote and PC).

<img width="859" alt="SystemOverview" src="https://user-images.githubusercontent.com/88353648/236978099-de78d85f-ccc0-4101-a276-d6d868ebfc9c.png">

## Sensor Integration
* What sensors are used? What type of data is required? How are the sensors integrated?

The AWR1843BOOST is a 77GHz mmWave sensor. With AWR1843 being a integrated single-chip. The AWR1843 has 4 RF receive channels and 3 RF transmission channels, along with UART,SPI and I2C capabilities. The board additionally integrates 6 ADC channels, where LVDs interface can be utilised to obtain raw ADC data.  

The AWR1843 utilises a Controller Area Network interface (CAN) Bus interface, to transmit data. 

The following implementation shall utilise the AWR1843's UART transmission, which shall be directly interfaced to the PC via a USB-UART bridge.  
PC shall then communicate to the Web Server hosted on InfluxDB via FLuxQL protocols. Additionally, the number of receiver/ transmission channels can be configured where the 4/3 configuration shall be used for this project.


<img width="602" alt="AWRSensorIntegration" src="https://user-images.githubusercontent.com/88353648/236978088-97c12acf-992f-4533-9676-ed5db39e3753.png">


### Data Description

**Data Packets** 
 The CAN interface is utilized to retrieve Type-length-value (TLV) packets from the UART2 COMS port. 

<img width="241" alt="DataTypes" src="https://user-images.githubusercontent.com/88353648/236980768-b2d65c05-9490-4933-bb70-469efc291ce6.png">

Reference: https://dev.ti.com/tirex/explore/node?node=A__ADnbI7zK9bSRgZqeAxprvQ__radar_toolbox__1AslXXD__LATEST
- ***Frame Header***
	- Contains information on the Total packet length, the number of objects detected, and number of TLVs

- ***TLV Header***
	- **Type** - The types of messages within the payload 
	- **Length** - the length of the payload in bytes 
- ***Type Identifiers*** 
	- Type Identifiers range from 1 to 9. 
	- Type 1 MMWDEMO_UART_MSG_DETECTED_POINTS shall be primarily used
	- Types 2 and 3 (MMWDEMO_UART_MSG_RANGE_PROFILE  and MMWDEMO_OUTPUT_MSG_NOISE_PROFILE) may also be used in this implementation


For the number of TLVs and objects detected provided by the Frame Header, a TLV packet is sent, containing data for each of the numbers of objects detected. 


***Type 1 data format for each object detected***

<img width="556" alt="DataDescription" src="https://user-images.githubusercontent.com/88353648/236980813-02b81333-639b-43cb-8547-bbbc71855d13.png">


**Configuration Parameters** 
- The mmWave SDK 3.5 provides a Command Line Interface, which is used to set configuration parameters for the AWR1843, such as the sensor position, the output sample rate, the length of chirp signals, removal of clutter (such as still objects) and clustering of points. Along with what data types to request 
- These configuration parameters shall be investigated through testing
- The CLI Interface is accessed through the UART1 COMS Port.


## Wireless Network Communication or IoT protocols/Web dashboards
* What is the network topology or IoT protocols used? What protocols are used and how? What is sort of data rate is required? Should also include a message protocol diagram.

## Algorithms schemes used
* e.g. Machine learning approaches

"You must document your project and evidence of progress
and final outcomes onto your project wiki"

## Equipment
* equipment used