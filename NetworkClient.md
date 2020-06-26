Reference Player Structure first.

The important methods from Network Client are:
```rust
pub fn send_packet(&mut self, data: &PacketEncoder)
```
and
```rust
pub fn close_connection(&mut self)
```

Now I know what you're thinking, so how do I send a packet? Let me show you an example snippet: 
```rust
let player_abilities = C32PlayerAbilities {
                        flags: 0x0F,
                        fly_speed: 0.05 * speed_arg,
                        fov_modifier: 0.1,
                       }
                       .encode();
```
This is an example I pulled from the speed command. Check player abilities from https://wiki.vg/Protocol to understand why I put what I did. Just look for "Player Abilities" on the wiki. Ok so now your like, well where did this struct come from. Also what does that encode function do. Settle down now, I'll show you exactly where it came from. Please go to "The glorious clientbound.rs"