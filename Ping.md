Only sent by the server to check if the connection to the client is still available and alive. Identified by the `0x0c` opcode, it is a reliable packet that is imperative for the client to acknowledege. If the client repeatedly fails to acknowledge the packets, the server closes the connection with a Disconnect packet.

|Name|Type|Description
|--|--|--|
|Nonce|`uint16`|The acknowledgement identifier for the payload, the integer is in **Big Endian**.`

### Example parsing code
```js
const opcode = reader.uint8();

if (opcode === Opcode.Ping) {
    const nonce = reader.uint16BE();
}
```

### Example compose code
```js
writer.uint8(0x0c);
writer.uint16BE(nonce);
```

### Example packet
```
0000   0c 02 85                                          ...
```