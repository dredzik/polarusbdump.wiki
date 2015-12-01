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