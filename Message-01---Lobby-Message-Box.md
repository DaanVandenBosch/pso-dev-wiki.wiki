# Message 01 - Lobby Message Box

Direction: server -> client\
Versions: all\
Size: Depends on the size of the lobby message. FIXME: determine exact size (seems to need null terminator and rounding up to 4)

```c
struct gc_lobby_msg_box {
    dc_gc_header header;
    uint32_t unused;
    uint32_t serial_number;
    char8_t message[0];
};
```

```c
struct pc_lobby_msg_box {
    pc_header header;
    uint32_t unused;
    uint32_t serial_number;
    char16_t message[0];
};
```

```c
struct bb_lobby_msg_box {
    bb_header header;
    uint32_t unused;
    uint32_t serial_number;
    char16_t message[0];
};
```