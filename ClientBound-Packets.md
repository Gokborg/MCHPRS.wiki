```rust
pub struct C00Response {
    pub json_response: String,
}

pub struct C00DisconnectLogin {
    pub reason: String,
}

pub struct C01Pong {
    pub payload: i64,
}

pub struct C02LoginSuccess {
    pub uuid: u128,
    pub username: String,
}

pub struct C03SetCompression {
    pub threshold: i32,
}

pub struct C05SpawnPlayer {
    pub entity_id: i32,
    pub uuid: u128,
    pub x: f64,
    pub y: f64,
    pub z: f64,
    pub yaw: f32,
    pub pitch: f32,
    pub on_ground: bool,
}

pub struct C06EntityAnimation {
    pub entity_id: i32,
    pub animation: u8,
}

pub struct C0CBlockChange {
    pub x: i32,
    pub y: i32,
    pub z: i32,
    pub block_id: i32,
}

pub struct C0FChatMessage {
    pub message: String,
    pub position: i8,
}

pub struct C10MultiBlockChangeRecord {
    pub x: i8,
    pub y: u8,
    pub z: i8,
    pub block_id: i32,
}

pub struct C10MultiBlockChange {
    pub chunk_x: i32,
    pub chunk_z: i32,
    pub records: Vec<C10MultiBlockChangeRecord>,
}

pub enum C12DeclareCommandsNodeParser {
    Entity(i8),
    Vec3,
    Integer(i32, i32),
    Float(f32, f32),
    BlockPos,
    BlockState,
}

pub struct C12DeclareCommandsNode {
    pub flags: i8,
    pub children: Vec<i32>,
    pub redirect_node: Option<i32>,
    pub name: Option<&'static str>,
    pub parser: Option<C12DeclareCommandsNodeParser>,
}

pub struct C12DeclareCommands {
    pub nodes: Vec<C12DeclareCommandsNode>,
    pub root_index: i32,
}

pub struct C15WindowItems {
    pub window_id: u8,
    pub slot_data: Vec<Option<SlotData>>,
}

pub struct C19PluginMessageBrand {
    pub brand: String,
}

pub struct C1BDisconnect {
    pub reason: String,
}

#[derive(Debug)]
pub struct C1EUnloadChunk {
    pub chunk_x: i32,
    pub chunk_z: i32,
}

pub struct C21KeepAlive {
    pub id: i64,
}


pub struct C22ChunkDataSection {
    pub block_count: i16,
    pub bits_per_block: u8,
    pub palette: Option<Vec<i32>>,
    pub data_array: Vec<u64>,
}

pub struct C22ChunkData {
    pub chunk_x: i32,
    pub chunk_z: i32,
    pub full_chunk: bool,
    pub primary_bit_mask: i32,
    pub heightmaps: nbt::Blob,
    pub chunk_sections: Vec<C22ChunkDataSection>,
    pub biomes: Option<Vec<i32>>,
    pub block_entities: Vec<nbt::Blob>,
}

pub struct C23Effect {
    pub effect_id: i32,
    pub x: i32,
    pub y: i32,
    pub z: i32,
    pub data: i32,
    pub disable_relative_volume: bool,
}

