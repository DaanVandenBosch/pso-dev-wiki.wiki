# Message 01 - Lobby Message Box

Direction: server → client\
Versions: all\
Size: Depends on the size of the lobby message. FIXME: determine exact size (seems to need null terminator and rounding up to 4)

```c
struct gc_lobby_msg_box {
    uint8_t  hdr_type; // = 0x01
    uint8_t  hdr_flags;
    uint16_t hdr_size;
    uint32_t unused;
    uint32_t serial_number;
    char8_t  message[0];
};
```

```c
struct pc_lobby_msg_box {
    uint16_t hdr_size;
    uint8_t  hdr_type; // = 0x01
    uint8_t  hdr_flags;
    uint32_t unused;
    uint32_t serial_number;
    char16_t message[0];
};
```

```c
struct bb_lobby_msg_box {
    uint16_t hdr_size;
    uint16_t hdr_type; // = 0x01
    uint32_t hdr_flags;
    uint32_t unused;
    uint32_t serial_number;
    char16_t message[0];
};
```