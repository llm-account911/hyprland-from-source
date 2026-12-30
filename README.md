# Hyprland from source on Artix

Build instructions for Hyprland from source for the LiquidNix port on Artix Linux with dinit.

- **Target Hyprland commit:** `5e2143268398081cdd8f58f135f171b109afad65`
- **Target libinput release:** `1.33.0` (commit `751f0c43cdaffa6576601dfedc1e4fb389139745`)
- **Install prefix:** `/usr/local`
- **System integration:** `NO_SYSTEMD=ON`

> **Status:** libinput 1.33.0 and the dependency stack have built on Artix. Hyprland built and installed successfully after CMake's `pkgcfg_lib_deps_input` cache entry was overridden to `/usr/local/lib/libinput.so`. The `link.txt` check and pkg-config verification passed. The LiquidNix plugin built successfully, and the test LiquidNix login worked.
>
> Artix's packaged libinput may be older than the version required by the target Hyprland commit. This guide builds libinput 1.33.0 from source before configuring Hyprland.

## Before you start

- Make a snapshot or backup.
- Use an empty build directory.
- Do not mix headers or libraries from different Hyprland releases.
- Do not use the headers from the Artix `hyprland` package for this build.
- Do not use Artix's older libinput metadata for this build; step 3 installs libinput 1.33.0 under `/usr/local`.
- Start a fresh Bash shell. If you previously enabled exit-on-error, disable it once:

  ```bash
  set +e
  ```

- Run the commands in the same shell that will build everything.
- Do not paste `set -e` or `|| exit 1` into the interactive shell; either can close the terminal.
- If a step fails, stop and fix that step. Do not continue to later steps.
- Do not start the long Hyprland compilation until the `link.txt` check in step 5 passes.
- A correct pkg-config version does not prove that CMake or the linker will select that library.

## 1. Install base tools and required libraries

```bash
sudo pacman -Syu --needed \
  base-devel git cmake ninja pkgconf gcc lua python meson \
  cairo pango pixman wayland wayland-protocols \
  libdrm libxkbcommon libxcursor libzip librsvg \
  pugixml tomlplusplus libdisplay-info libei libudev hwdata \
  seatd iniparser abseil-cpp libffi readline \
  re2 muparser lcms2 libcanberra glib2 util-linux \
  libjpeg-turbo libwebp libpng giflib file \
  libglvnd mesa \
  libxcb xcb-util-errors xcb-util-renderutil xcb-util-wm xcb-util xcb-util-image \
  libevdev libwacom mtdev
```

Hyprland needs GCC 16 or newer, or Clang 19 or newer, with C++26 support. `hyprtoolkit-lua` also needs CMake 4.3 or newer and Lua 5.5 development files. libinput 1.33.0 needs Meson 0.64 or newer.

This package list does not install the packaged Hyprland library stack or systemd. The libinput source build in step 3 is required even if pacman installed a libinput package as a dependency of another package. Optional image-format packages such as `libheif` and `libjxl` can be added if you want those formats; they are not required for the basic build.

## 2. Select the `/usr/local` toolchain

Run these in the same shell that will build everything:

```bash
export PATH="/usr/local/bin:${PATH}"
export CMAKE_PREFIX_PATH="/usr/local${CMAKE_PREFIX_PATH:+:$CMAKE_PREFIX_PATH}"
export PKG_CONFIG_PATH="/usr/local/lib/pkgconfig:/usr/local/share/pkgconfig:/usr/lib/pkgconfig:/usr/share/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
export LD_LIBRARY_PATH="/usr/local/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LIBRARY_PATH="/usr/local/lib${LIBRARY_PATH:+:$LIBRARY_PATH}"
export LDFLAGS="-L/usr/local/lib${LDFLAGS:+:$LDFLAGS}"
export CMAKE_LIBRARY_PATH="/usr/local/lib${CMAKE_LIBRARY_PATH:+:$CMAKE_LIBRARY_PATH}"

mkdir -p "$HOME/src/hyprland-stack" &&
cd "$HOME/src/hyprland-stack"
```

`PKG_CONFIG_PATH` selects header and metadata locations. `CMAKE_LIBRARY_PATH` controls CMake's `find_library()` search and is required because pkg-config may omit `-L` flags for system directories. `LIBRARY_PATH` and `LDFLAGS` affect the linker invocation, while `LD_LIBRARY_PATH` affects only the build shell.

The system pkg-config directories are included explicitly so CMake can find installed packages such as `pugixml` and `tomlplusplus`.

Verify that pkg-config can see the required system packages before continuing:

```bash
pkg-config --modversion pugixml &&
pkg-config --modversion tomlplusplus
```

Each command must print a version. Also inspect the available Lua metadata:

```bash
pkg-config --list-all | grep -i lua
```

`hyprtoolkit-lua` requires exactly Lua 5.5. If no suitable Lua 5.5 development metadata is shown, install the Artix Lua 5.5 development package before continuing.

## 3. Build libinput 1.33.0 from source

Run this before building `aquamarine` or Hyprland, in the empty build directory created above. If a previous attempt left `libinput/build`, remove that generated directory before rerunning; do not delete the source checkout.

```bash
build_libinput() {
    if [ ! -d libinput/.git ]; then
        git clone https://gitlab.freedesktop.org/libinput/libinput.git libinput || return 1
    fi

    git -C libinput checkout 751f0c43cdaffa6576601dfedc1e4fb389139745 || return 1

    meson setup \
        --prefix=/usr/local \
        --libdir=lib \
        --buildtype=release \
        -Dtests=false \
        -Ddebug-gui=false \
        -Ddocumentation=false \
        -Dlua-plugins=disabled \
        libinput/build libinput || return 1

    ninja -C libinput/build || return 1
    sudo ninja -C libinput/build install || return 1
}

build_libinput &&
sudo ldconfig
```

Tests, the debug GUI, documentation, and optional Lua plugin support are disabled to avoid unrelated dependencies. Tablet (`libwacom`) and multitouch (`mtdev`) support remain enabled. Disabling libinput's optional Lua plugin support does not remove Hyprland's separate Lua 5.5 requirement.

Register `/usr/local/lib` with the dynamic linker so the login session does not select Artix's older `libinput.so.10`. This creates a new linker configuration file; it does not remove any Artix package.

```bash
printf '%s\n' '/usr/local/lib' | sudo tee /etc/ld.so.conf.d/00-liquidnix-local.conf
sudo ldconfig
```

Verify that pkg-config selects the source build, not Artix's older library:

```bash
pkg-config --modversion libinput &&
pkg-config --variable=prefix libinput
```

Expected output:

```text
1.33.0
/usr/local
```

If it prints `1.32.0` or `/usr`, stop and correct `PKG_CONFIG_PATH`. Do not build `aquamarine` or Hyprland against the older libinput.

Also verify that the installed library exports the API required by the target Hyprland commit:

```bash
nm -D /usr/local/lib/libinput.so.10.13.0 | grep libinput_device_config_tap_set_multi_finger_drag_enabled
```

The command must print the symbol with `LIBINPUT_1.33` versioning. If it prints nothing, stop; do not retry the Hyprland link.

Hyprland's CMake also requires `xkbcommon>=1.11.0`, `wayland-server>=1.22.91`, and `wayland-protocols>=1.49`. Check these before starting the long build:

```bash
pkg-config --modversion xkbcommon &&
pkg-config --modversion wayland-server &&
pkg-config --modversion wayland-protocols
```

If any version is too old, stop and install a newer package or use the known-good VM revisions. Do not continue with an older stack.

## 4. Define the CMake build functions

```bash
configure_cmake_project() {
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
        -DCMAKE_LIBRARY_PATH=/usr/local/lib \
        -DBUILD_TESTING=OFF "$@"
}

build_cmake_project() {
    local name=$1

    configure_cmake_project "$@" || return 1
    cmake --build "$name/build" --config Release -j"${JOBS:-2}" &&
    sudo cmake --install "$name/build"
}
```

The explicit `-DCMAKE_LIBRARY_PATH=/usr/local/lib` helps CMake's fallback library search, but it was not sufficient by itself. Hyprland also requires the `pkgcfg_lib_deps_input` cache override shown in step 5; `LDFLAGS` alone did not prevent CMake from selecting `/usr/lib/libinput.so`.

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

The order matters: libinput is already installed, `aquamarine` is built after it, `hyprtoolkit` requires `aquamarine`, and `hyprtoolkit-lua` requires `hyprtoolkit`. The `&&` chaining stops the sequence after a failure without closing the shell. If a step fails, fix that step and rerun it; do not skip it or continue with later dependencies.

## 5. Configure Hyprland, check the linker input, then build

Run this as one fail-fast chain. It configures Hyprland, prints the relevant linker inputs, and starts compilation only if `link.txt` contains `/usr/local/lib/libinput.so` and does not contain `/usr/lib/libinput.so`:

```bash
configure_cmake_project Hyprland 5e2143268398081cdd8f58f135f171b109afad65 \
  -DNO_SYSTEMD=ON \
  -Dpkgcfg_lib_deps_input:FILEPATH=/usr/local/lib/libinput.so &&
tr ' ' '\n' < Hyprland/build/CMakeFiles/Hyprland.dir/link.txt | grep -E 'libinput|libhyprland_lib|^-L' &&
! grep -q '/usr/lib/libinput.so' Hyprland/build/CMakeFiles/Hyprland.dir/link.txt &&
grep -q '/usr/local/lib/libinput.so' Hyprland/build/CMakeFiles/Hyprland.dir/link.txt &&
cmake --build Hyprland/build --config Release -j"${JOBS:-2}" &&
sudo cmake --install Hyprland/build &&
sudo ldconfig
```

The printed output must contain `/usr/local/lib/libinput.so` and must not contain `/usr/lib/libinput.so`. pkg-config may print only `-linput`; the `link.txt` file is the authoritative check for CMake's selected library. `CMAKE_LIBRARY_PATH` alone was insufficient in the failed build, so retain the `pkgcfg_lib_deps_input` override. If the chain stops before compilation, correct the CMake settings and rerun the complete block; do not use a stale `link.txt` file.

### Resume after the previous libinput link error

If you already built libinput and the dependency stack but received an undefined reference to `libinput_device_config_tap_set_multi_finger_drag_enabled`, do not rebuild libinput. Redefine the functions from step 4, apply the step 2 exports and step 3 linker configuration, and rebuild `aquamarine` with the new function:

```bash
build_cmake_project aquamarine 590a73b01c70973ca057046fc78aa47602858e89
```

Then rerun the complete step 5 block so Hyprland is reconfigured and checked before compilation.

## 6. Verify the installation

```bash
test -x /usr/local/bin/Hyprland &&
test -x /usr/local/bin/start-hyprland &&
pkg-config --modversion libinput &&
pkg-config --modversion hyprland &&
pkg-config --variable=prefix libinput &&
pkg-config --variable=prefix hyprland &&
pkg-config --cflags hyprland
```

Expected version and prefix output:

```text
1.33.0
0.57.0
/usr/local
/usr/local/include
```

The libinput version must be `1.33.0`, and Hyprland should report `0.57.0` for this target. The libinput prefix must be `/usr/local`; Hyprland's pkg-config prefix is `/usr/local/include`. The Hyprland cflags must include `/usr/local/include`; additional `/usr/include` entries for system dependencies are expected.

Run these checks with the step 2 exports active. If you opened a new shell, reapply those exports first; otherwise pkg-config may select Artix's older libinput and cannot find `/usr/local/share/pkgconfig/hyprland.pc`.

Check which libinput the Hyprland binary will load without the build shell's `LD_LIBRARY_PATH`:

```bash
env -u LD_LIBRARY_PATH ldd /usr/local/bin/Hyprland | grep '/usr/local/lib/libinput.so.10'
```

The command must print a line containing `/usr/local/lib/libinput.so.10`. If it prints nothing or shows `/usr/lib/libinput.so.10`, do not log in yet. Check the linker configuration and cache:

```bash
cat /etc/ld.so.conf.d/00-liquidnix-local.conf
ldconfig -p | grep libinput
```

After logging into Hyprland, run `/usr/local/bin/hyprctl version` inside that session. It must report the target commit:

```text
5e2143268398081cdd8f58f135f171b109afad65
```

## 7. Rebuild the LiquidNix plugin

With the environment from step 2 still active, copy the required shaders from upstream LiquidNix `v0.3.1` and rebuild the plugin:

```bash
cd "$HOME" &&
git clone --depth 1 --branch v0.3.1 https://github.com/LiquidNix/liquidnix.git liquidnix-upstream &&
cd liquidnix-artix-repo &&
mkdir -p prototype &&
cp -r "$HOME/liquidnix-upstream/prototype/glass_gpu" prototype/ &&
make -C hyprland/plugin -B
```

If `$HOME/liquidnix-upstream` already exists, skip its clone and start with `cd "$HOME/liquidnix-artix-repo"`. If the port checkout is missing, clone it first:

```bash
git clone https://github.com/llm-account911/liquidnix-artix-repo.git "$HOME/liquidnix-artix-repo"
```

The plugin Makefile uses `pkg-config` to obtain the Hyprland headers and `LIBRARY_PATH` for link-time library selection, so the environment from step 2 must still be active.

If you are using the packaged LiquidNix installer, its supported rebuild command is:

```bash
liquidnix plugin
```

Select **LiquidNix** at the login screen. Do not start Hyprland from inside Plasma.
