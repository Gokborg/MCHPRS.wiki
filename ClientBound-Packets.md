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
