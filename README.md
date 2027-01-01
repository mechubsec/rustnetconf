<!-- mechub-version: v0.19.9 -->

<p align="center"><img src="docs/assets/mechub-mark.svg" width="64" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/core-axiom.svg">
    <img src="docs/assets/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

<h1 align="center">rustnetconf</h1>

<p align="center">
  <a href="https://crates.io/crates/rustnetconf"><img alt="rustnetconf version" src="https://img.shields.io/crates/v/rustnetconf.svg?label=rustnetconf&color=BA3909"></a>
  <a href="https://github.com/mechubsec/rustnetconf/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/mechubsec/rustnetconf/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-393834.svg"></a>
</p>

An async NETCONF client library for Rust, and `netconf`, a command-line tool that compares your saved configuration with a network device and applies the difference. It works with Junos and other NETCONF 1.0 and 1.1 devices. A change that isn’t confirmed in time is undone by the device itself.

## How to install

### Manual

You need Rust 1.89 or newer (from [rustup](https://rustup.rs)) and a C compiler.

For the command-line tool:

```bash
cargo install --locked rustnetconf-cli
netconf --version
```

For the library, in your own Rust project:

```bash
cargo add rustnetconf
cargo add tokio --features full
```

### With an AI agent

Paste this into your AI coding agent:

```text
Install the netconf command-line tool from https://github.com/mechubsec/rustnetconf.
It needs Rust 1.89 or newer and a C compiler. Tell me before you install either one.
Run "cargo install --locked rustnetconf-cli" and check it with "netconf --version".
Then run "netconf init" in a new folder and help me fill in inventory.toml.
Ask me for the device address, the username, the path to my SSH key and the
device's SSH host key fingerprint. Never ask me to paste a password or private key,
and don't use --insecure-accept-host-key.
Run "netconf plan" and explain the result. Don't run apply, confirm or rollback
until I approve it.
```

## How to use

### Command line

Run `netconf init` to create a project, then describe your device in `inventory.toml`:

```toml
[devices.spine-01]
host = "10.0.0.1:830"
username = "admin"
key_file = "~/.ssh/id_ed25519"
host_key_fingerprint = "SHA256:..."   # read this on the device itself
```

Put the configuration you want in `desired/spine-01/` as XML files, then:

```bash
netconf get spine-01        # show the running configuration
netconf plan spine-01       # show what would change
netconf validate spine-01   # have the device check it, without committing
netconf apply spine-01      # apply it; the device reverts if you don't confirm
netconf confirm spine-01    # keep the change
netconf rollback spine-01   # go back to the configuration saved before apply
```

| Flag | Use with | What it does |
|------|----------|--------------|
| `-C`, `--project-dir <path>` | before any command | Use a project in another folder |
| `--json` | `plan` | Print the changes as JSON |
| `-y`, `--yes` | `apply` | Skip the confirmation prompt |
| `--insecure-accept-host-key` | any command | Accept any SSH host key. For labs only |

You have 60 seconds to confirm by default. Change it with `confirm_timeout` under `[defaults]`.

### Library

```rust
use rustnetconf::transport::ssh::HostKeyVerification;
use rustnetconf::{Client, Datastore};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut client = Client::connect("10.0.0.1:830")
        .username("admin")
        .key_file("/home/admin/.ssh/id_ed25519")
        .host_key_verification(HostKeyVerification::Fingerprint("SHA256:...".into()))
        .connect()
        .await?;

    println!("{}", client.get_config(Datastore::Running).await?);
    client.close_session().await?;
    Ok(())
}
```

The [reference](docs/reference.md) covers editing configuration, jump hosts, TLS, notifications, connection pools, supported RFCs and security. The [examples](examples) folder has programs you can run.

## Version history

Versions and the features added in each one are in [CHANGELOG.md](CHANGELOG.md).

---

> **Unofficial / community project.** This is an independent project. It is not affiliated with, endorsed by, sponsored by or supported by Hewlett Packard Enterprise or Juniper Networks. Product names and trademarks belong to their owners and are used only to say what this software works with. For product support and licensing, contact the vendor.

<p align="center"><sub>a mechub project · <a href="https://github.com/mechubsec">github.com/mechubsec</a></sub></p>
