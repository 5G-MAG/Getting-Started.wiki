## Introduction
Information about LTE-based 5G Broadcast can be found at www.5g-mag.com/5gbroadcast

The 5G-MAG Reference Tools related to MBMS / LTE-based 5G Broadcast (5G Broadcast) are able to:
* Receive 5G Broadcast in MBMS-dedicated cells, i.e. with 100 % MBSFN subframe allocation
* Combine 5G Broadcast alongside unicast broadband connectivity, with local caching to serve applications
* Implement hybrid unicast/broadcast service applications and proof-of-concepts
* Dynamically and seamlessly switch between 5G Broadcast and unicast broadband

## High-Level Architecture

[FIGURE]

## Relevant Specifications for MBMS & LTE-based 5G Broadcast
* Check the list of [relevant specifications](https://github.com/5G-MAG/Standards/wiki/MBMS-&-LTE-based-5G-Broadcast:-Relevant-Specifications)

## Repositories

[FIGURE]

### 5G Broadcast Transmitter for MBMS-dedicated cells and basic MBMS gateway: [rt-mbms-tx](https://github.com/5G-MAG/rt-tx-poc)
* [Documentation](https://github.com/5G-MAG/rt-tx-poc#readme)

### 5G Broadcast Transmitter for QRD (Qualcomm Reference Design) and CRD: [rt-mbms-tx-for-qrd-and-crd](https://github.com/5G-MAG/rt-mbms-tx-for-qrd-and-crd)
* [Documentation](https://github.com/5G-MAG/rt-mbms-tx-for-qrd-and-crd#readme)

### MBMS Modem: [rt-mbms-modem](https://github.com/5G-MAG/rt-mbms-modem)
* [Documentation](https://github.com/5G-MAG/rt-mbms-modem#readme)

### MBMS Middleware: [rt-mbms-mw](https://github.com/5G-MAG/rt-mbms-mw)
* [Documentation](https://github.com/5G-MAG/rt-mbms-mwm#readme)

### Dependencies among projects: [rt-common-shared](https://github.com/5G-MAG/rt-common-shared)
* [Documentation](https://github.com/5G-MAG/rt-common-shared#readme)

## Repositories related to Multicast IP delivery
### File Delivery over Unidirectional Transport (FLUTE): [rt-libflute](https://github.com/5G-MAG/rt-libflute)
* [Documentation](https://github.com/5G-MAG/rt-libflute#readme)

## Repositories with dependencies related to LTE
* [srsRAN](https://github.com/5G-MAG/srsRAN)

## Auxiliary repositories:
### MBMS Web User Interface: [rt-wui](https://github.com/5G-MAG/rt-wui)
* [Documentation](https://github.com/5G-MAG/rt-wui#readme)

### MBMS Examples: [rt-mbms-examples](https://github.com/5G-MAG/rt-mbms-examples)
* [Documentation](https://github.com/5G-MAG/rt-mbms-examples#readme)

## Setup Resources
* [Hardware, OS & SDR Requirements](Hardware-Requirements)
* [Sample Files](Sample-Files)
* [Configuration Recommendations](Configuration-Quick-Start-Guide)
* [Service Announcement Formats](https://github.com/5G-MAG/rt-common-shared/wiki/MBMS-Service-Announcement-Files)

## Implementation architecture
### End to end architecture
![image](https://user-images.githubusercontent.com/87380947/223183410-ded77402-33e9-4ea6-9215-da3080644692.png)