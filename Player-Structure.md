```rust
pub struct Player {
    pub uuid: u128,
    pub username: String,
    pub skin_parts: SkinParts,
    pub inventory: Vec<Option<ItemStack>>,
    pub selected_slot: u32,
    pub x: f64,
    pub y: f64,
    pub z: f64,
    pub last_chunk_x: i32,
    pub last_chunk_z: i32,
    pub yaw: f32,
    pub pitch: f32,
    pub flying: bool,
    pub sprinting: bool,
    pub crouching: bool,
    pub on_ground: bool,
    pub fly_speed: f32,
    pub walk_speed: f32,
    pub entity_id: u32,
    // Networking
    pub client: NetworkClient,
    pub last_keep_alive_received: Instant,
    last_keep_alive_sent: Instant,
    // Worldedit
    pub first_position: Option<BlockPos>,
    pub second_position: Option<BlockPos>,
    pub worldedit_clipboard: Option<WorldEditClipboard>,
}
```
To communicate with the player, you will need to use the 
```rust 
pub client: NetworkClient
```
Refer to the page "NetworkClient" for the methods.