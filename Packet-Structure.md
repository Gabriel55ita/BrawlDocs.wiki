## Packet Structure (PiranhaMessage)

**Brawl Stars Packets Header follows this structure:**

| Packet ID | Packet Length | Packet Version |
| --------- | ------------- | -------------- |
| Short (16 bit) | Int (24 bit) | Short (16 bit) |

Total Header Length: 7 (2 bytes of id, 3 bytes of length and 2 bytes of version).

***
### Crypto

Brawl currently use Pepper Crypto (modified tweetNaCl/sodium), before v7 it used RC4.

| Version | Encryption Algorithm |
| --------- | ------------- |
| v1-v6 | RC4 (or ARC4) |
| v7-current | PepperCrypto (based on tweetNaCl) |