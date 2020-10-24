Payloads are packets that contain specific client or game information, either triggered by the client requesting a resource, e.g. The game list, or by new game data being received. Payload packets may either be unreliable, or reliable.

Reliable payloads require the client or server to acknowledge that the packet has been received. The sender will continue to send the packet until an acknowledgement has been received.
Unreliable payloads, however, don't require an acknowledgement, and are typically used for common and high-rate packets such as movement packets, where individual packets are not absolutely necessary, and the client is OK with missing out on one or two.

Reliable and unreliable payloads both follow a very similar structure, except that reliable payloads also carry a [nonce](https://en.wikipedia.org/wiki/Cryptographic_nonce) with them, used as an identification for the payload that the client must send back as an [acknowledgement](Acknowledgement) packet for confirmation.

Either the client or the server can send payload packets, although the structure of the payload may depend on where the payload is bound.

Unreliable payloads are identified by a `0x00` opcode, while reliable payloads are identified by a `0x01`.

#### Unreliable
|Name|Type|Description
|--|--|--|
|Length|`uint16`|The length of the data in this payload, except for the following payload identifier.|
|Payload ID|`uint8`|The identifier for this payload. Documentation for each payload ID is [described below](#payload-ids).|
|Data|`...`|The data for the payload.|

#### Reliable
|Name|Type|Description
|--|--|--|
|Nonce|`uint16`|The acknowledgement identifier for the payload, the integer is in **Big Endian**.
|Length|`uint16`|The length of the data in this payload, except for the following payload identifier.|
|Payload ID|`uint8`|The identifier for this payload. Documentation for each payload ID is [described below](#payload-ids).|
|Data|`...`|The data for the payload.|

### Example parsing code
```js
const opcode = reader.byte();
const reliable = opcode === 0x01;
const nonce = reliable ? reader.uint16BE() : null;
const length = reader.uint16LE();
const payloadID = reader.uint8();

switch (payloadID) {
	
}
```

### Example packet

# Payload IDs
## Host Game
### Client -> Server
Represents an intent to host a game. The server sends back the code of the created game if successful, or sends a Join Game Error payload if an error occurs.
|Name|Type|Description|
|--|--|--|
|Options|[Game Options](Game%20Options)|The options for hosting the game, e.g. max number of players, number of imposters, etc..|

#### Example packet
```
0000   01 00 02 2b 00 00 2a 02 0a 00 01 00 00 00 00 00   ...+..*.........
0010   30 40 00 00 80 3f 00 00 80 3f 00 00 34 42 01 01   0@...?...?..4B..
0020   02 01 00 00 00 02 01 0f 00 00 00 78 00 00 00 00   ...........x....
0030   0f
```

### Server -> Client
|Name|Type|Description|
|--|--|--|
|Code|[Game Code](Game%20Code)|The code for the newly created game.|

#### Example packet
```
0000   01 00 01 04 00 00 df 41 00 80                     .......A..
```