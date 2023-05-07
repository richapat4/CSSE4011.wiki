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
* (e.g. what is the project)

## KPIs:
* atleast 5 Key Performance Indicators - how is the ’success’ of the project measured?
- 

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