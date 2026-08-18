# oh-my-pi-darwin-x64-baseline

Prebuilt **baseline x86_64 macOS** binaries for [Oh My Pi](https://github.com/can1357/oh-my-pi) (`omp`), targeting older Intel Macs.

This repository distributes a **baseline `darwin-x64`** build of `omp` that avoids newer x86 instruction-set extensions such as AVX2. It is intended for Intel Macs with older CPUs that may not be supported by AVX2-optimized binaries.

## Install

Download the latest baseline binary from this repository’s Releases:

```sh
curl -fLO https://github.com/<owner>/oh-my-pi-darwin-x64-baseline/releases/latest/download/omp-darwin-x64-baseline
chmod +x omp-darwin-x64-baseline
sudo mv omp-darwin-x64-baseline /usr/local/bin/omp

omp --version
```

> Replace `<owner>` with the GitHub user or organization that owns this repository.

If macOS blocks the binary because it was downloaded from the internet, remove the quarantine attribute:

```sh
xattr -d com.apple.quarantine /usr/local/bin/omp
```

## Verify

A SHA-256 checksum is published with each release. You can verify the downloaded binary with:

```sh
shasum -a 256 omp-darwin-x64-baseline
```

Compare the output with the checksum in the release notes.

## Requirements

- macOS on an Intel x86-64 Mac
- Older Intel CPUs without AVX2 support are supported
- Works on newer Intel Macs as well

This build is **x86_64 only**. Apple Silicon Macs should use the official `darwin-arm64` build instead.

## Usage

Once installed, use `omp` exactly as the official build:

```sh
omp
omp -p "explain this repository"
```

Configuration, model providers, and documentation are the same as upstream Oh My Pi.

## Differences from official builds

- Only the native binary build target differs.
- This repository publishes a single baseline `darwin-x64` binary.
- No source changes, branding changes, or feature removals are applied.

For all documentation, see the upstream repository:

- [Oh My Pi](https://github.com/can1357/oh-my-pi)
- [omp.sh](https://omp.sh)

## Building from source

If you want to reproduce the baseline build yourself, follow the upstream development instructions and build the native addon with a baseline `x86_64-apple-darwin` target.

Full upstream build documentation is available at:

```text
https://github.com/can1357/oh-my-pi#development
```

## License

This project uses the same license as upstream Oh My Pi:

- [MIT License](https://github.com/can1357/oh-my-pi/blob/main/LICENSE)

© 2025 Mario Zechner  
© 2025-2026 Can Bölük

---

This repository is an independent binary distribution and is not officially maintained by the Oh My Pi project.
