# Introduction
This guide describes how to setup and configure the 5G-MAG Reference Tools - 5G Media Streaming downlink components to create an end to end setup as depicted in the illustration below.

<img width="934" alt="Bildschirm­foto 2023-04-06 um 09 35 46" src="https://user-images.githubusercontent.com/2427039/230307155-c0f71870-a806-4229-966a-41a8f2f838f8.png">

# Server-side setup
In some cases, you might want to work with a reduced setup to develop new functionality on the client-side. For that reason, the server-side setup guide is divided into two sections the _Common server-side setup_ and the _Development server-side setup_.

## Option 1: Common server-side setup

### 1. Installing the Application Function
The first component that we need to install is the **5GMSd Application Function (AF)**. The AF is a network function that forms part of the 5G Media Streaming framework as defined in TS 26.501. AF is a logical function which embodies control plane aspects such as provisioning, configuration, and reporting, among others. Such functions can be provisioned by the 5GMSd Application Provider using a RESTful HTTP-based API (M1d). Another RESTful HTTP-based configuration and reporting API (M5d) is exposed to 5GMS Clients.

The detailed installation guide for the AF can be found in the corresponding [Github repository](https://github.com/5G-MAG/rt-5gms-application-function). Note that for this tutorial we are following the [installation guide](https://github.com/5G-MAG/rt-5gms-application-function/wiki/Testing-as-a-Local-User#running) to run the AF as a local user. We will use the `m1-session` tool to create a provisioning session.

### 2. Installing the Application Server
Next, we need to install the **5GMSd Application Server (AS)**. The AS provides 5G Media Streaming services to a population of 5GMSd Clients. This logical function embodies the data plane aspects that deal with media content (for instance, a Content Delivery Network). The content is ingested (both HTTP push- or pull-based are supported) from 5GMSd Application Providers at reference point `M2d`. The content is distributed to 5GMSd Clients at reference point `M4d`, which supports standard pull-based content retrieval protocols (e.g. DASH).

The detailed installation guide for the AS can be found in the corresponding [Github repository](https://github.com/5G-MAG/rt-5gms-application-server).

### 3. Running the Application Server

Now start the AS 
````
sudo 5gms-application-server 
````

For additional options, refer to the [Wiki documentation](https://github.com/5G-MAG/rt-5gms-application-server/blob/main/docs/README.md#running-the-example-without-building).

### 4.  Running the Application Function
Now that we installed the AF and the AS we can configure the AF. A detailed configuration guide is available in the [Wiki documentation](https://github.com/5G-MAG/rt-5gms-application-function/wiki/Configuring-the-Application-Function) of the AF. 

#### Configuration of the AF
For this demo, we will run AF and AS on the same machine. As we want to access the `ServiceAccessInformation` via the `M5d` interface from our Media Session Handler running on an Android device we need to slightly modify the configuration. The goal is to expose the `M5d` interface via the IP address of our machine but have it running on a different port to not interfere with the default port of the AS (`Port 7777`). 

1. Open `~/rt-5gms-application-function/install/etc/open5gs/msaf.yaml`
2. Find the settings for `msaf:m5`
3. Replace the `addr` field with `0.0.0.0` and choose a different `port`. For instance:
````
msaf:
    m5:
      - addr: 0.0.0.0
      - port: 7778
```` 


#### Starting the AF

As we installed the AF as a local user we start it with the following command:
````
~/rt-5gms-application-function/install/bin/open5gs-msafd
````
#### Creating a content hosting configuration

There is a guide on how to test the AS with the AF in the [AS Wiki](https://github.com/5G-MAG/rt-5gms-application-server/blob/main/docs/README.md#testing-with-the-application-function). We are following the [Testing Guide](https://github.com/5G-MAG/rt-5gms-application-function/wiki/Testing-the-M1-Interface) to [create a provisioning session via M1](https://github.com/5G-MAG/rt-5gms-application-function/wiki/Testing-the-M1-Interface-on-v1.3.0).

First we create a new `json` file including our content hosting configuration.

Create a copy of the example file located in `~/rt-5gms-application-function/install/ContentHostingConfiguration_Big-Buck-Bunny_pull-ingest.json` and name it `ContentHostingConfiguration_Big-Buck-Bunny_pull-ingest_custom.json`

Open your copy and add an additional item `domainNameAlias` that points to the IP of your machine running the Application Server. This enables us to access the manifest and the media segments from our Android device later. Your `json` file should look like this:

````json
{
	"name": "AMP Demo Stream: Big Buck Bunny",
	"ingestConfiguration": {
		"pull": true,
		"protocol": "urn:3gpp:5gms:content-protocol:http-pull-ingest",
		"baseURL": "http://amssamples.streaming.mediaservices.windows.net/622b189f-ec39-43f2-93a2-201ac4e31ce1/BigBuckBunny.ism/"
	},
	"distributionConfigurations": [
		{
			"entryPoint": {
				"relativePath": "manifest(format=mpd-time-csf)",
				"contentType": "application/dash+xml",
				"profiles": ["urn:mpeg:dash:profile:isoff-live:2011"]
			},
			"domainNameAlias": "10.147.67.139"
		},
		{
                        "entryPoint": {
                                "relativePath": "manifest(format=m3u8-aapl-v3)",
                                "contentType": "application/vnd.apple.mpegurl"
                        },
                        "domainNameAlias": "10.147.67.139"
		}
	]
}
````



Create a single Provisioning Session 
````
~/rt-5gms-application-function/install/bin/m1-session new-provisioning-session -e MyAppId -a MyASPId
````

When everything worked as expected you should see a similar output when calling `~/rt-5gms-application-function/install/bin/m1-session list -v`:

````
475b5a60-e348-41ed-8eb5-fb69fa129c6e:
  Certificates:
  ContentHostingConfiguration:
    Not defined
````

Now we add our `ContentHostingConfiguration` JSON file using our `provisioningSessionId`

````
~/rt-5gms-application-function/install/bin/m1-session set-stream -p 475b5a60-e348-41ed-8eb5-fb69fa129c6e ~/5gmag/rt-5gms-application-function/examples/ContentHostingConfiguration_Big-Buck-Bunny_pull-ingest_custom.json
```` 

Calling `~/rt-5gms-application-function/install/bin/m1-session list -v` again the output should look like this:

````
475b5a60-e348-41ed-8eb5-fb69fa129c6e:
  Certificates:
  ContentHostingConfiguration:
    Name: AMP Demo Stream: Big Buck Bunny
    Ingest:
      Type: urn:3gpp:5gms:content-protocol:http-pull-ingest
      Pull Ingest?: True
      URL: http://amssamples.streaming.mediaservices.windows.net/622b189f-ec39-43f2-93a2-201ac4e31ce1/BigBuckBunny.ism/
    Distributions:
    - URL: http://10.147.67.139/m4d/provisioning-session-475b5a60-e348-41ed-8eb5-fb69fa129c6e/
      Canonical Domain Name: localhost
      Domain Name Alias: 10.147.67.139
      Entry point:
        Relative Path: manifest(format=mpd-time-csf)
        Content Type: application/dash+xml
        Profiles:
        - urn:mpeg:dash:profile:isoff-live:2011
    - URL: http://10.147.67.139/m4d/provisioning-session-475b5a60-e348-41ed-8eb5-fb69fa129c6e/
      Canonical Domain Name: localhost
      Domain Name Alias: 10.147.67.139
      Entry point:
        Relative Path: manifest(format=m3u8-aapl-v3)
        Content Type: application/vnd.apple.mpegurl
````

#### Creating a server certificate

Optionally you can now also [create server certificate](https://github.com/5G-MAG/rt-5gms-application-function/wiki/Testing-the-M1-Interface#server-certificates). For plain `http` based playback we can omit this step.

#### Checking the M5 interface
The complete documentation on how to test the M5 interface for AF versions 1.2.0 and above can be found [here](https://github.com/5G-MAG/rt-5gms-application-function/wiki/Testing-the-M5-Interface-on-v1.2.0)

What we will need on the client side later is the `ServiceAccessInformation`. This will be requested via `M5d` by our MediaSessionHandler. Since retrieving this information is done via a simple HTTP GET request, we can access the information directly in the browser. For that reason, call the following URL and replace `{provisioningSessionId}` with the corresponding value. For instance,

* `http://${msaf.m5.addr}:${msaf.m5.port}/3gpp-m5/v2/service-access-information/${provisioningSessionId}` 

becomes

* `http://192.168.178.55:7778/3gpp-m5/v2/service-access-information/a0b5a258-d5da-41ed-b62f-cdd2806778b0`

The output should look like the following:

````
{
	"provisioningSessionId":	"a0b5a258-d5da-41ed-b62f-cdd2806778b0",
	"provisioningSessionType":	"DOWNLINK",
	"streamingAccess":	{
		"mediaPlayerEntry":	"http://192.168.178.55/m4d/provisioning-session-a0b5a258-d5da-41ed-b62f-cdd2806778b0/BigBuckBunny_4s_onDemand_2014_05_09.mpd"
	}
}
````

### 4. Creating the required M8 information
In our client-side application we need some data to be provided via the `M8` interface. The concrete structure of this data is up to the application provider, in 5G-MAG we agreed on the following basic format:

````
{
  "m5BaseUrl": "http://someurl/3gpp-m5/v2/",
  "serviceList": []
}
```` 

We need to specify the `m5BaseUrl` and a list of services that corresponds to Service Access Information. Note: We could also omit the `locator` field as the URL to the `.mpd` file is also part of our `ServiceAccessInformation` and can be uniquely identified by its `provisioningSessionId`. However, in practice it is possible that the same `provisioningSessionId` maps to different `entryPoints` and also different `locator` attribute. 

In our case, the M8 information looks the following. Make sure to edit the content below and replace `m5BaseUrl` and `provisioningSessionId` as well as the `locator` attribute with the values from your `ServiceAccessInformation`. Then save the file as we will need it later when configuring the application on the client side.

````
{
  "m5BaseUrl": "http://192.168.178.55:7778/3gpp-m5/v2/",
  "serviceList": [
    {
      "provisioningSessionId": "a0b5a258-d5da-41ed-b62f-cdd2806778b0",
      "name": "Big Buck Bunny",
      "entryPoints": [
        {
          "locator": "http://192.168.178.55/m4d/provisioning-session-a0b5a258-d5da-41ed-b62f-cdd2806778b0/BigBuckBunny_4s_onDemand_2014_05_09.mpd",
          "contentType": "application/dash+xml",
          "profiles": []
        }
      ]
    }
  ]
}
````

## Option 2: Server-side development setup
For development purposes, it can be useful to mock the functionality of the AF and the AS. For that reason, 5G-MAG provides a [simple static webserver](https://github.com/5G-MAG/rt-5gms-examples/tree/main/express-mock-af). The server basically contains two endpoints to query `M8` information and the corresponding `ServiceAccessInformation`. The assets that are linked on the webserver are pointing to third-party CDNs. However, it would also be possible to add media content to the webserver in the `public` folder and thereby simulate a local Application Server.

### 1. Configure the webserver
Open `/express-mock-af/routes/m8.js` and adjust the `m5BaseUrl` to point to your machine.

### 2. Starting the webserver


Navigate to the root folder of the server and start it:

````
cd express-mock-af
npm start
```` 

# Client-side setup
Not that we have the server-side setup in place we can focus on the client side. We need to install four components (two libraries, two Android applications) for the end-to-end setup.

## 1. Installing the 5GMS Common Android Library
The [5GMS Common Android Library](https://github.com/5G-MAG/rt-5gms-common-android-library) is an Android library that includes models and helper classes used within the different client-side Android applications such as the 5GMS Aware Application, 5GMS Media Stream Handler and the 5GMS Media Session Handler. 

The installation guide can be found in the [Readme](https://github.com/5G-MAG/rt-5gms-common-android-library#readme) of the project. Note that you need to publish the library to a local maven repository as described in the installation guide. 

## 2. Installing the 5GMS Media Stream Handler
The [5GMS Media Stream Handler](https://github.com/5G-MAG/rt-5gms-media-stream-handler) is an Android library that includes the [ExoPlayer](https://github.com/google/ExoPlayer) as a dependency. The 5GMS Media Stream Handler implements an adapter around the ExoPlayer APIs to expose TS.26.512 M7d interface functionality. Moreover, a MediaSessionHandlerAdapter establishes a Messenger connection to the [Media Session Handler](https://github.com/5G-MAG/rt-5gms-media-session-handler). The 5GMS Media Stream Handler is included as an Android library by 5GMS Aware Application.

The installation guide can be found in the [Readme](https://github.com/5G-MAG/rt-5gms-media-stream-handler#readme) of the project. Note that you need to publish the library to a local maven repository as described in the installation guide. 

## 3. Installing the 5GMS Media Session Handler
The [5GMS Media Session Handler](https://github.com/5G-MAG/rt-5gms-media-session-handler) is an Android application that implements functionality for 5G Media Streaming media session handling. It is implemented as an Android Messenger Service that communicates via Inter Process Communication (IPC) with other Android libraries and applications such as the Media Stream Handler and the 5GMS Aware Application.

The Media Session Handler communicates with the 5GMS Application Function via interface M5 to establish and control the delivery of a streaming media session in the downlink direction. In addition, the Media Session Handler exposes APIs via M6 to the 5GMS-Aware Application and to the Media Player (for downlink streaming).

The installation guide can be found in the [Readme](https://github.com/5G-MAG/rt-5gms-media-session-handler#readme) of the project.

## 4. Configuring and installing the 5GMS Aware Application
The 5GMSd Aware Application is an Android application that serves as a reference implementation for 5GMS downlink media streaming. It uses the [Media Stream Handler](https://github.com/5G-MAG/rt-5gms-media-stream-handle) for playback and communication with the [Media Session Handler](https://github.com/5G-MAG/rt-5gms-media-session-handler).

The 5GMSd Aware Application is an application in the UE, provided by the 5GMS Application Provider, that contains the service logic of the 5GMS application service, and interacts with other 5GMS Client and Network functions via the interfaces and APIs defined in the 5GMS architecture.

### 4.a Common Configuration 
The 5GMS Aware Application supports `m8` input via REST endpoints or local files. For that reason, a configuration file located in `app/src/main/assets/config.properties.xml` is used. It contains a list of the possible `m8` endpoints. Per default, a single 5G-MAG hosted endpoint is linked:

````
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
    <entry key="m85GMAGHost">https://rt.5g-mag.com/</entry>
</properties>
```` 

For our local AS and AF setup we first need to add a new local configuration file. In the `app/src/main/assets/m8` folder add a new `.json` file named `config_local_af.json`. Copy/paste the content that we created during the server-side setup into the file. For the common setup the content looked like this:

````
{
  "m5BaseUrl": "http://192.168.178.55:7778/3gpp-m5/v2/",
  "serviceList": [
    {
      "provisioningSessionId": "a0b5a258-d5da-41ed-b62f-cdd2806778b0",
      "name": "Big Buck Bunny",
      "entryPoints": [
        {
          "locator": "http://192.168.178.55/m4d/provisioning-session-a0b5a258-d5da-41ed-b62f-cdd2806778b0/BigBuckBunny_4s_onDemand_2014_05_09.mpd",
          "contentType": "application/dash+xml",
          "profiles": []
        }
      ]
    }
  ]
}
````

Finally add a new entry to the `app/src/main/assets/config.properties.xml` file. For the common server-side setup the file should look like this afterwards:

````
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
    <entry key="m8LocalAfAndAs">m8/config_local_af.json</entry>
    <entry key="m85GMAGHost">https://rt.5g-mag.com/</entry>
</properties>
````

### 4.a Development Configuration 
If you are using the development web server instead of the common AF and AS installation, simply open `app/src/main/assets/config.properties.xml` and uncomment the following two lines. These two local `.json` files correspond to the default configuration on the static webserver.

````
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
    <entry key="m8LocalSingleMedia">m8/config_single_media.json</entry>
    <entry key="m8LocalMultiMedia">m8/config_multi_media.json</entry>
</properties>
````

Navigate to `app/src/main/assets/m8` and adjust the IP address of the `m5BaseUrl` in `config_single_media.json` and `config_multi_media.json` to point to your local webserver.

As an alternative, you can also use the `M8` endpoint of the development web server. For that reason, uncomment the following line and replace the IP address with the IP address of your machine.

````
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
   <entry key="m8LocalDummyHost">http://10.147.67.179:3003/m8/</entry>
</properties>
````

### 4.b Installation
The installation guide for the 5GMS Aware Application can be found in the [Readme](https://github.com/5G-MAG/rt-5gms-application/tree/development/fivegmag_5GMSdAwareApplication) of the project.


## 5. Running the application
Now that we have performed all the required setup and configuration, we can finally start our client-side applications. Unlock your Android phone and start the `MediaSessionHandler` if it is not already running. Afterwards start the `5GMS Aware Application`. Select an `M8` entry from the dropdown and then select one of the available stream URLs. Next, click on _Start Playback_. The output should look like this:


<img width="403" alt="Bildschirm­foto 2023-04-11 um 15 28 45" src="https://user-images.githubusercontent.com/2427039/231178662-1ddcb7cb-36df-4b77-ba54-49f41cc869cb.png">

