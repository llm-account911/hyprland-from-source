# Hyprland from source on Artix

Build instructions for Hyprland from source for the LiquidNix port on Artix Linux with dinit.

- **Target Hyprland commit:** `5e2143268398081cdd8f58f135f171b109afad65`
- **Install prefix:** `/usr/local`
- **System integration:** `NO_SYSTEMD=ON`

> **Status:** This guide is reconstructed from Hyprland's source metadata and reference checkouts. It has not been validated as a complete end-to-end build on Artix. The dependency revisions are reference pins. If you have a known-good VM build log, use those revisions instead of mixing stacks.

## Before you start

- Make a snapshot or backup.
- Use an empty build directory.
- Do not mix headers or libraries from different Hyprland releases.
- Do not use the headers from the Artix `hyprland` package for this build.
- Start a fresh Bash shell. If you previously enabled exit-on-error, disable it once:
```bash
set +e
```
- Run the commands in the same shell that will build everything.

## 1. Install base tools and required libraries

```bash
sudo pacman -Syu --needed \
  base-devel git cmake ninja pkgconf gcc lua python \
  cairo pango pixman wayland wayland-protocols \
  libdrm libinput libxkbcommon libxcursor libzip librsvg \
  pugixml tomlplusplus libdisplay-info libei libudev hwdata \
  seatd iniparser abseil-cpp libffi readline \
  re2 muparser lcms2 libcanberra glib2 util-linux \
  libjpeg-turbo libwebp libpng giflib file \
  libglvnd mesa \
  libxcb xcb-util-errors xcb-util-renderutil xcb-util-wm xcb-util xcb-util-image
```

Hyprland needs GCC 16 or newer, or Clang 19 or newer, with C++26 support. `hyprtoolkit-lua` also needs CMake 4.3 or newer and Lua 5.5 development files.

The package list covers the libraries required by the pinned Hyprland and dependency CMake files. It does not install the packaged Hyprland libraries that this guide builds from source, and it does not install systemd.

Optional image-format packages such as `libheif` and `libjxl` can be added if you want those formats; they are not required for the basic build.

## 2. Select the `/usr/local` toolchain

Run these in the same shell that will build everything:

```bash
export CMAKE_PREFIX_PATH="/usr/local${CMAKE_PREFIX_PATH:+:$CMAKE_PREFIX_PATH}"
export PKG_CONFIG_PATH="/usr/local/lib/pkgconfig:/usr/local/share/pkgconfig:/usr/lib/pkgconfig:/usr/share/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
export LD_LIBRARY_PATH="/usr/local/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"

mkdir -p "$HOME/src/hyprland-stack" &&
cd "$HOME/src/hyprland-stack"
```

The system pkg-config directories are included explicitly so CMake can find installed packages such as `pugixml` and `tomlplusplus`.

Verify that pkg-config can see the required system packages before continuing:

```bash
pkg-config --modversion pugixml &&
pkg-config --modversion tomlplusplus &&
pkg-config --modversion lua5.5
```

Each command must print a version.

## 3. Build the dependency stack

Define the build function:

```bash
build_cmake_project() {
    local name=$1
    local revision=$2
    shift 2

    if [ ! -d "$name/.git" ]; then
        git clone --recursive "https://github.com/hyprwm/$name.git" "$name" || return 1
    fi

    git -C "$name" checkout "$revision" &&
    git -C "$name" submodule update --init --recursive &&
    cmake --fresh -S "$name" -B "$name/build" \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/local \
        -DBUILD_TESTING=OFF "$@" &&
    cmake --build "$name/build" --config Release -j"${JOBS:-2}" &&
    sudo cmake --install "$name/build"
}
```

Build the dependencies in this order, waiting for each command to finish successfully before running the next:

```bash
build_cmake_project hyprland-protocols 825b71324c8b1b49ef138d2e059e60c87bbe758c &&
build_cmake_project hyprwayland-scanner 1ba7873ea55660bb7ca84890ecfbc5c3f2ff8c36 &&
build_cmake_project hyprutils cb6e5ea7df73a64156641644539ff85a7677dd46 &&
build_cmake_project hyprgraphics ad5a2db6dee5d14d3e8d679f322b12fa36f40d3b &&
build_cmake_project hyprlang 732c3b20ee8765c4156a412d160e63b7e94d95f9 &&
build_cmake_project hyprcursor 58a95dfc176e00491314493ec7c83820bc7bc3ff &&
build_cmake_project aquamarine 590a73b01c70973ca057046fc78aa47602858e89 &&
build_cmake_project hyprwire f8353f1205872a13e44821e320c3fb0e76f198c4 &&
build_cmake_project hyprtoolkit 4565e18284ba3b28b4f5436a9c8e37f3751b0540 &&
build_cmake_project hyprtoolkit-lua 5f9dbf00cb23d17385a509cdd257ffca47a3132c &&
sudo ldconfig
```

The `&&` chaining stops the sequence after a failure without closing the shell. If a step fails, fix that step and rerun it; do not continue with later dependencies.

## 4. Build Hyprland

In the same shell, with `build_cmake_project` still defined:

```bash
build_cmake_project Hyprland 5e2143268398081cdd8f58f135f171b109afad65 -DNO_SYSTEMD=ON &&
sudo ldconfig
```

If the `Hyprland` directory already exists from an earlier attempt, the function checks out the target commit and reuses it. If you want a completely fresh source tree, use a new empty build directory instead.

## 5. Verify the installation

```bash
test -x /usr/local/bin/Hyprland &&
test -x /usr/local/bin/start-hyprland &&
pkg-config --modversion hyprland &&
pkg-config --cflags hyprland
```

The `pkg-config` output must refer to `/usr/local`, not `/usr`. After logging into Hyprland, `hyprctl version` must report the target commit:

```text
5e2143268398081cdd8f58f135f171b109afad65
```

## 6. Rebuild the LiquidNix plugin

From the LiquidNix port checkout, with the environment from step 2 still active:

```bash
make -C hyprland/plugin -B
```

The plugin Makefile uses `pkg-config` to obtain the Hyprland headers, so the environment from step 2 must still be active.

If you are using the packaged LiquidNix installer and its package-based Hyprland versions, its supported rebuild command is:

```bash
liquidnix plugin
```

Select **LiquidNix** at the login screen. Do not start Hyprland from inside Plasma.
