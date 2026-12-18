# Incorpus CLI for Homebrew

The native [Incorpus](https://incorpus.app) CLI runs on macOS and Linux, on both ARM64 and x86-64.

## Install

Review the [cask](Casks/incorpus.rb) before granting [Homebrew trust](https://docs.brew.sh/Taps). The trust command applies only to this cask.

```sh
brew tap srank-org/incorpus
brew trust --cask srank-org/incorpus/incorpus
brew install --cask srank-org/incorpus/incorpus
incorpus version
```

## Upgrade

```sh
brew update
brew upgrade --cask srank-org/incorpus/incorpus
incorpus version
```

The [latest release](https://github.com/srank-org/incorpus-cli/releases/latest) includes the native archives and [SHA-256 checksums](https://github.com/srank-org/incorpus-cli/releases/latest/download/checksums.txt). Both macOS builds are signed and notarized.
