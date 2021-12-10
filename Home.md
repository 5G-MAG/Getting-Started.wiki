# Welcome to the 5G-MAG reference tools project<a name="to-the-top"></a>

The 5G-MAG reference tools are a platform to

* **receive 5G broadcast** (5G BC) in dedicated mode, i.e. using 100 % downlink capacity (also known as EnTV/FeMBMS in 3GPP Rel.14 and LTE-based 5G Terrestrial Broadcast in 3GPP Rel.16)
* **combine** 5G BC **with** common (5G) (mobile) **broadband**, process and **cache** it for applications
* **develop interactive applications** and proof-of-concepts for hybrid distribution **for broadcasters**

The 5G-MAG reference tools consist of five different repositories:
* [MBMS Modem](mbms-modem) - [rt-mbms-modem](https://github.com/5G-MAG/rt-mbms-modem) 
* [MBMS Middleware](mbms-middleware) - [rt-mbms-mw](https://github.com/5G-MAG/rt-mbms-mw)
* [Webinterface](Webinterface) - [rt-wui](https://github.com/5G-MAG/rt-wui)
* Libflute - [Repository](https://github.com/5G-MAG/rt-libflute)
* [Application Process](Application-Process)

<img src="https://github.com/5G-MAG/Documentation-and-Architecture/blob/main/media/architecture/5G-MAG%20RT%20Overview%20v8.png">


In case you have any **questions**, need **support** during installation/running OBECA or simply want to **contribute** to the project, please contact **[reference-tools@5g-mag.com](mailto:reference-tools@5g-mag.com)**.


## Quickstart
1. Check the [hardware & SDR requirements](Hardware-Requirements) (see our [reference setups](Hardware-Requirements#reference-setups))
2. [Install](mbms-modem#installation) the *MBMS Modem*
3. [Install](mbms-middleware#installation) the *MBMS Middleware* (in case your payload contains HLS or DASH)
3. Optional: [Install](Webinterface#installation) the *Webinterface* 
4. [Run](mbms-modem#run-the-mbms-modem) the *MBMS Modem* - optional: [*MBMS Middleware*](mbms-middleware#run-the-mbms-middleware), [*GUI*](GUI#run-the-gui), [*Webinterface*](Webinterface#run-the-webinterface)

## Code flow
A detailed overview of the general code flow is available as a [png](https://github.com/5G-MAG/Documentation-and-Architecture/blob/main/media/architecture/rt-mbms-data-flow_kuehnhammer_08102021.png) and a [pdf](https://github.com/5G-MAG/Documentation-and-Architecture/blob/main/media/architecture/rt-mbms-data-flow_kuehnhammer_08102021.pdf).

## API documentation
* [rt-mbms-modem](https://5g-mag.github.io/rt-mbms-modem/)
* [rt-mbms-mw](https://5g-mag.github.io/rt-mbms-mw/)



