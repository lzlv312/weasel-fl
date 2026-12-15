# How to Rime with Weasel

## Preparation

  - Install **Visual Studio 2022** or newer for *Desktop development in C++*
    with components *ATL*, *MFC*

  - Install dev tools: `git`, `cmake(>=3.25)`, `python(>=3)`,
    `clang-format(>=18.0.0)`

  - Download third-party libraries: `boost(>=1.83.0)`

Optional:

  - install `bash` via *Git for Windows*, for installing data files with `plum`;
  - install [NSIS](http://nsis.sourceforge.net/Download) for creating installer.

## Checkout source code

Make sure all git submodules are checked out recursively.

```batch
git clone --recursive https://github.com/rime/weasel.git
```

## Build and Install Weasel

Locate `weasel` source directory.

### Setup build environment

Edit your build environment settings in `env.bat`.
You can create the file by copying `env.bat.template` in the source tree.

Make sure `BOOST_ROOT` is set to the existing path `X:\path\to\boost_<version>`.

When using a different version of Visual Studio or platform toolset, un-comment
lines to set corresponding variables.

Alternatively, start a *Developer Command Prompt* window and set environment
variables directly in the console, before invocation of `build.bat`:

```batch
set BOOST_ROOT=X:\path\to\boost_N_NN_N
```

Initialize all nested librime dependencies and pinned plugins:

```batch
git submodule update --init --recursive
```

Build librime and install its headers, libraries, PDBs and OpenCC data into
the Weasel source tree. Run this in a *Developer Command Prompt* with CMake
and Python available. The default builds x64 and Win32; pass `x64` or `Win32`
to build only one architecture.

```batch
build-rime.bat
```

`build-rime.bat` applies the local patches in `patches\` and builds Lua,
Octagram and Predict. It does not reset the librime working tree, so resolve
any reported patch conflict manually after changing the librime revision.

### Build

```batch
cd weasel
build.bat data
build.bat weasel
```

To build Boost, data, Weasel and the installer (including ARM64 targets) in
one invocation, run `build.bat all` after `build-rime.bat`.

Voila.

Installer will be generated in `output\archives` directory.

### Alternative: using prebuilt Rime binaries

To download official prebuilt librime 1.18.0 files instead of building the
patched source, run:

```powershell
powershell .\get-rime.ps1 -use dev -tag 1.18.0
```

These binaries do **not** contain the local patches or necessarily the same
plugin set as `build-rime.bat`. If you already have another compatible prebuilt
copy, copy its `.dll`s / `.lib`s into `weasel\output` / `weasel\lib` and its
headers into `weasel\include`, then run `build.bat weasel`.

### Install and try it live

```batch
cd output
install.bat
```

