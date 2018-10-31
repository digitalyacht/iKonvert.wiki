The gateway will be connected to a computer via USB and in order for the gateway to communicate with an application running on that computer, a number of Proprietary NMEA0183 sentences have been defined.

Sentences that only contain ASCII characters start with a **$** symbol and sentences that include the binary PGN data start with a **!** symbol.

To reduce serial data bandwidth, all received binary PGN data is encoded in base64, whilst all PGN data to be sent to the gateway by the app must be in HEX.

All sentences sent over USB **do not have** an NMEA0183 checksum, as the USB interface has its own CRC data integrity checks. In the future a Checksum ON/OFF setting will be implemented to allow ISO versions of the gateway to output a checksum.

#### 1        RX PGN Sentence

For each RX PGN received from the NMEA2000 network, the gateway will generate a mixed ASCII and base64 (PGN payload) sentence in the following format…

**`!PDGY,\&lt;pgn#\&gt;,p,src,dst,timer,\&lt;pgn\_data\&gt;<CR><LF>`**

Key

\&lt;pgn#\&gt;  = NMEA2000 PGN number between 0 and 999999

p  = Priority 0-7 with 0 being highest and 7 lowest

src  = Source Address of the device sending the PGN between 0-251

dst  = Destination Address of the device receiving the PGN between 0-255 (255 = global)

timer  = internal timer of the gateway in milliseconds 0-999999

\&lt;pgn\_data\&gt; = The binary payload of the PGN encoded in Base64

#### 4.2        TX PGN Sentence

For each TX PGN the application wishes to send on the NMEA2000 network, the app will send a mixed ASCII and HEX (PGN payload) sentence in the following format…

**!PDGY,\&lt;pgn#\&gt;,dst,\&lt;pgn\_data\&gt;**  **CR**** LF**

Key

\&lt;pgn#\&gt;  = NMEA2000 PGN number between 0 and 999999

dst  = Destination Address of the device sending the PGN between 0-255

\&lt;pgn\_data\&gt; = The binary payload of the PGN encoded in HEX (ASCII)

#### 4.3        Network Status Sentence

To provide the application with useful data about the NMEA2000 network, the gateway generates the following ASCII sentence (at 1Hz).…

**$PDGY,000000,29,12,7,12345678,12,31**  **CR**** LF**

      ^    ^   ^       ^            ^     ^

      1   2   3       4            5     6

Key

Field 1  = Bus Load between 0-99%

Field 2  = Frame Errors (not currently supported)

Field 3  = Number of Devices Live on network

Field 4  = Network Uptime in seconds

Field 5  = Gateway&#39;s CAN address

Field 6  = Number of Rejected TX PGN Requests

**NOTE** - A PGN number 000000 is used to identify this special network status data, which under normal circumstances would never be seen on an NMEA2000 network

The number of devices on the network is useful to monitor for changes in the network status, although all applications would benefit from maintaining their own NMEA2000 Device List. A change in the number of devices can be the trigger for your application to query the devices on the network.

You will need the Gateway&#39;s CAN Address so that your application can know which addressed PGNs are being sent to it and ignore addressed PGNs with a different destination address.

&quot;Rejected TX PGN Requests&quot; counter increments by 1 each time the application tries to transmit a PGN at a rate faster than the default/recommended update rate as defined by the NMEA2000 Appendix B. For instance, if the application tries to send compass heading at 12Hz the count will increase by two every second as the default/recommended update rate is 10Hz.

The Network Status Sentence is output at 1Hz and the gateway always outputs this Status message even when not on the bus. In this &quot;Off Bus&quot; situation the gateway outputs the sentence below, as an &quot;I&#39;m Alive&quot; type message so the application knows the gateway is powered up but not initialised…

**$PDGY,000000,,,,,,,**  **CR**** LF**

#### 4.4        Factory Reset Sentence

To reset the gateway to factory defaults, the app will send an ASCII sentence in the following format…

**$PDGY,N2NET\_RESET**  **CR**** LF**

A factory reset clears all settings, configurations and the TX/RX Lists.

#### 4.5        Set RX PGN List Sentence

To set the RX PGN List that the gateway will store and use, the app will send an ASCII sentence in the following format…

**$PDGY,RX\_LIST,xxxxxx,xxxxxx,xxxxxx,xxxxxx…….xxxxxx**  **CR**** LF**

#### 4.6        Set TX PGN List Sentence

To set the TX PGN List that the gateway will store and use, the app will send an ASCII sentence in the following format…

**$PDGY,TX\_LIST,xxxxxx,xxxxxx,xxxxxx,xxxxxx…….xxxxxx**  **CR**** LF**

#### 4.7        Initialisation Sentence

To Initialise the gateway (must be done before gateway goes on bus), the app will send an ASCII sentence in the following format…

**$PDGY,N2NET\_INIT,\&lt;mode\&gt;**  **CR**** LF**

Initialises the gateway and enables it to go on to the NMEA2000 network. Any setup/configuration of the Gateway, including TX and RX PGN lists must be done before the initialisation sentence is sent.

If the gateway&#39;s TX/RX PGN list is blank (default) just the mandatory TX and RX PGNs are enabled but if the TX/RX lists have PGNs in them, the gateway will use these lists when queried by another network device.

The \&lt;mode\&gt; field is used to tell the gateway to go in to a particular operating mode. Currently only two modes are defined &quot;NORMAL&quot; and &quot;ALL&quot;.

#### 4.8        Offline Sentence

To make the gateway go &quot;Off Bus&quot; so that the application can change its settings, the app will send an ASCII sentence in the following format…

**$PDGY,N2NET\_OFFLINE**  **CR**** LF**

#### 4.9        Gateway Setup Sentence

To setup the gateway with any required configuration settings, the app will send an ASCII sentence in the following format…

**$PDGY,N2NET\_SETUP,instance,address,baud,checksum, tbd,tbd**  **CR**** LF**

Key

Instance = Integer 0-9

Address = Integer 001-255

Baud  = Integer 4800-230400

Checksum = A = enabled V = disabled and default = disabled



#### 4.10        ACK Sentence

To tell the application that the last received sentence was successfully actioned, the N2Net gateway will send an ASCII sentence in the following format…

**$PDGY,ACK,message**  **CR**** LF**

Where &quot;message&quot; is the command that was successfully actioned. Below is a list of currently generated ACK messages;

$PDGY,ACK,N2NET\_RESET

$PDGY,ACK,RX\_LIST

$PDGY,ACK,TX\_LIST

$PDGY,ACK,N2NET\_INIT,ALL

$PDGY,ACK,N2NET\_INIT,NORMAL

$PDGY,ACK,PROD\_CONFIG\_SAVED

$PDGY,ACK,\&lt;pgn#\&gt;,\&lt;type\&gt;,\&lt;length\&gt;,\&lt;rate\&gt;

The last message is the one generated when the app sends a TX PGN command to the gateway. The ACK message repeats the PGN Number of the PGN sent, the type of transmission SF = Single Frame and FP = Fast Packet, length of PGN data payload in bytes and the Update Rate of the PGN in milliseconds i.e. time since App last sent this PGN.

#### 4.11        NAK Sentence

To tell the application that the last received sentence was not actioned, the N2Net gateway will send an ASCII sentence in the following format…

**$PDGY,NAK,error#,error\_text**  **CR**** LF**

The NAK sentence includes a numeric Error Code and the associated Error Text that the application will display i.e. &quot;Error 2 PGN not in TX List&quot;. The currently generated NAK messages are;

$PDGY,NAK,1,ALREADY\_INITIALISED

$PDGY,NAK,2,PGN\_NOT\_IN\_TX\_LIST

$PDGY,NAK,3,NOT\_INITIALISED\_YET

$PDGY,NAK,4,SERIAL\_NUMBER\_NOT\_PROGRAMMED

$PDGY,NAK,5,SERIAL\_NUMBER\_IS\_INCORRECT

The last two NAK messages are only generated in response to special commands used during production and should never be seen in normal operation.

If the application tries to send a PGN at an update rate faster than the rate recommended in the NMEA2000 specification, the gateway will not NAK the command, but it will reject that PGN transmission and increment its PGN rejection count by one. It is recommended that during app development, developers check the Network Status Message (see section 4.3) and ensure that their app is not creating any rejected PGNs.
