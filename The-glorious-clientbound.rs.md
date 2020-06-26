This massive collection of structs will give you the ability to send many types of packets found on the https://wiki.vg/Protocol. The format for the struct names is just `C + PACKET_ID + PACKET_NAME`. Each of these structures also have an implementation of the `encode` method.

Lets look at a snippet real quick:

```rust
pub struct C26JoinGame {
    pub entity_id: i32,
    pub gamemode: u8,
    pub dimention: i32,
    pub hash_seed: i64,
    pub max_players: u8,
    pub level_type: String,
    pub view_distance: i32,
    pub reduced_debug_info: bool,
    pub enable_respawn_screen: bool,
}

impl ClientBoundPacket for C26JoinGame {
    fn encode(self) -> PacketEncoder {
        let mut buf = Vec::new();
        buf.write_int(self.entity_id);
        buf.write_unsigned_byte(self.gamemode);
        buf.write_int(self.dimention);
        buf.write_long(self.hash_seed);
        buf.write_unsigned_byte(self.max_players);
        buf.write_string(16, &self.level_type);
        buf.write_varint(self.view_distance);
        buf.write_boolean(self.reduced_debug_info);
        buf.write_boolean(self.enable_respawn_screen);
        PacketEncoder::new(buf, 0x26)
    }
```
This is just one of many packets you can send. Explore `clientbound.rs` to see all the other types of packets.

Back to this example. You can see here that the struct has an implementation for the encode function. What happens when you call encode method is the many types such as `varint` and `boolean` and `long` etc.. get added onto a buffer. The buffer is passed into the constructor of the PacketEncoder. The encode method then returns a `PacketEncoder` which you can pass into the following function: 
```rust
pub fn send_packet(&mut self, data: &PacketEncoder)
```