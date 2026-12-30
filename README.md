# Hyprland from source on Artix

Instructions for building Hyprland from source for the LiquidNix port on Artix Linux with dinit.

> **Target Hyprland commit:** `5e2143268398081cdd8f58f135f171b109afad65`  
> **Install prefix:** `/usr/local`  
> **System integration:** `NO_SYSTEMD=ON`

This guide is reconstructed from source metadata and reference checkouts. It has not been executed on Artix. The dependency revisions are reference pins; use different revisions only if your known-good VM build used them.

## Before you start

- Make a snapshot or backup.
- Use an empty build directory.
- Do not mix headers or libraries from different Hyprland releases.
- Do not use the headers from the Artix `hyprland` package for this build.
- Run the build in a new shell or script with `set -e`, so a failed step stops the build instead of allowing later steps to fail with cascading errors.

## 1. Install base tools

```bash
sudo pacman -Syu --needed base-devel git cmake ninja pkgconf gcc lua pugixml tomlplusplus
```

Hyprland needs GCC 16 or newer, or Clang 19 or newer, with C++26 support. `hyprtoolkit-lua` also needs CMake 4.3 or newer and Lua 5.5 development files.

`pugixml` and `tomlplusplus` are required by the dependency stack. Install any other missing general development packages from Hyprland's [dependency list](https://wiki.hypr.land/getting-started/installation/#dependencies).

## 2. Select the `/usr/local` toolchain

Run these in the same shell that will build everything:

```bash
export CMAKE_PREFIX_PATH="/usr/local${CMAKE_PREFIX_PATH:+:$CMAKE_PREFIX_PATH}"
export PKG_CONFIG_PATH="/usr/local/lib/pkgconfig:/usr/local/share/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
export LD_LIBRARY_PATH="/usr/local/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"

mkdir -p "$HOME/src/hyprland-stack"
cd "$HOME/src/hyprland-stack"
```

## 3. Build the dependency stack

Start a new shell or script and enable fail-fast behavior:

```bash
set -e
```

Define the dependency build function:

```bash
build_dep() {
    name=$1
    revision=$2

    git clone --recursive "https://github.com/hyprwm/$name.git" "$name"
    git -C "$name" checkout "$revision"
    git -C "$name" submodule update --init --recursive

    cmake -S "$name" -B "$name/build" \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/local \
        -DBUILD_TESTING=OFF
    cmake --build "$name/build" --config Release -j"$(nproc)"
    sudo cmake --install "$name/build"
}
```

Build the dependencies in this order:

```bash
build_dep hyprland-protocols 825b71324c8b1b49ef138d2e059e60c87bbe758c
build_dep hyprwayland-scanner 1ba7873ea55660bb7ca84890ecfbc5c3f2ff8c36
build_dep hyprutils cb6e5ea7df73a64156641644539ff85a7677dd46
build_dep hyprgraphics ad5a2db6dee5d14d3e8d679f322b12fa36f40d3b
build_dep hyprlang 732c3b20ee8765c4156a412d160e63b7e94d95f9
build_dep hyprcursor 58a95dfc176e00491314493ec7c83820bc7bc3ff
build_dep aquamarine 590a73b01c70973ca057046fc78aa47602858e89
build_dep hyprtoolkit 4565e18284ba3b28b4f5436a9c8e37f3751b0540
build_dep hyprtoolkit-lua 5f9dbf00cb23d17385a509cdd257ffca47a3132c
build_dep hyprwire f8353f1205872a13e44821e320c3fb0e76f198c4
```

If a step fails, stop and fix that step. Do not continue with later dependencies. After fixing the problem, rerun from a clean build directory.

## 4. Build Hyprland

```bash
git clone --recursive https://github.com/hyprwm/Hyprland.git Hyprland
cd Hyprland
git checkout 5e2143268398081cdd8f58f135f171b109afad65
git submodule update --init --recursive

cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr/local \
    -DBUILD_TESTING=OFF \
    -DNO_SYSTEMD=ON

cmake --build build --config Release -j"$(nproc)"
sudo cmake --install build
sudo ldconfig
cd ..
```

## 5. Verify the installation

```bash
test -x /usr/local/bin/Hyprland
test -x /usr/local/bin/start-hyprland
pkg-config --modversion hyprland
pkg-config --cflags hyprland
```

The `pkg-config` commands must find the `/usr/local` headers and metadata. After logging into Hyprland, `hyprctl version` must report the same commit:

```text
5e2143268398081cdd8f58f135f171b109afad65
```

## 6. Rebuild the LiquidNix plugin

From the LiquidNix port checkout, with the environment from step 2 still active:

```bash
make -C hyprland/plugin -B
```

If LiquidNix is already installed, `liquidnix plugin` performs the matching rebuild.

Select **LiquidNix** at the login screen. Do not start Hyprland from inside Plasma.
