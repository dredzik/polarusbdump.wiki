Packet

    00 - type (0x00 read, 0x01 write)
    01 - data size << 2 & has more
    xx - data
    63 - 0x00 delimiter // TODO: check if this is really a delimiter
                        // when we recv packet, verify that max data size is 61 and not 62
                        // if not, drop the delimiter and increase max data size
                        // (I haven't met with request packet longer that 60 bytes)

(XX) Request data (type = 0x01, has more = false, data size = yy.size + 4)

    00   - unknown (0x00)         // TODO: sequence number?
    01   - yy.length              // TODO: sum of yy and blob
    02   - unknown (0x00)         // TODO: second byte for length?
    yy   - proto message
    yy+1 - unknown (0x00)         // blob in write command

(XX) Ack data (type = 0x01, has more = true, data size = 1)

    00 - sequence number (unsigned)

(XX) Response data (type = 0x00, data size = zz.size + 1)

    00 - sequence number (unsigned)
    zz - blob

(ZZ) Blob data (sum of all blobs)

    01 - unknown
    02 - unknown
    aa - binary data or proto message
    aa+1 - unknown

Protocol buffers

    message CommandMessage {
        required CommandType type = 1;
        required string path = 2;
    }

    enum CommandType {
        READ = 0;
        WRITE = 1;
        DELETE = 3;
    }


What if packet[2] is always a sequence number, and the size from packet[1] is to the end? Then we would have to include the delimiter (0x00) in the packet data. But maybe it is a part of the multipart message? If that would be so, we could split each packet[64] into header[3] and part[61]. 

header[] would consist of type, size, continuation and sequence number. part[] would always be at least one of size (for ACK message). But why? When I look into implementation then part[0] would be the message size. If ACK provides part[0] = 0x00 then everything works fine, because there is no message after this size.

Packet

    00 - type (0 read, 1 write)
    01 - part.size << 2 & hasMore
    02 - sequence number
    PP - part

ACK part

    00 -> message size (0x00)

PART part

    00 -> message size
    01 -> unknown (0x00)
    DD -> data
    DD+1 -> unknown (0x00)
    DD+2 -> unknown (?)