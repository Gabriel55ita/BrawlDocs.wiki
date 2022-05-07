## Packet Structure

***

**Brawl Stars Packets follows this structure:**

| Packet ID | Packet Length | Packet Version | Payload | Crypto |
| --------- | ------------- | -------------- | ------- | ------ |
| Short (16 bit) | Int (32 bit) | Short (16 bit) | Data | Bytes | 

***
### Crypto

Brawl currently use Pepper Crypto, before it used RC4 and TweetNaCl.