# Kova

<!-- project-family:start -->
> **Project family:** [Engineering Research](https://github.com/alvarovillalbaa#engineering-research) · **Area:** Systems
<!-- project-family:end -->

**Find your way through the Rust workspace.** Start with a change you want to make and identify the first two crates to read.

[Interactive example](docs/launch/index.html) · [Watch 30 seconds](docs/launch/demo.mp4) · [Five workflows](docs/launch/use-cases.md) · [Implementation notes](blockchain/README.md) · [Contribute](CONTRIBUTING.md) · [License](LICENSE)

[![Kova offline example showing read the node entry point](docs/launch/preview.png)](docs/launch/demo.mp4)

### Try the example

Download [index.html](docs/launch/index.html) with **Download raw file** and open it locally. Select **Read the node entry point**, then set **Reading order** to **Read next**. Follow the entry point into the runtime boundary. Save the example as JSON to inspect the inputs and result. The film shows this standalone example. No login, installation or API key is required.

An interactive source map of a scaffold. Each pair is a reading suggestion. No service is started and no protocol behavior is simulated.

### Get started

From the repository root, use Cargo with a Rust toolchain compatible with the workspace. This command builds the Rust workspace. Other services have separate prerequisites in the nested guide.

```sh
cargo build --manifest-path blockchain/Cargo.toml
```
