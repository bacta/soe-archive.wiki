```
enum UdpConnection::UdpPacketType {
  cUdpPacketZeroEscape = 0x0,
  cUdpPacketConnect = 0x1,
  cUdpPacketConfirm = 0x2,
  cUdpPacketMulti = 0x3,
  cUdpPacketBig = 0x4,
  cUdpPacketTerminate = 0x5,
  cUdpPacketKeepAlive = 0x6,
  cUdpPacketClockSync = 0x7,
  cUdpPacketClockReflect = 0x8,
  cUdpPacketReliable1 = 0x9,
  cUdpPacketReliable2 = 0xA,
  cUdpPacketReliable3 = 0xB,
  cUdpPacketReliable4 = 0xC,
  cUdpPacketFragment1 = 0xD,
  cUdpPacketFragment2 = 0xE,
  cUdpPacketFragment3 = 0xF,
  cUdpPacketFragment4 = 0x10,
  cUdpPacketAck1 = 0x11,
  cUdpPacketAck2 = 0x12,
  cUdpPacketAck3 = 0x13,
  cUdpPacketAck4 = 0x14,
  cUdpPacketAckAll1 = 0x15,
  cUdpPacketAckAll2 = 0x16,
  cUdpPacketAckAll3 = 0x17,
  cUdpPacketAckAll4 = 0x18,
  cUdpPacketGroup = 0x19,
  cUdpPacketOrdered = 0x1A,
  cUdpPacketOrdered2 = 0x1B,
  cUdpPacketPortAlive = 0x1C,
  cUdpPacketUnreachableConnection = 0x1D,
  cUdpPacketRequestRemap = 0x1E,
};
```
```
struct UdpConnection::UdpPacketConnect
{
  char zeroByte;
  char packetType;
  int protocolVersion;
  int connectCode;
  int maxRawPacketSize;
};
```
```
struct UdpConnection::UdpPacketConfirm
{
  char zeroByte;
  char packetType;
  int connectCode;
  UdpConnection::Configuration config;
  int maxRawPacketSize;
};
```
```
struct UdpConnection::Configuration
{
  int encryptCode;
  int crcBytes;
  UdpManager::EncryptMethod encryptMethod[2];
  int maxRawPacketSize;
};
```
```
struct UdpConnection::UdpPacketTerminate
{
  char zeroByte;
  char packetType;
  int connectCode;
};
```
```
struct UdpConnection::UdpPacketKeepAlive
{
  char zeroByte;
  char packetType;
};
```
```
struct UdpConnection::UdpPacketClockSync
{
  char zeroByte;
  char packetType;
  unsigned __int16 timeStamp;
  int masterPingTime;
  int averagePingTime;
  int lowPingTime;
  int highPingTime;
  int lastPingTime;
  __int64 ourSent;
  __int64 ourReceived;
};
```
```
struct UdpConnection::UdpPacketClockReflect
{
  char zeroByte;
  char packetType;
  unsigned __int16 timeStamp;
  unsigned int serverSyncStampLong;
  __int64 yourSent;
  __int64 yourReceived;
  __int64 ourSent;
  __int64 ourReceived;
};
```