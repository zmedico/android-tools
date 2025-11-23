# Android Tools Agents

This directory contains agent configurations for the android-tools project to help with common development tasks.

## Available Agents

### Build Helper Agent

**File:** `build-helper.json`

The Build Helper agent assists with building, testing, and managing the android-tools project. It provides quick access to common operations without needing to remember specific command sequences.

#### Capabilities

- **Check build dependencies**: Verify that all required libraries and tools are installed on your system
- **Apply and manage patches**: Work with the patches required for standalone builds
- **Run builds with different compilers**: Test with both GCC and Clang
- **Verify vendor submodules**: Ensure all vendored dependencies are properly initialized
- **Generate source tarballs**: Create distribution-ready packages

#### Quick Commands

```bash
# Check if all dependencies are installed
# Verifies: libusb, PCRE2, protobuf, brotli, zstd, lz4, cmake, gcc, g++, go, perl

# Build with GCC (default)
mkdir -p build && cd build && cmake .. && make -j$(nproc)

# Build with Clang
mkdir -p build-clang && cd build-clang && CC=clang CXX=clang++ cmake .. && make -j$(nproc)

# Generate source tarball
mkdir -p build && cd build && cmake .. && make package_source

# List all patches
find patches -name '*.patch' | sort

# Verify submodules
git submodule status
```

#### Tools Managed

This agent helps build the following Android command-line tools:
- adb (Android Debug Bridge)
- fastboot
- mke2fs.android
- simg2img, img2simg, append2simg

#### Supported Platforms

The agent is tested on:
- OpenSUSE (Leap 15.3, Tumbleweed)
- Arch Linux
- Ubuntu 20.04+
- Alpine Linux

## Usage

The agent configurations can be used by IDE integrations or automation tools that support the Continue agent format. Each command in the agent can be executed directly or through a compatible interface.

## Contributing

When adding new agents:
1. Create a descriptive JSON file following the existing format
2. Document all capabilities and commands
3. Test on supported platforms
4. Update this README with agent details
