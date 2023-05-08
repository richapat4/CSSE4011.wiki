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

## Project and Scenario Description:
The project aims to develop a system that can accurately detect and track the number of occupants in a room using mmW radar technology. The system will be interfaced with Linux/windows-based PCs. A system that uses machine learning algorithms will be developed to provide real-time information of indoor room occupancy.
The system will also relay the information back to an online dashboard accessible via a web browser or mobile app. The online dashboard will display the real-time occupancy count, historical data, and other analytics, such as average occupancy, peak occupancy, and occupancy trends. The mmW radar system used in this project is the AWR1843, and the system will be evaluated based on various technical and non-technical KPIs, such as accuracy, latency, scalability, resolution, and durability. 


## KPIs: atleast 5 Key Performance Indicators - how is the ’success’ of the project measured?
- Latency - mmW Rader: 
 This KPI measures the time it takes for the mmW radar system to detect occupancy. A lower latency is desirable to provide real-time monitoring of room occupancy.
- Latency - Web dashboard:
 This KPI measures the time it takes for the mmW radar system to detect occupancy, with an approximate update time of 2 seconds. A lower latency is desirable to provide real-time monitoring of room occupancy on the web dashboard. 
- Accuracy - Local GUI:
 This KPI assesses the ability of the algorithm/machine learning method to interpret the mmW data and display room occupancy on the local GUI with a precision of ±5%.
- Latency - Local GUI: 
This KPI measures the time it takes for the system to detect occupancy. A lower latency is desirable to provide real-time monitoring of room occupancy (with less latency than dashboard).
- Durability: 
This KPI measures the ability of the mmW radar system to withstand physical or environmental stresses, such as shock, vibration, or temperature variations. A durable system can increase the system's lifespan.
- Resolution: 
 This KPI measures the ability of the mmW radar system to distinguish between individual occupants and objects in the room. A system with higher resolution can provide more accurate occupancy detection, especially in crowded or complex environments.

## System Overview 
* (Hardware Architecture - block diagram of the system, Top-level flow chart of software implementation (mote and PC).

## Sensor Integration
* What sensors are used? What type of data is required? How are the sensors integrated?

The AWR1843BOOST is a 77GHz mmWave sensor, with the AWR1843 being an integrated single-chip obtaining the following capabilities :
- 4 receive channels and 3 transmission channels, 
- UART, SPI, and I2C capabilities.
- 6 ADC channels, where LVDs interface can be applied to obtain raw ADC data. 

The AWR1843 utilises a Controller Area Network interface (CAN) Bus interface, to transmit data. 

The following implementation shall use AWR1843's UART transmission, which will be directly interfaced to the PC via a USB-UART bridge.  
PC shall then communicate to the Web Server hosted on InfluxDB via ... protocols. 

![blockDiagram drawio (2)](https://user-images.githubusercontent.com/88353648/236674372-68d4fed9-78a8-43eb-a1e4-72fb93e6d60b.png)


### Data Type ###
 and CAN interface to retrieve Type-length-value (TLV) packets. The 


## Wireless Network Communication or IoT protocols/Web dashboards
* What is the network topology or IoT protocols used? What protocols are used and how? What is sort of data rate is required? Should also include a message protocol diagram.

## Algorithms schemes used
* e.g. Machine learning approaches

"You must document your project and evidence of progress
and final outcomes onto your project wiki"

## Equipment
* equipment used