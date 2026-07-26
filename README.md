# zola-indexing-build

Auto-built [Zola](https://github.com/getzola/zola) binaries with `indexing-ja` and `indexing-zh` features enabled, providing Japanese and Chinese search indexing support.

## How It Works

A GitHub Actions workflow runs daily to check for new [upstream Zola releases](https://github.com/getzola/zola/releases). When a new version is detected, it:

1. Clones the upstream Zola repository at the release tag
2. Builds with `cargo build --release --features indexing-ja --features indexing-zh`
3. Packages binaries for all major platforms
4. Creates a GitHub Release with the built artifacts

## Supported Platforms

| Platform | Target |
|----------|--------|
| Linux x86_64 (GNU) | `x86_64-unknown-linux-gnu` |
| Linux x86_64 (musl) | `x86_64-unknown-linux-musl` |
| Linux ARM64 | `aarch64-unknown-linux-gnu` |
| Windows x86_64 | `x86_64-pc-windows-msvc` |
| macOS x86_64 | `x86_64-apple-darwin` |
| macOS ARM64 | `aarch64-apple-darwin` |

## Manual Trigger

To manually build a specific version:

1. Go to the **Actions** tab
2. Select **Build Zola with Indexing Features**
3. Click **Run workflow**
4. Optionally specify a version tag (e.g., `v0.22.1`) or leave empty for latest

## License

This project only contains build automation. Zola itself is licensed under EUPL-1.2.
