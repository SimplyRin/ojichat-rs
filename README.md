# ojichat-rs
おじさんが LINE やメールで送ってきそうな文を生成する Rust ライブラリです。

```toml
[dependencies]
ojichat = { git = "https://github.com/SimplyRin/ojichat-rs" }
```

```rust
// 名前 (None ならランダム)、絵文字の数、句読点のレベル (0 なら挿入しない)
let text = ojichat::generate(Some("りん"), 4, 0);
println!("{text}");
```

## License
[MIT License](LICENSE.md)
