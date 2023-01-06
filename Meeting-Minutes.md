
## Next meeting
The next meeting will take place on August 12th 2022

### Dial-in data
Join Zoom Meeting
https://us06web.zoom.us/j/84503381433?pwd=RVViUGhDOXZyMlAyVHZXT0gycHp2QT09

### Acronyms
* Q = Question
* C = Comment
* A = Answer
* AI = Action Item

## Minutes 12.08.2022

### Participants
Frédéric Gabin,[ORS] Gokul Sani,Michal Bureš (CRa), David Waring,[ORS] Fabian Bottesch, Richard Bradbury# BBC, Klaus Kuehnhammer (Bitstem), Dev Audsin, John Elliott [BBC], Ivan Hassan [BBC], [ORS] Fabian Bottesch

### Slides
* https://member.5g-mag.com/wg/TF-RT/document/839

### Organization
* No questions
* Please reach out to us if you are planning a demo around the 5G-MAG Reference Tools @IBC
  * https://groups.google.com/g/5g-mag-reference-tools/c/PgvBzZ0-tzs

### Developers Update
* Local Seamless Switching
  * Working demo for IBC, some items left, see next steps 
  * Not heard back from Lars yet regarding new format of SA
* Hackathon
  * Current detailed state is not known, UPV currently on vacation, nobody available in August
  * Klaus implemented M2 interface
  * Jaime to discuss updates once he is back
* Ubuntu 22 problems
  * Might be some updates to Ubuntu available by now
  * Check again after IBC

### Discussion Items
* Mac support for MW might be possible, Klaus looking into this

## Minutes 22.07.2022

### Participants

[UPV] Jaime Sánchez Roldán, [5G-MAG] Jordi J. Gimenez, [Bitstem] Klaus Kuehnhammer, [ORS] Johann Mika, [Eurofins] Ben Smith, Christophe Burdinat (Ateme),John Elliott [BBC],[ORS] Fabian Bottesch,Shilin Ding,Kurt Krauss [Dolby],asankaralingam,Richard Bradbury, Daniel Silhavy

### Slides

* https://member.5g-mag.com/wg/TF-RT/document/829

### Notes

#### Organization

##### Target 2023

* Received spreadsheets from Orange, UC 4 and 16
* ORS: 12,13,14,22
* Q/A session in today's call

#### Workshops and Promotion

##### IBC Demo

* ORS
  * Transmitter and mobile 
  * Nakolos booth at Hall 7.P04
  * https://www.nakolos.com/
* 5G-MAG Demo at EBU booth
* List of 5G-MAG members that are Ref Tools for IBC Demos
  * Daniel: Reach out to Google Group
  * Jordi: To ask internally

##### Blog/Tutorials
* Easy entry point from the website to the Github Wiki
* Adjust seamless switching use case documentation
* Point to use case: https://github.com/5G-MAG/Documentation-and-Architecture/wiki
* Add quick start guide to tutorials section of the website

#### Developers Update

##### Reference Tools on Ubuntu 22

* Ben also checked build issue with the workaround and seems to work fine
  * SSL issue
  * Difference in configuration file of 3.0.2
  * Good idea to use preprocessor
  * Similar warnings in the modem
* Daniel: Fix wrong link in rt-libflute
* Daniel: Fix wrong link in ffmpeg example
* Daniel: Add clang-tidy config to rt-mbms-modem

##### Hackathon / UPV Transmitter

* Jaime and Klaus working on transmitter
  * Jaime:
    * Working on the timing for the information to be transmitted
    * Physical layer of the transmitter
  * Klaus
    * Implement M1, M2 interface that is 3GPP compliant
    * When Rel.14 features is stable reach out to srsRAN developers again
      * Workshop together?
* Schedule
  * Majority of transmitter should be done until IBC
  * List of features would be helpful
    * Acknowledge the work

#### Other Items

* Find a place to expose the Information on the webpage
* Auxiliary tools on webpage? Supporting tools?

## Minutes 01.07.2022

### Participants

[5G-MAG] Jordi J. Gimenez, [UPV] Jaime Sánchez Roldán, [ORS] Johann Mika, [Eurofins] Ben Smith, R. MOULIN, Jacob Smith - DOLBY, Lars Oestreicher, Christophe Burdinat (Ateme), Klaus Kuehnhammer (Bitstem), [IDTOLU] Luis Felipe Ariza Vesga (Luis Felipe Ariza Vesga), Benoit Leteneur - Dolby (Benoit LETENEUR), Thomas Stockhammer, Kurt Krauss [Dolby], Michal Bureš (CRa), Francesc Mas (CCMA), aaron, Richard Bradbury, Shilin Ding (shilin ding), FRANCESC MAS (CCMA), Chandu, Romain Bouqueau, Johann Mika, Daniel Silhavy

### Slides
* https://member.5g-mag.com/wg/TF-RT/document/788
* Dolby: https://member.5g-mag.com/wg/TF-RT/document/805

### Notes

#### Organization
* Thomas
  * Can we provide the name, company as part of publishing the use cases
  * Would be good to understand where it comes from
* Jordi to share a folder on Causeway
* People who attended first call automatically registered for second call
* EBU 5G-MAG booth
  * Distribute information, cross promote
  * Saturday 10th in the morning a meet and greet
  * Announcement soon 
* Hackathon
  * 19.7 - 22.8
  * Jaime to join in Vienna 

#### Developers Update
no comments

#### Dolby: Cloud Content Creation Workflow
* Create configurations that are common in DVB etc
* Going to be made available to everyone who is a member of the 5G-MAG Ref Tools program
* Always provide mxf as an input
* Reach out to colleagues to get access
* Richard: Output files live in S3 buckets. Can point your tool at my own bucket?
  * Jacob: Currently coupled to Dolbys S3
* Thomas: How does it relate to 5G, 5G Media Streaming, Interfaces. Anything in relation to 5G
  * Kurt
    * Easy to access content and encode content. Easy to create more content for demonstration purposes.
    * Can create content compliant to 3GPP spec
    * Technically, cannot confirm CMAF compliance
  * Thomas: Promote, how does this relate to 5G streaming workflows. What part of the 3GPP system are we providing?
    * Kurt: Direct opportunity to create production-ready content
  * Thomas: No access beyond the GUI?
    * Kurt: Offering for folks to use mxf format. Just an offer for people to reach out and create content
* Klaus
  * From a developer's perspective: Very useful
* Reach out to Kurt,Jacob or Benoit to get access to the platform (see slides from Dolby for contact information)

#### Seamless Switching - Adjusted Service Announcement
* Richard: Compliance with Annex L. 
  * Daniel: Probably does not apply here because we want to switch between unicast and broadcast. Annex L forbids usage of <unicastAppService> element
* Lars
  * We have different profiles of SA
  * Customized profile for HLS streams 
  * Daniel to send SA to Lars for further discussion

#### Other Items
##### Flute library discussion
* Klaus: Integrating Raptor10 properly, we could use branch as a foundation
* Richard: DVB-NIP
  * IP based distribution map to DVB-S, DVB-C
  * Working on second version next
  * Synergy to reference tools?
  * Want to generate streams and test on the receiver side
  * Needs to comply with DVB native IP spec, which specifies Raptor10
* Klaus: Should be good enough for DVB use cases with external Raptor10 library
* Richard
  * Hot folder mechanism could be taken from rt-mbms-examples project
* Check Raptor10 license, MIT?
  * Compile when want to use it
  * Klaus: Keep compile time switch off per default 
* Reach out to DVB to align on next steps


## Minutes 10.06.2022

### Participants
Stefan Schinkel, Johann Mika (ORS), Jaime Sánchez Roldán, [Bitstem] Klaus Kuehnhammer, [Eurofins] Ben Smith, Jordi J. Gimenez (5G-MAG), Luis Felipe Ariza Vesga, asankaralingam, Christophe Burdinat (Ateme), Richard Bradbury, Kurt Krauss [Dolby], aaron
John Elliott (BBC), [ORS] Fabian Bottesch, Chandu, Daniel Silhavy

### Notes
#### Slides
* https://member.5g-mag.com/wg/TF-RT/document/749
* https://drive.google.com/drive/u/0/folders/1vPLiuMjxS1gFwSLfALb3RLxOogHrdoXM

#### Organization
* Jordi to add link to repos to website

#### Developers update
* Jaime shares the slides
  * FEDER european project
  * Experiment with different 5G use cases
  * Objective is to perform real scenario testing for 5G broadcast standard
  * Jaime to share the slides
  * Q: Klaus: Measurement receiver. R&S cannot decode PBCH?
    * Jaime: Yes, dont know why
  * Receiver performance: Block error rate in MBMS Modem
  * Jaime: Some delays due to multipath propagation?
* USD discussion (see slides)
  * Christophe: Check Annex L 2.5
  * Christophe: Section 5.5.3 of ETSI TS 103 720: "In order to support 5G Broadcast Service Announcement and User Services for 5G Broadcast, MBMS Profiles for MBMS User Services are defined in Annex L of ETSI TS 126 346 [8]." I would have expect a 'shall' here :)
  * Talk to Thomas and Thorsten in dedicated session focusing on our scenario
    * HLS stream, one media playlist available via broadcast, additional media playlists available via unicast

#### Issues

#### Other items

## Minutes 29.04.2022

### Participants
Romain Bouqueau, Jordi J. Giménez,Ben Smith [EDT],Luis Felipe Ariza Vesga ID:TOLU,john elliott [BBC],asankaralingam,Francesc Mas (CCMA S.A.),Thomas Stockhammer,Kurt Krauss [Dolby],[UPV] Jaime Sánchez Roldán, Daniel Silhavy

### Notes
#### Slides
* https://member.5g-mag.com/wg/TF-RT/document/724
* https://docs.google.com/presentation/d/13yPizSuGzHusCvmbpJYPm9uTlWRrN6Ew/edit?usp=sharing&ouid=117755619820925603825&rtpof=true&sd=true

#### Organization
* Thomas
  * Some things to be done before contributing but major step is done 
  * You can reach out to Thomas to clarify, legal 
* NAB 
  * Thomas
    * Certain amount of 5G tech presented at the convention
    * Rel.17 broadcast
    * Rohde & schwarz: Similar to what was shown on MWC
    * 5G based workflow, Edge processing
    * Discussions after presentation, people interested in checking our activities

#### Developers Update

##### UPV Transmitter
* Reworking general scheme and provide architecture update to the website. Encapsulate rt-tx-poc
* Jaime
  * Found error in transmitter, high bitrate works well now with the receiver
  * Required changes to the modem are added as a separate branch
  * Investigating problem with Soapy SDR and UHDs
  * Blog post of the exact features that were implemented in the transmitter

##### rt-mbms-example
* Francesc: Is CMAF (DASH+HLS) on the roadmap?
  * Daniel:
    * Yes should work out of the box, only problem might be DRM
    * CMAF: Hybrid format for both HLS and DASH
  * Jordi
    * Blog post implementing the different options would be good to have
* Kurt
  * HLS: Can you check if .ts segments are used or .mp4
    * Confirmed its .ts
* Add use case oriented documentation on Github

##### Other items
* Kurt
  * Current development is done on Linux, intention to move to Android?
    * Daniel: Focusing on Linux until more Android devices are available that support the releases we are targeting
  * Jordi:
    * Klaus looking into BoD right now, efforts from the community are always welcome
    * Android support for Rel.16 will take a while
    * If there are applications, opportunities to develop something on Rel. 12 this could be done earlier

## Minutes 08.04.2022

### Participants
Jordi J. Gimenez (5G-MAG), Johann Mika, Klaus Kuehnhammer, Ben Smith [EDT], [ORS] Fabian Bottesch, asankaralingam, Christophe Burdinat (Ateme), john elliott [BBC], Luis Felipe Ariza Vesga, Michal Bureš, Thomas Stockhammer, Romain Bouqueau, [UPV] Jaime Sánchez Roldán, Francesc Mas (CCMA S.A.), ShuChen-SJTU, Kurt Krauss [Dolby], Alessandro Lucco [RAI], Paul Higgs, shilin ding (shilding), Richard Bradbury, Daniel Silhavy

### Notes

#### Slides
* https://member.5g-mag.com/wg/TF-RT/document/711
* https://docs.google.com/presentation/d/1LM9VqG45wwGBdfoWxqRrHQHooyH5O3U6/edit?usp=sharing&ouid=117755619820925603825&rtpof=true&sd=true

#### Organization
No comments

#### UPV Transmitter
* Jaime doing the presentation
* Q: Felipe
  * When will this be released to the reference tools?
  * A: Release as part of the examples project before official release of rt-mbms-tx
* Added "nobuffer" flag to the ffplay call to reduce latency/buffer
* Transmission should also work over a larger distance
* Q: Christophe: Which northbound APIs are implemented by the transmitter for provision and ingestion? M2, M3, M1?
  * Johann, Jaime: PoC implementation, add interfaces later on
    * MBMS GW to eNB, probably M1 but not full interface
  * Not sure if spec compliant, use existing srsRAN APIs
  * Klaus: M1u layer might be used, very little control just data layer
* Q: Which version of the cor?
  * Using last version of srsRAN

#### Developers Update
No comments

#### Issues
* https://github.com/5G-MAG/rt-mbms-modem/issues/20
  * Michal: BladeRF gives better results
  * Will be closed
* https://github.com/5G-MAG/rt-mbms-modem/issues/21
  * Same observations with HackRF and BladeRF
  * Standard reception works
  * Problem occurs once files are recorded 
  * Would be nice to know if other people encounter similar issues, leave the thread open for now
* https://github.com/5G-MAG/rt-mbms-modem/issues/31
  * Jaime: Rel.16 CAS is implemented, some additional changes required. Notify in this ticket once done.
* https://github.com/5G-MAG/rt-mbms-modem/issues/32 - C: Michal & Klaus
  * Packet loss is not high
  * No packets lost in the interface as such
  * Wrong sequence number is detected by Wireshark, something blocked for a while. 
  * From a recording different packets are getting lost → transmitter is ok
  * No systematic problem in the receiver
  * From 4 services to 1, from HEVC to H.264, problem still remains
  * Something fills queue up and then empties: https://user-images.githubusercontent.com/1220339/159032980-15e6e5a2-620a-476b-acb8-83c7191b2f03.png
  * Maybe needs a bigger packet queue without being moved out by the TUN interface. 
  * Try to increase the transmit queue, Klaus to lookup how to do this
  * Same behavior on reference hardware
* https://github.com/5G-MAG/rt-mbms-modem/issues/33 
  * Currently, developing Rel.14
  * Ubuntu 20 dropped the packets
  * Solution is documented in the ticket
#### What to improve in the specifications to make it more developer friendly?
* Thomas
  * Old spec writing: 3GPP for media wrote specs with the idea that there is a full end client available
  * But nowadays, focusing on the consumption of devices, you have apps that are built on top. Second interop point: Underlying modem layer, IP layer, service layer, app layer
    * These interface need to be looked at interop 
    * Implementers of middleware
    * Implementers of applications
    * Improve the specifications for these developers
  * Can not always wait until Android supports a feature → Reference implementation
  * How can be build the specifications that they are usable for application and middleware developers
* Use case oriented documentation
  * Thomas: That should be done, this is sometimes forgotten 
* Jordi - C:
  * When looking at DASH, HLS, hybrid, what are the Annexes
  * You end up trying to find work items and change requests
  * If work item is large, then you are a bit lost unless there is a technical document
  * Somehow documenting the differences, pieces that come out of a work item. Have an overview of what is new.
* Thomas: Do we need API specs. If so how do you want 
  * Discuss to which degree this is useful
* Klaus: 
  * Recommendation for reading. Can be useful but lots of stuff to read.
  * Looking back the experience from implementing the receiver
    * zip files of Word documents with separate chapters, can be slow and hard to maintain
    * central repo that is full text searchable, many things are cross-referenced
  * Slow Word documents, searching is hard
  * Richard
    * Turned Word documents into pdfs
    * ETSI NWM
      * Move away from Word
      * Online platform, presumable search everything on this platform
  * Klaus
    * Couple together a platform that has all the files
    * Frequently looking at something that is from a different release
* Johann
  * Interactive specifications would be great: Popups, search
* Abbreviations are available:
  * TR 21905
  * https://webapp.etsi.org/Teddi

## Minutes 18.03.2022

### Participants
Johann Mika, Jordi J. Gimenez, Romain Bouqueau, Fabian Bottesch, shilding, Ben Smith,Michal Bureš, asankaralingam, Klaus Kuehnhammer, [NMHH] Tünde Kaufman, alessandro_lucco [RAI], Michal Bureš, Kurt Krauss [Dolby], Thomas Stockhammer, Christophe Burdinat (Ateme), Federico Maria Pandolfi [Rai], Daniel Silhavy

### Slides
* https://member.5g-mag.com/wg/TF-RT/document/683 
* https://docs.google.com/presentation/d/1ktDI6kEQPIVTT1jF7q6GVbjeFVNuSItp/edit?usp=sharing&ouid=117755619820925603825&rtpof=true&sd=true

### Notes

#### Organization
* Open Radio Suite - Workshop
  * Johann talked to srsRAN folks
  * Jordi talking to UPV for Open Air Interface
* Paper
  * Jordi to publish event news on NAB paper
  * Other paper NAB paper with Ateme 
    * https://nab22-nab22.cm.mapyourshow.com/1_0/session/view?eventid=147
    * https://nab22-nab22.cm.mapyourshow.com/1_0/session/view?eventid=146
#### MWC
* 5G Broadcast end-to-end demo
* Thomas -C:
  * Qualcomm reference device
  * Around 10 devices, prepared manually
  * Field trial will be started based on this
  * Demos coming up in spring: ESC
  * What is done in the reference tools is complementary
  * Showing receive from high-power high tower without any SIM cards
  * See: https://www.rohde-schwarz.com/us/about/news-press/all-news/first-end-to-end-live-5g-broadcast-streaming-to-smartphones-at-mwc-barcelona-2022-with-qualcomm-and-rohde-schwarz-press-release-detailpage_229356-1180480.htm
* 5G-MAG and Ateme met in person as well

#### Developers update
* Example Repository
  * Ben: Working on multiperiod example 
  * Decided to name it rt-mbms-examples

#### Issues
* Recording
  * https://github.com/5G-MAG/rt-mbms-modem/issues/21
  * No solution atm 
* Hack-RF synchronization
  * https://github.com/5G-MAG/rt-mbms-modem/issues/20
  * Ben has not achieved a better synchronization than this
  * Alessandro: Same issues with HackRF, prefer BladeRF
* Difference results with two BladeRF
  * Firmware?
  * Broken device?
* Rel-16 CAS support on rt-mbms-modem
  * https://github.com/5G-MAG/rt-mbms-modem/issues/31
  * Klaus:
    * Rel-16 not supported at the moment
    * Jaime has done something for the PBCH repetition
    * Is in the works by UPV
  * Daniel: Add hint to the sample files
* Missing packets on the output of modem
  * https://github.com/5G-MAG/rt-mbms-modem/issues/32 
  * Glitches in VLC player
  * Not tested with LimeSDR
  * Johann
    * Might be between core and transmitter
    * When ORS started, Core was far away, also had some problems there, some packets were lost.
    * Core next to mux for RTP, no issues then
    * Michal
      * Tried something like that, did not help
      * Recording on the transmitter side has packets that were missing on the first run
  * Klaus
    * Michal
      * Don't see any CRC errors
    * On file level everything should be ok
    * Gateway in the Modem that puts packet in the TUN interface
      * Maybe something going wrong here
    * One thing to try
      * Packetdump directly on the TUN interface on the receiving machine
      * TCP dump can dump packets that are readable via Wireshark
      * If they're also missing there, then we need to look into modem in RRC



## Minutes 25.02.2022

### Participants

Alvaro (UPV), [5G-MAG] Jordi J. Giménez, asankaralingam, [Bitstem] Klaus Kuehnhammer , [ORS] Johann Mika, Paul Higgs, [ORS] Fabian Bottesch, Federico Maria Pandolfi [Rai], [ORS] Fabian Bottesch, Aaron Montilla UPV, Kurt Krauss [Dolby], Christophe Burdinat (Ateme), john elliott [BBC],Daniel Silhavy

### Slides
* Call: https://docs.google.com/presentation/d/1FFyDXooIgsM2R0tELubIYUFb7kO65ew-/edit?usp=sharing&ouid=117755619820925603825&rtpof=true&sd=true
* Slides UPV: https://drive.google.com/file/d/1WQqTADbXww1vPR_DLoz0nYOav-lm_hnC/view?usp=sharing

### Notes

#### Organization

/

#### Developers update

/

#### Workshop
* Development of transmitter split into two phases
  * Goal: PoC transmitter in 5G broadcast
  * Phase 1: Update the libraries of srsRAN to rel-14 broadcast features
  * Transmitter around the corner, probably the work can be finished the week
  * Raptor Q
    * Integration of RaptorQ AL-FEC in the FLUTE transceiver
  * Q - Christophe: Integrating RaptorQ is FEC used ATSC, in 3GPP Raptor 10 is used?
    * Klaus has an implementation of Raptor-10
      * Did include some library found on Github, did kind of work but not production ready
      * Fork available on Klaus fork
    * Upcoming use cases will be on Raptor Q
    * Working on Klaus fork, separate branch 
      * MBMSTX branch
      * Heavily modified implementation of srsRAN
  * Focus on small groups worked really well this time

#### Discuss open issues, collect feedback and potential contributions
* HackRF
  * Klaus
    * AP Daniel: Documentation: Point out that SDR never has same capabilities as a real phone
    * For production: Many more optimizations regarding noise-canceling are required
    * Modem gives you some baseline
  * Johann
    * Never meant to be used for production
* Modem Service
  * Federico: Did not have time check this
  * Add to our installation to allow user to access USB
  * AP: Daniel: Add to installation guide
* AGC
  * Add this as a configuration option and add it as a checkbox to the rt-wui
  * Seem to work a lot better when not using AGC
  * Simple issue to get into the code
* RTP payload
  * Ringbuffer should be gone with modem 1.2.0 
  * 00000: srsRAN: Buffer overflows on the SDR level, Synchronization loss
  * Issue shall be created for further discussion

#### Any other item
* SA - Internal telco required

## Minutes 04.02.2022

#### Participants
John Elliott [BBC], Jaime Sánchez Roldán (UPV), Johann Mika, akram, Luis Felipe Ariza Vesga ID:TOLUl, Jordi J. Giménez, Álvaro Ibáñez Latorre (UPV), [RTÉ] Jim Higgins, Klaus Kuehnhammer [Bitstem] , Ben Smith [EDT], Aaron Montilla UPV , Michal Bureš, Tünde Kaufman, Alex Buchan (DTG), Song XU, Romain Bouqueau, Elfed Howells, Christophe Burdinat (Ateme), Juan Carlos Otero Castellar, Juan Caviedes, Kurt Krauss [Dolby], Michal Bureš, Thomas Stockhammer, Umesh Tallam (OptM Media), Subramanian S, Richard Bradbury (BBC), Francesc Mas (CCMA S.A.), alessandro_lucco [RAI], Federico Maria Pandolfi [Rai], Srinivasan, Juan Caviedes, OptM Admin, [ORS] Fabian Bottesch, T. Lohmar, Daniel Silhavy

### Slides
* https://member.5g-mag.com/wg/TF-RT/document/654
* https://drive.google.com/file/d/1jc6QDqnBfVxBCJB2qeoO58b8-QsYNzJr/view?usp=sharing

### Notes

#### Organization
No comments

#### Developers update

##### MW Test tool
* Ben Smith - C: This is a great contribution Daniel, thank you! I would like to offer my support for this work if possible.

##### Klaus Raptor10
* Issue a pull request
* Probably no license issues
* Aaron can do some checks as well

##### srsRAN/srsLTE Rebasing
* No new features most of the work on eNB side
* Merge before workshop
* Additional testing required
* Felipe - Q : Do you know if OBECA’s receiver of feMBMs in srsLTE works for 1.4 and 3 MHz of bandwidth?
  * 3MHz works we got samples for that
  * 1,4 MHz not tested, Felipe to test
* In theory: We could provide a PR back to srsRAN
* Jordi to reached out to srsRAN guys, no feedback yet
* Ben - C: Klaus, I am willing to support regression testing with srsRAN. I have a working srsrRAN NiB solution so can make comparisons I think.

##### Sample files
* New recording: 5MHz sample recording ORS, to be shared soon. Additional recordings to be done once possible. 
* Any other sample recordings are welcome

##### Repetition of PBCH 
* Jaime - C
  * Cleaning up the code, speak with Klaus about some issues
  * Repetition is implemented, as well as aggregation level 16
  * Would be good to merge against srsRAN changes
* Felipe - C
  * Maybe can make trip to Austria
  * Make some tests with srsRAN to understand the code 
  * Interested 1,4 MHz and 3MHz
* Klaus - C
  * Enabling modem to receive two streams 
  * @Daniel: Open issue 

#### Hackathon
* All looking forward to doing Hackathon in the summer

#### 5G-MAG - Internal member synchronization call
* No comments

#### Discuss open issues, collect feedback and potential contributions

##### rt-mbms-modem with HackRF One SDR 
* https://github.com/5G-MAG/rt-mbms-modem/issues/20
* Feedback in the issue, internal oscillator not stable enough
* Ben - C:
  * Using special internal device
  * HackRF is bad with the clock
  * Good fix is to use the external component linked in the issue
  * Oscillator can be bought on Amazon

##### Recording using rt-mbms-modem 
* https://github.com/5G-MAG/rt-mbms-modem/issues/21
* One issue with the Soapy SDR library, Klaus gonna check in the next days

##### 10MHz issue
* Alex Buchan (DTG) -Q:
  * Seems to resolve the problem 
  * Need a GPS antenna with the system?
  * Should be able to configure this in the config file
* Klaus -C:
  * BER is quite extensive
  * Un-defining this should save a lot of processor load
* Alex -C :
  * CRC errors
  * Klaus:
    * If losing too many MBMS frames trying to resync again
    * Take this offline to discuss details 
  * Silhavy, Daniel Create issue for bit error rate

#### Any other item
* Ben 
  * Share their results and documentation on existing issues

## Minutes 14.01.2022

### Participants

Klaus Kuehnhammer [Bitstem], Alessandro Lucco-Catello [RAI], Kurt Krauss [Dolby], [ORS] Johann Mika, [ORS] Fabian Bottesch, Jaime Sánchez Roldán (UPV), Romain Bouqueau [Motion Spell], [ORS] Stefan Babel, Aaron Montilla (UPV) (aaron), Federico Maria Pandolfi [Rai], Ali C. Begen# Ozu# TR, Michal Bureš, Jordi J. Gimenez (5G-MAG), John Elliott, Frédéric Gabin, [RTÉ] Jim Higgins, Elfed Howells, Richard Bradbury (BBC), Thomas Stockhammer, Alex Buchan (DTG), Alvaro (UPV), Rashmita Das, David Fernández Piñas, Luis Felipe Ariza Vesga, Daniel Silhavy [Fraunhofer FOKUS]

### Slides
* https://member.5g-mag.com/wg/TF-RT/document/637
* https://drive.google.com/file/d/1r6USokUzodEc7HfihRkyeU14ejPdmyTy/view?usp=sharing

### Notes

#### Abbreviations
* C: Comment
* Q: Question
* A: Answer
* AI: Action Item

#### Recap 2021

No comments

#### Developers update
* Jaime C: 
  * PBCH repetition done nearly 90 %, will update the issue as soon as its done.
  * No pull request so far.
* @Jordi AI: Action Jordi to contact guys from srsLTE, check how to align/leverage things

#### Hackathon
Please answer the Doodle poll if you are interested in participating: https://doodle.com/poll/v2trkuxmwqhp8rz3

#### Discuss open issues
* Michal - C: 
  *  Feedback: adapt software for HackRF for more precision, problems with HackRF in synchronization (BladeRF: works correctly)
  * Details: HackRF: 
    * Have not been able to synchronize the process, starts normally, SDR properties are shown but not able to synchronize. Alessandro Lucco is seeing similar issues, maybe after some tests next week Alessandro Lucco can report on it in the issue. 
    * Alex Buchan -C : BladeRF and HackRF: did not work similar experience; initially constellation diagram can be seen, lost synchronization; BladeRF will be tested next week in the lab.
    * Klaus - C:
      * Maybe hardware issues
      * Maybe connection loss
      * Going to put command line arguments to get more log output to see what goes wrong 
* Michal: C: struggling to synchronize for recordings
  * Recording using rt-mbms-mode,writing causes struggling
  * With reception only synchronization is working
  * AI: @Stefan and @Johann trying to reproduce using BladeRF
sample files problems (RTP): 5 MHz 1.25 kHZ SCS working; issues with 5 MHz and 7.5 kHz, 6, 7, 8 MHz, video is jerky
  * AI: @Michal to share problematic files
  * AI: @Daniel to reproduce
* Jaime Q: Rel16 Aggregation Level 16; can we change the value to Aggregation Level 8 
  * Johann - A: Can only switch between Rel 14 and 16 so not that easy to change

#### 5GMS over eMBMS – Next steps
* Thomas C: (i) Matrix reporting and (ii) 2 cases for hybrid operation (coverage extension and Broadcast on demand)
  * Thomas to share the latest version, Richard added some details on Github
  * https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI221283.zip
* C Richard: MSH do not need to talk to MBMS Client, the M5d in an additional field to ; how many packets are received by MBMS
  * Media player is (logical) always part of the client but does not necessarily been implemented, depending on the deployment (internal function calls, library, remote procedure call,…)
* C Daniel: in dash.js you can use the API and register for certain notification
* C Richard: might be separate process, library etc.
* Programming language:
  * C Klaus: open to suggestion for programming language
  * Q Richard: dash.js separately from MSH or both in one process?
    * A Klaus: Setup MSH as node.js service in background; easy to refactor along player
  * Q Richard: communication mechanism between process to talk to dash.js in separate browser?
    * A Klaus: Client to server can be REST. Server to client Websockets.
  * C Daniel: Node.js wants to talk to dash.js is more complicated, might use Websockets 
  * C Klaus: Client could expose websocket that browser sends event, but is basically initial idea
  * C Richard: not a bad idea to be portable for different OS and environments
  * C Thomas: if we get it done in JavaScript (APIs, security, communication protocol) than this also might work in lower implementation levels; do we want to run MSH in a browser? 
  * C Richard: MSH in same process (browser), M6 M7 specified in independent language, separate Node.js process, client-service subcode (?) extra work
  * C Daniel: libraries that convert Node.js code to Javascript code, Browserify
  * C Klaus: want to be as flexible as possible
  * C: Klaus will share insights when he started with implementation in Github

#### Any other item


## Minutes 10.12.2021

### Participants
5G-MAG Reference Tools (Jordi Gimenez), [Eurofins] Ben Smith, Jaime Sánchez Roldán (UPV), Daniel Silhavy, john elliott [BBC] (john elliott), Arivazhagan Sankaralingam, [Ateme] Christophe Burdinat, Stefan Schinkel,[ORS] Stefan Babel (Stefan Babel), Kurt Krauss [Dolby], [Bitstem/ORS] Klaus Kuehnhammer (Klaus Kuehnhammer), Tünde Kaufman [NMHH], Romain Bouqueau, [ORS] Fabian Bottesch, Stefan (PXI) (Stefan), Jaime Sánchez Roldán (UPV), Richard Bradbury (BBC), Jaime Sánchez Roldán (UPV), Thorsten Lohmar (Ericsson), Tünde Kaufman [NMHH], alessandro_lucco [RAI] (alessandro_lucco), Richard Bradbury (BBC), Thorsten Lohmar (Ericsson)

### Material
* Slides
  * https://member.5g-mag.com/wg/TF-RT/document/627
  * https://docs.google.com/presentation/d/1LKVnM9vnYyXX1XHA47EQhh5OUxONt1Iu/edit?usp=sharing&ouid=117755619820925603825&rtpof=true&sd=true 

### Notes

#### Agenda

-   Kurt

    -   Porting to Android?

        -   ORS looking into this

    -   Method to introduce new use cases 

        -   Add new issues

        -   Contextualize in terms of use cases

#### Developers update

##### ROUTE support for GPAC (Romain)

-   Implement as an alternative to FLUTE

-   Klaus to rebase onto seamless switching branch

-   Low latency support currently not available. GPAC has support for
    low latency. Might look into this next.

-   Missing piece: Service Discovery. Possibility to have a local
    announcement method. With GPAC Route implementation everything can
    run over IP

-   Q: Richard - When we build the project do we end up with giant
    binary? Is there some kind of build time configuration to add only
    ROUTE or FLUTE

    -   We can do this dynamically on runtime we could read from STP 

    -   C: Richard:

        -   Switch on build time turn off/on

        -   To avoid license issues as well

    -   Q: Richard How much GPAC is required for the binary

        -   A: Romain: Dynamic library, minimize size of the build is
            possible

    -   C: Klaus

        -   CMAKE switch to turn on/off FLUTE support and potentially
            exclude from build.

##### Support for Android

-   Q: Thorsten : Is the idea that for some demos that the client can
    work with Rel. 12?

    -   A: Klaus:

        -   Early stage, want to use existing chipsets so probably Rel.
            12 . 

        -   There is an Android MBMS API to receive files

        -   Not sure which devices can be bought

            -   Thorsten: Check system library and check for Qualcomm
                library

        -   Goal. Chipset that supports feMBMS

        -   Potentially ask Thomas Stockhammer?

-   C: Jordi: 

    -   Define what you expect from phone, library, application etc

    -   There is a benefit in splitting this

    -   Using srsRAN as it exists to test what is on top

    -   There may be some things that can be tested without having a
        full 5G system

-   C: Ben Smith

    -   Also very interested in the testing route

    -   srsRAN can be build running tests instead of running a radio
        interface

-   Q: Kurt : Media playback was outside in the current architecture.  

    -   C: Thorsten:

        -   Using a third party player currently not part of the 3GPP
            architecture

    -   C: Klaus:

        -   Integrated player is \"just\" a JavaScript library

    -   C: Richard:

        -   Current Architectural diagrams are more a high-level
            overview

        -   Good to have the discussion on the concrete implementation

#### Issue discussion

##### PBCH repetition

-   Jaime: Ongoing work

-   C: Stefan

    -   Switch CAS from Rel 14 to Rel 16. All Rel. 16 related features
        are switched on then

-   C: Jordi

    -   Given that srsLTE runs a whole Rel.14 eMBMS

    -   PPCH with aggregation level up to 8 would be there

#### 5GMS over eMBMS

-   Q: Richard on current architecture for seamless switching:

    -   What is the MBMS aware application in the current architecture?

    -   Looks like there is no real MBMS aware application at the moment

    -   Todo: Align the deployment with the architecture

-   C 5GMS over eMBMS

    -   Q: Richard: Excellent work. How are MSH and Media Player
        realized?

        -   Not discussed in detail

    -   C: Kurt

        -   Reuse existing components for MediaPlayer

    -   C: Klaus:

        -   Everything up for discussion especially in terms of porting
            the code

    -   C: Jordi:

        -   Align to latest version of SA4

        -   Separate call to discuss this

    -   C: Richard

        -   MediaServer part of the MBMS client is ok

        -   Move MediaServer slightly out of the MBMS Client



## Minutes 19.11.2021

### Participants
Jordi J. Gimenez (5G-MAG), Klaus Kuehnhammer (Bitstem / ORS) , Arivazhagan Sankaralingam, Daniel Silhavy, Jaime Sánchez Roldán (UPV), Romain Bouqueau, [Eurofins] Ben Smith, [ORS] Johann Mika,Thomas Stockhammer, Stefan Schinkel, [BBC] John Elliott, Alex Buchan (DTG), Lars Oestreicher, Louay Bassbouss (Fraunhofer FOKUS), [NMHH] Tünde Kaufman, Richard Bradbury (BBC), Alvaro (UPV), Stefan, Kurt Krauss [Dolby] (Kurt Krauss (Dolby)), Luis Felipe Ariza Vesga ID:TOLU, [RAI] Alessandro Lucco, Francesc Mas (CCMA S.A.), Federico Maria Pandolfi [Rai], Frédéric Gabi

### Material
* Slides
  * Google Drive: https://docs.google.com/presentation/d/1OYjJLp2FoJ416aPNToSOrs5lOqSy9T7Z/edit?usp=sharing&ouid=117755619820925603825&rtpof=true&sd=true
  * Causeway: https://member.5g-mag.com/wg/TF-RT/document/610 

### Acronyms
* Q = Question
* C = Comment
* A = Answer

### Notes

#### Introduction (Daniel Silhavy)
* No comments

#### Dynamic Switching (Klaus Kuehnhammer)
* 5G Broadcast Live stream coming in and being decoded
* FLUTE files received
* Modem process killed, switch to CDN
* Resume modem process, receives files from 5G-BC again
* ORS Transmitter and ORS CDN
* Custom header added to the http reply to indicate if 5G-BC or Unicast
* Q: Thomas Stockhammer - How is this managed in the middleware? Rewriting the manifest?
  * A: HLS playlist is modified, consolidate the playlists. Stripping last few segments to align BC and UC
* Q: Thomas Stockhammer - Is the player aware where it comes from?
  * A: If segment is in Cache from 5G Broadcast. Otherwise requested from CDN and put to the CDN
* Q: Thomas Stockhammer - Bandwidth measurement
  * A: Not sure
* C: Klaus
  * Ignoring the latest segments because of BC delay
* C: Richard
  * Adjust live edge depending on 5G Broadcast latency
* C: Louay
  * Minor change to hls.js required. Might use ServiceWorker
* C: Klaus
  * Using configurations options of hls.js to adjust segment downloader
  * Safari Type 1 playback should also work
* C: Klaus
  * Code requires some cleanup. How to combine MBMS streaming. How to manifest manipulation? Right now private fork.
* C: Klaus
  * Seamless switch between unicast and broadcast
  * Switch back is also working
  * Broadcast always preferred. Whenever something is missing then switch to CDN
* Q: Thomas: When a problem then download whole object, not just byte range
  * A: Yes, whenever cache missing then whole segment requested. Might be able to use range requests and chunked transfer encoding. 
* C: Klaus
  * Demo video already recorded 

#### IBC (Jordi Gimenez)
* Original plan was to show the demo at IBC
* IBC has been canceled
* Do something else
  * Video?
  * Webinar?

#### Issue Discussion (all)

##### ROUTE
* Work sponsored by Qualcomm
* Use ROUTE stack instead of FLUTE
* How to ideally do that?
* C: Klaus
  * Depending on differences between FLUTE/ROUTE separate library
* C: Richard
  * Common software path but different intellectual properties
* C: Ben
  * ROUTE in relation to GPAC code. GPAC supports ATSC 3.0 
* C: Romain
  * Different ROUTE support DVB, ATSC
* C: Ben
  * Willing to contribute to tests for ROUTE
* Todo Daniel Add project board

##### SDR Initialising
* Maybe two config files 
* Todo Daniel: Ask if works now

##### Physical Layer Measurement
* Contribution planed?
* Do not measure this at the moment, not as specific as this.

##### PBCH repetition
* Jaime: Looking at the code, trying to understand
* Alvaro:
  * Main idea is to work on the receiver Release 16
  * Telco with Klaus some weeks ago
  * First step is the PBCH
  * Second step: Subcarrier spacing
  * Working in parallel with the transmitter to have an end to end solution

##### 5GRAN

###### IDTOLU introduction (Luís Felipe Ariza Vesga)
* Laboratory focused on next generation research
* FeMBMS Rel 14 under testing in Tolú
* 5G Broadcast pilot in Colombia
* Receiver was using Intel architecture
* Want to move to srsRAN, srsLTE, OAI
* Receiver should be cheaper for the buyer, change to ARM architecture from Intel architecture
* OpenAir interface does not SIMD for ARM 
* Work by Alvaro and Jaime to extend from release 14 to release 16
* Q: Klaus - Why do you think OAI is faster than srsRAN
  * A: Luis - OAI does not perform better
  * A: Alvaro - srsRAN is better in terms of synchronization is better than srsRAN
  * C: Ben Align srsRAN with our fork. Looking into this a bit as well
  * C: Klaus: Obeca work was carried out in ARM. That did work, should probably still compile. Modem is very processor intensive. 4 cores at the limit. Moved to Intel because of performance on ARM.
* C: Jordi 
  * Some tools are public license. srsLTE/srsRAN still other license.
  * Any implementation with srsRAN, OAI has to work with other tools that are in place. People who do this have to make sure it runs with the other tools.
  * Ideal case components can be plugged in. Obviously integration effort required depending on the library.
* C: Alvaro
  * Stability and synchronization issues with OAI
* C: Jordi
  * IDTOLU and UPV talk to each other what they want to implement
* C: Alvaro
  * Release 16 transmitter. Should be outside of srsRAN code Will be tricky
* C: Ben
  * Want to help
* C: Klaus
  * Can help but limited time for implementation
* Q: Jaime - Updated compiler, build not working
  * A - Klaus : Update gcc version
  * Todo Jaime: Create an issue on Github
* Q: Jaime - srsLTE. Update to latest srsRAN version
  * A - Klaus: No plans yet, naming was changed. Automatic merge not possible, manual changes required
  * See: https://github.com/5G-MAG/srsLTE/issues/1

## Minutes 29.10.2021

### Participants 
Jordi J. Gimenez, Daniel Silhavy, Klaus Kuehnhammer, ShuChen-SJTU, Arivazhagan Sankaralingam, Kurt Krauss (Dolby), Romain Bouqueau, Thorsten Lohmar, 治平 夏, Jaime S. Roldán (UPV), Ben Smith (EDT), fgt, Johann Mika, Louay Bassbouss, Frédéric Gabin, Richard Bradbury, Stefan, Thomas Stockhammer, Christoph Tanzer (ORS, Tünde Kaufman, ZHANG Yu@ABS (ZHANG Yu), Gwendal Simon (Synamedia),Vishnu Ram, Frédéric Gabin, Song XU

### Material 
- Slides: 
  - Google Drive: https://docs.google.com/presentation/d/1TlmBkhg6eCXIvBRsCJ5qzgeod1X0nVIW/edit?usp=sharing&ouid=117755619820925603825&rtpof=true&sd=true
  - Causeway: https://member.5g-mag.com/wg/TF-RT/document/580

### Notes
* Q = Question
* C = Comment

* Daniel introduction and latest activities
* Johann going through the issues of the different projects
  * Middleware, Modem, WUI
  * Questions / Comments
    * Q: Richard: Different types of requests: Feature and use cases?
      * Add corresponding labels. 
      * Add project for specific use case
    * Q: Thomas: Can we do a prioritization of the different use cases?
      * Prioritize internally then open up for voting and share with community 
      * C: Jordi: Clarify with the people in the email thread
* IBC Demo
  * C: Thorsten: Focus on the broadcast part. Broadcast becomes available over time.
  * C: Jordi: Prepare material, map to real application. Multiple use cases possible. 
  * C: Thomas: We are doing too much, lots of different use cases. Focus on the open source part and that we build technical components.
  * C: Jordi: Main purpose is to promote activities
  * C: Jordi: Create a dedicated webpage for the IBC
* Discussion with Jaime Roldan (UPV)
  * Interested ALFEC implementation
    * Integrate in FLUTE library
    * Klaus to explain the relevant places in the code in a separate meeting
  * More interested in the receiver side, release 16 features
    * Subcarrier spacing
    * Johann to check the issue regarding the required frequency
    * PBCH repetition
  * Interested in the transmitter side
    *Jordi & Johann talked to BBC: srsLTE eNodeB. BBC missed last talk but want to contribute. Synergy here, Klaus to introduce code again.

## Minutes 08.10.2021

### Participants
Jordi J. Gimenez (5G-MAG) (5G Media Action Group), Alvaro (UPV), Daniel Silhavy, David Fernández Piñas, Ben Smith (EDT), UMESH TALLAM, Stefan Babel, Martin Holovlasky (KRONEHIT), Klaus Kuehnhammer, Christoph Tanzer (ORS) (Christoph Tanzer), Romain Bouqueau, Gerjo Bruntink (NPO), Louay Bassbouss (Fraunhofer FOKUS), [Eurofins] Ian Medland, Kurt Krauss (Dolby), Tünde Kaufman, Pierre Brétillon, Richard Bradbury (BBC), Thomas Stockhammer, Christophe Burdinat (ATEME), Gwendal Simon (Synamedia) (Gwendal Simon), cthienot, Federico Maria Pandolfi (Rai)

### Material
* Latest changes, architecture updates: 
  * Causeway Link: https://member.5g-mag.com/wg/TF-RT/document/559
  * Google Drive Link: https://drive.google.com/file/d/1MwaWquOw6WEh0vM_LAarXZ5EC90Xs8JG/view?usp=sharing  
* Code flow diagram: 
  * Causeway Link: https://member.5g-mag.com/wg/TF-RT/document/560
  * Google Drive Link: https://drive.google.com/file/d/1JjDFZ6xpG9vLbzVbfN_C3Krenjk2lrrt/view?usp=sharing

### Notes - Code overview
* Overall: From antenna to Big Buck Bunny
* SDR hardware, tested with BladeRF and LimeSDR
* If additional SDR cards are required a driver for SoapySDR is required
* MBMS Modem
  * SDR Reader
    * tune frequency 
    * take samples from the file and puts them in the ring buffer
  * Moving to srslte 
    * Request samples from srsUI
    * Does everything necessary in the time domain to get a synchronized frame from the hardware
    * Standard srsLTE impmentation did not know about MBMS cells
  * CAS / MBSFN Frame processor
    * Running in threads in parallel
    * Lots of changes to corresponding srslte functions
      * OFDM
      * CHEST
    * Channel Decoders
      * Return actual data 
    * RRC
      * Most of the things the RRC is doing is ignored
      * Activates Bearers in the RLC
    * ASN
      * Code generated automatically, tool not available
    * GW
      * Stick IP packets to the tunnel interface
* MBMS Middleware
  * Libflute as a submodule
  * Flute Receiver
    * Constructs ALC packet of the data
  * Creates an Encoding Symbol and gets that back
  * Sticks the encoding symbol to file
  * RESTful API
    * Returns files to the video player
  *  Middleware
    * Main control bit
    * Calls the model REST API
    * Check if FLUTE channel contains a Service Announcement that starts receiving the FLUTE session

### Discussion items / Questions
* Q: Do we branch changes to srsLTE back to the main branch
  * No, they did a rename in the meantime to srsRAN, but would be nice to have. Apply our changes on top of the srsRAN
* Q: Decode more than one FLUTE channel?
  * Yes, limited by CPU but no particular limitation
* Q: Why write own FLUTE library
  * Started using existing one. Main problem was the licensing, should be compatible with existing 5G-MAG licenses
  * All libraries went through file system, wanted to have all in memory with less copying as possible
  * Memory buffer in FILE object. Nothing is copied ever
  * Own library benefitial also for CMAF chunked low latency streaming
* Q: Is FLUTE library implementing old FLUTE version
  * Klaus: No large differences between version 1 and 2
  * MBMS spec reference old specs of FLUTE and ALC
* Q: No content encoding and forward correction FLUTE library
  * Yes, potential work item for the future
* Q: If libflute would receive FEC packets would it throw an exception
  * Yes, potential contribution
* Q: All changes on srsLTE documented?
  * Yes
* Q: Can we use srsRAN from the transmitter side against our version of srsLTE
  * Not sure, might work. 
  * Jordi, Klaus: To add information here
* Q: Are the BaseURLs prioritized?
  * No not yet, something in the DVB spec
* Q: Would make sense to add a document what could be done on application and what on player level
  * Separate between player and application code
* Q: Might it be useful to ServiceWorker 
  * Yes might be useful but needs to be aware of FLUTE decoded files
* Q: Can we setup an end-to-end workflow
  * Research and documentation what is needed first and what can be reused in terms of open source software
* Q: Is SAND DASH specific
  * No, SAND messages can be used for DASH and HLS.


## Minutes 17.09.2021

### Participants
Jordi J. Gimenez (5G-MAG), Daniel Silhavy (Fraunhofer FOKUS), Johann Mika (ORS), Klaus Kuehnhammer, Ali C. Begen (Comcast),kovacse,Álvaro (UPV) (Alvarito), Ben Smith (EDT), Joseph Collins [RTL NEWS], Richard Bradbury ,Stefan Schinkel, Bob Campbell (Eurofins Digital Testing), Kárpáti Rudolf, Romain Bouqueau, Thomas Stockhammer, Federico Maria Pandolfi (Rai), Jonas Beöczy, Christophe Burdinat (ATEME),  Ian Medland, Elfed Howells, Tünde Kaufman, Louay Bassbouss (Fraunhofer FOKUS), Alessandro Lucco - RAI, Veronica Maiello, Richard Bradbury, Francesc Mas, cthienot, Alvaro (UPV), Thorsten Lohmar (Ericsson), Martin Holovlasky (KRONEHIT), Jaime Sánchez Roldán (UPV), Alireza Erfanian, Christoph Tanzer (ORS) , john elliott

### Slides
https://drive.google.com/drive/u/0/folders/1YsYY8zkAvEEq2tapUNtYw9mUCnY8DuMI

### Notes
* Discussion which specifications to link on https://github.com/5G-MAG/Documentation-and-Architecture/projects .
  * Decided to link the ones that were used for implementation
  * Thorsten: Might be good to link 26348, currently only xMB stage 3 is linked
  * See: https://member.5g-mag.com/wg/TF-RT/wiki/48
* Discussion on the architecture illustrations
  * Separate illustration for 5G MS, 5G BC and hybrid approach
  * Consider splitting the diagrams up 
* Discussion if changes to the players (dash.js, hls.js) are required, especially for low latency
  * Ideally no changes to the player. Handling should be done in application
* 5GMS Client can use MBMS-API
* Next call on October 8th. Focus on
  * Your contributions: What do you want to contribute to the existing code? What are your plans for the upcoming weeks/month?
  * Concrete questions regarding the current code. You will have the chance to ask anything that is not clear to the head developers.
  * Quick code overview: The head developers will give a quick overview of the current code.
  * The architecture: We will enhance and improve our existing architecture diagrams and discuss them with you.