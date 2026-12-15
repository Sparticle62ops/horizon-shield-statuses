# RECEIPT: how `shield_statuses-1.0.0.hmod` was built

**Package:** `shield_statuses-1.0.0.hmod`, 10,911 bytes,
SHA-256 `bfda9862c3eb23c37c897bbc12c10b5d3211385e3b1b30738aca5ae3e3ffc25a`, unsigned,
pinned to Horizon `f00125f61f794aaa3d4e950d301f353b35b6ee3d`, mixins `e59da9094f0c2fdda6c627fe9eff22dec6a906f0`,
mod API 0.2, game 26.3.

**Source revision:** `main` at `607d52a3de49c47afce2b9a666ade468bfcb3652` (the commit whose tree this package ships).

**Toolchain:** rustc/cargo 1.99.1 (58cf8f9c3 2026-10-13), the SDK's pinned toolchain; the SDK staged
into `.horizon/sdk/api` at the pinned revision.

**Commands and result**

```text
cargo build -j 1   # BUILD_EXIT=0, Finished `dev` profile
cargo test  -j 1   # TEST_EXIT=0, 7 passed; 0 failed
```

Tests in the packaged `src/runtime.rs:190-266`:

```text
runtime::tests::cooldown_tracker_transitions
runtime::tests::enabled_shields_show_the_enabled_color
runtime::tests::interpolation_eases_from_disabled_to_enabled
runtime::tests::leaving_players_are_forgotten
runtime::tests::mod_off_means_no_tint_anywhere
runtime::tests::shown_players_gates_self_and_others
runtime::tests::static_disabled_color_when_interpolation_is_off
```

**Contents of the package** (SHA-256 of every file inside the archive):

| file | bytes | sha256 |
| --- | --- | --- |
| `Cargo.lock` | 15627 | `66ae62c65f1b457616d5c18f37f50fc4323c2cf85c80dd19a9da2744ecf038e1` |
| `Cargo.toml` | 337 | `4166eed8ba4677358dcb1e6c5a5be48b21b982fc3425d9f448a924c8815dbd9a` |
| `LICENSE` | 1086 | `1dd6006af4ae1077721df52e67a0e46cfc4164aa1dca8d7a5b8d80bd1d694b30` |
| `README.md` | 1933 | `66a646bf50ae2a64a0ee80353127ba4d936dcb812a8785384b4b18f49a48fca8` |
| `horizon-mod.toml` | 1987 | `fe94e82ae7980f46b08a64ae4d73805a899bae47e9a95ea3b7f7d0a982acdcfc` |
| `src/lib.rs` | 1417 | `7df7a6a838b832df9a7bee3740fbdf6beaafe5fe543f628b06e1a096c33e0527` |
| `src/runtime.rs` | 8969 | `84bb5b62c4c1d14ae217b2377386354487aff705cbfae6adb86474177d11b14a` |

The packaged `src/lib.rs`, `src/runtime.rs` and `Cargo.toml` are byte-identical to this tree at
`607d52a3de49c47afce2b9a666ade468bfcb3652` (verified after the build).
