## ByteStream

> ByteStream is a set of functions used by Brawl Stars to input/output a sequence of bytes (also called byte array). 
The class stores a **buffer**, an **offset** to the current byte written/read, used to index the buffer, a **bitOffset** to the current bit of a byte written/read, used by writeBoolean and readBoolean.
***

**Functions**
| Function Name |
| ------------- |
| ByteStream::destruct |
| ByteStream::isCheckSumOnlyMode |
| ByteStream::isByteStream |
| ByteStream::writeByte |
| ByteStream::writeBytes |
| ByteStream::writeBytesWithoutLength |
| ByteStream::writeBoolean |
| ByteStream::writeInt16 |
| ByteStream::writeInt24 |
| ByteStream::writeShort |
| ByteStream::writeInt |
| ByteStream::writeVInt |
| ByteStream::writeVLong |
| ByteStream::writeLongLong |
| ByteStream::writeString |
| ByteStream::writeFilteredString |
| ByteStream::writeStringReference |
| ByteStream::writeFilteredStringReference |
| ByteStream::readByte |
| ByteStream::readBytes |
| ByteStream::readBytesLength |
| ByteStream::readBoolean |
| ByteStream::readInt8 |
| ByteStream::readInt16 |
| ByteStream::readInt24 |
| ByteStream::readShort |
| ByteStream::readInt |
| ByteStream::readVInt |
| ByteStream::readVLong |
| ByteStream::readLongLong |
| ByteStream::readLong |
| ByteStream::readString |
| ByteStream::readFilteredString |
| ByteStream::readStringReference |
| ByteStream::readFilteredStringReference |

***

## ByteStreamHelper

> Helper functions for ByteStream.
***

**Functions**

| Function Name |
| ------------- |
| ByteStreamHelper::decompress |
| ByteStreamHelper::compress |
| ByteStreamHelper::readGlobalID |
| ByteStreamHelper::writeGlobalID |
| ByteStreamHelper::decodeLogicLong |
| ByteStreamHelper::encodeLogicLong |
| ByteStreamHelper::writeLogicLong |
| ByteStreamHelper::readBattlePlayerMap |
| ByteStreamHelper::writeBattlePlayerMap |
| ByteStreamHelper::encodeIntList |
| ByteStreamHelper::readIntList |
| ByteStreamHelper::writeIntList |
| ByteStreamHelper::readDataReference |
| ByteStreamHelper::writeDataReference |
