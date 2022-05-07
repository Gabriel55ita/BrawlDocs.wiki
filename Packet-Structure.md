## Packet Structure

***

**Brawl Stars Packets follows this structure:**

| Packet ID | Packet Length | Packet Version | Payload |
| --------- | ------------- | -------------- | ------- |
| Short (16 bit) | Int (32 bit) | Short (16 bit) | Data |

***
### Crypto

Brawl currently use Pepper Crypto (tweetNaCl), before it used RC4.