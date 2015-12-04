Polar M400 and V800 smart watch communicates over USB HID communication protocol. You can use any HID library that supports sending and receiving 64 byte reports with USB HID device. Polar uses those reports to send multipart messages. Messages are split into packets of 61 bytes (64 byte packet - 3 bytes for packet header). Every packet excluding the last one has to set the "more" flag to true. Every packet with "more" flag set to true must be acknowledged by other side of the communication by sending Ack packet, with the same sequence number as the original packet.

HID Packet 

    00 - type (0x00 read, 0x01 write)
    01 - (data size + 1) << 2 & more
    02 - sequence number
    xx - data

HID Ack 

    00 - type (0x00 read, 0x01 write)
    01 - 1 << 2 & 1 (0x05)
    02 - sequence number

(XX) Request data (type = 0x01, has more = false, data size = yy.size + 4)

    00   - yy.length              // TODO: sum of yy and blob
    01   - unknown (0x00)         // TODO: second byte for length?
    yy   - proto message
    yy+1 - unknown (0x00)         // blob in write command

(XX) Response data (type = 0x00, data size = zz.size + 1)

    00 - unknown (0x00)
    01 - unknown (0x00)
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