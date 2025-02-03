To develop Timelinize, you will need to compile from source.

First, clone the repository:

```bash
$ git clone https://github.com/timelinize/timelinize.git
```

# Requirements

Make sure the necessary **dev dependencies** are installed:


## [Go](https://go.dev/dl/)

Necessary for compiling the application.

Generic x64 Linux instructions (bash):

```bash
GO="$(curl -s https://go.dev/dl/?mode=json | grep -o 'go.*.linux-amd64.tar.gz' | head -n 1 | tr -d '\r\n' )"
wget "https://dl.google.com/go/$GO"
sudo tar -C /usr/local -xzf "$GO"
rm "$GO"
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

NOTE: Unless you're on Arch, do NOT use the distro-provided Go packages; they are often too old to be compatible.

## [libvips](https://www.libvips.org/)

For generating thumbnails and preview images.

This can usually be installed from your distro's package manager. You may need to install the `-dev` variant, for example:

```bash
$ sudo apt install -y libvips-dev
```
```bash
$ sudo pacman -S libvips
```

## [ffmpeg](https://www.ffmpeg.org/)

For processing videos.

```bash
$ sudo apt install ffmpeg
```
```bash
$ sudo pacman -S ffmpeg
```

Or, you can use [webinstall.dev](https://webinstall.dev/ffmpeg/) for easy installation regardless of platform.

## [libheif](https://github.com/strukturag/libheif)

To view/process HEIC/HEIF files (commonly from iPhones), libheif may be needed. We recommend this method of installing it on Ubuntu:

```bash
sudo add-apt-repository ppa:ubuntuhandbook1/libheif
sudo apt update
sudo apt install libheif-dev libheif1 -y
```

Arch:
```bash
$ sudo pacman -S libheif
```

## [uv](https://docs.astral.sh/uv/)

For semantic search.

Follow the very simple [install instructions on the `uv` documentation](https://docs.astral.sh/uv/getting-started/installation).

## [libsqlite3](https://www.sqlite.org/)

On some bare-bones distros, it may be necessary to install sqlite3 explicitly:

```bash
$ sudo apt install libsqlite3-dev
```

# Compile

To build from source, make sure the dependencies above are installed and configured correctly for your system. Then:

```bash
$ go build
```

or, to immediately run (useful for iterative development);

```
$ go run main.go
```

# Script for Windows + WSL

Alternatively, if you are on Windows with WSL, our community has contributed an all-in-one script you can run to get started with development. It has been verified to work for [Windows Store's Ubuntu 24.04.1 LTS WSL 2 distro](https://apps.microsoft.com/detail/9NZ3KLHXDJP5?hl=en-us&gl=US).

```bash
#!/bin/bash

set -e  # Exit on any error

# Define variables
REPO_URL="https://github.com/timelinize/timelinize.git"
INSTALL_DIR="$HOME/timelinize"
BIN_DIR="$INSTALL_DIR/.bin"
FINAL_BINARY="/usr/local/bin/timelinize"

echo "[+] Updating system and installing dependencies..."
sudo apt update
sudo apt install -y git make wget tar ffmpeg libvips-dev

echo "[+] Adding PPA for libheif..."
sudo add-apt-repository -y ppa:ubuntuhandbook1/libheif
sudo apt update

echo "[+] Installing libheif and libsqlite3-dev..."
sudo apt install -y libheif-dev libheif1 libsqlite3-dev

echo "[+] Installing Go..."
cd "$HOME"
GO="$(curl -s https://go.dev/dl/?mode=json | grep -o 'go.*.linux-amd64.tar.gz' | head -n 1 | tr -d '\r\n' )"
wget "https://dl.google.com/go/$GO"
sudo tar -C /usr/local -xzf "$GO"
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
export PATH=$PATH:/usr/local/go/bin  # Apply immediately
rm "./$GO"  # Cleanup

echo "[+] Cloning the repository..."
git clone "$REPO_URL" "$INSTALL_DIR"

echo "[+] Fixing permissions..."
sudo chown -R $(whoami):$(whoami) "$INSTALL_DIR"

echo "[+] Installing Zig (version 0.13.0)..."
wget https://ziglang.org/download/0.13.0/zig-linux-x86_64-0.13.0.tar.xz
tar -xf zig-linux-x86_64-0.13.0.tar.xz
sudo mv zig-linux-x86_64-0.13.0 /usr/local/zig
echo 'export PATH="/usr/local/zig:$PATH"' >> ~/.bashrc
export PATH="/usr/local/zig:$PATH"  # Apply immediately
rm zig-linux-x86_64-0.13.0.tar.xz  # Cleanup

echo "[+] Installing uv package manager..."
curl -fsSL https://astro-build.github.io/uv/install.sh | sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"  # Apply immediately

echo "[+] Building timelinize..."
mkdir -p "$BIN_DIR"
cd "$INSTALL_DIR"
GOOS=linux GOARCH=amd64 go build -o "$BIN_DIR/timelinize" -buildvcs=false

echo "[+] Moving binary to /usr/local/bin/..."
sudo mv "$BIN_DIR/timelinize" "$FINAL_BINARY"
sudo chmod +x "$FINAL_BINARY"

echo "[+] Installation complete! Verifying..."
timelinize --help

echo "Timelinize is successfully installed!"
```

# Makefile

A [community-maintained Makefile](https://github.com/timelinize/timelinize/blob/main/Makefile) installs all dependencies and cross-compiles to a single binary in the .bin folder (cross-compilation may not work from all platforms to all platforms due to external libraries):

```bash
$ make all
$ make run
```