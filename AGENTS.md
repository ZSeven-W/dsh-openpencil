# DSH OpenPencil workspace memory

- This repository is the correct **ZSeven-W/dsh-openpencil** plugin. Its vendored engine is **ZSeven-W/openpencil** (`vendor/openpencil`). It is not the unrelated upstream `open-pencil/open-pencil`.
- Design files are canonical **`.op`** documents; `.fig` from the wrong upstream is quarantined and not a deliverable.
- Native token work happens in `vendor/openpencil` (Rust). Local branch `feat/elf-v1.3-token-fixes@825ca3ea9` fixes native `fontFamily` string-variable resolution. Experimental `feat/token-numeric-refs@bc7a0e777` adds fontSize/cornerRadius/lineHeight but requires integration and full tests.
- Cargo: `CARGO_HOME=/Users/yun/Documents/deepseek-harness/default-workspace/.retest/cargo-home RUSTUP_TOOLCHAIN=stable cargo test …`.
- Never edit canonical deliveries or shared checkout concurrently; use subagent worktrees/scratch branches and integrate only tested commits.
- Correct-fork rendered PNGs and reports live in `.retest/`; installed app 0.9.4 is not authoritative for vendored 0.8.5.
