Packet

    00 - type (0x00 read, 0x01 write)
    01 - (data size + 1) << 2 & has more
    02 - sequence number
    xx - data

(XX) Ack (has more = true)

    Empty packet - no more data

(XX) Request data (type = 0x01, has more = false, data size = yy.size + 4)

    00   - yy.length              // TODO: sum of yy and blob
    01   - unknown (0x00)         // TODO: second byte for length?
    yy   - proto message
    yy+1 - unknown (0x00)         // blob in write command

(XX) Response data (type = 0x00, data size = zz.size + 1)

    zz - blob

(ZZ) Blob data (sum of all blobs)

    01 - unknown (0x00)
    02 - unknown (0x00)
    aa - binary data or proto message
    aa+1 - unknown (0x00)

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