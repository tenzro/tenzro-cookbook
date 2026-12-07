# Rust: read the chain id and a balance

Connect the `tenzro-sdk` crate to the Tenzro network and read the chain id and an account balance.

```toml
[dependencies]
tenzro-sdk = { git = "https://github.com/tenzro/tenzro-sdk-rust" }
tokio = { version = "1", features = ["full"] }
```

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = tenzro_sdk::TenzroClient::new("https://rpc.tenzro.xyz").await?;
    let address = tenzro_sdk::Address::from_hex(
        "0x0000000000000000000000000000000000000000000000000000000000000000",
    )
    .unwrap();
    println!("{} {}", client.get_chain_id().await?, client.get_balance(address).await?);
    Ok(())
}
```

`TenzroClient::new` takes one endpoint: `https://rpc.tenzro.xyz` for the network, or the local chain `tenzro dev` serves. An address is 32 bytes (`0x` plus 64 hex characters).

## What was verified

Built from a clean project and run on 7 Dec 2026 against `https://rpc.tenzro.xyz`: it printed `13380 0`.

Source: [tenzro-sdk-rust README](https://github.com/tenzro/tenzro-sdk-rust#readme).
