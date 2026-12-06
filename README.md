# nur-packages

**My personal [NUR](https://github.com/nix-community/NUR) repository**

<!-- Remove this if you don't use github actions -->

![Build and populate cache](https://github.com/CuSO4Deposit/nur-packages/workflows/Build%20and%20populate%20cache/badge.svg)

<!--
Uncomment this if you use travis:

[![Build Status](https://travis-ci.com/<YOUR_TRAVIS_USERNAME>/nur-packages.svg?branch=master)](https://travis-ci.com/<YOUR_TRAVIS_USERNAME>/nur-packages)
-->

[![Cachix Cache](https://img.shields.io/badge/cachix-cuso4d-blue.svg)](https://cuso4d.cachix.org)

## fcitx5-voice-input

A fcitx5 native addon with cloud (DeepSeek/OpenAI/Mistral/Volcengine) and
optional local sherpa-onnx ASR backends. Packaged from
[v0.8.0](https://github.com/devcxl/fcitx5-voice-input).

Two variants are exposed:

- `fcitx5-voice-input`: cloud only (`ENABLE_SHERPA_ONNX=OFF`). Smaller
  closure; no Qt, libarchive, or model installer.
- `fcitx5-voice-input-with-sherpa`: cloud plus local sherpa-onnx. Adds
  `sherpa-onnx`, `libarchive`, and the model installer.

`withGui = true` can be passed through `.override` to build the Qt model
manager plugin. It requires `withSherpa = true` to have any effect, because
upstream only builds the GUI when sherpa-onnx is enabled.

### NixOS

Add the package to the fcitx5 addon list; installing it into
`environment.systemPackages` alone is not enough, because fcitx5 needs the
package in its addon/data search paths:

```nix
i18n.inputMethod = {
  enable = true;
  type = "fcitx5";
  fcitx5.addons = [
    inputs.nur.packages.${pkgs.system}.fcitx5-voice-input
  ];
};
```

For a Wayland session, also enable the Wayland frontend if it is not already
on:

```nix
i18n.inputMethod.fcitx5.waylandFrontend = true;
```

No extra group membership or permission is needed. Recording goes through the
user's PipeWire/PulseAudio session.

After `nixos-rebuild switch`, restart fcitx5 (`fcitx5 -r -d`) and open
`fcitx5-configtool`. Uncheck "only show current language", search for
**Voice Input**, add it, then switch to it. Configure the DeepSeek API key via
the addon settings (gear icon) and dictate.

### Local backend and sherpa-onnx

The sherpa-onnx submodule recorded by upstream is fetched and pinned, but the
build intentionally uses nixpkgs' `sherpa-onnx` instead of compiling the
bundled tree. Upstream prefers the bundled submodule whenever
`third_party/sherpa-onnx/CMakeLists.txt` exists, so the derivation removes that
file from the build copy and passes `-DSHERPA_ONNX_ROOT=${sherpa-onnx}`. This
avoids a second ONNX Runtime copy and a very long bundled build. The addon and
the model installer get an explicit RUNPATH to the nixpkgs sherpa library.

Models are not bundled. Use the model manager in `fcitx5-configtool`, or run
the installed `voice-input-model-installer` from `lib/fcitx5/`.

### onnxruntime version

Upstream CI tests against onnxruntime 1.28.0. This package builds and loads
against nixpkgs' 1.27.1 (verified on both the pinned flake nixpkgs and the
current `<nixpkgs>` channel). If a future upstream release starts using
1.28-only symbols, pin a newer onnxruntime derivation with a comment explaining
why instead of silently downgrading.

### dlopen and RUNPATH

`libpulse`, PipeWire, and sherpa-onnx are loaded with `dlopen` at runtime and
are therefore absent from `DT_NEEDED`. stdenv's RPATH shrinking removes their
directories, so `postFixup` adds them back to the addon (and to the model
installer for sherpa). Verify with:

```bash
addon="$(nix-build ./default.nix -A fcitx5-voice-input)"
patchelf --print-rpath "$addon/lib/fcitx5/voice-input-addon.so"
ldd "$addon/lib/fcitx5/voice-input-addon.so" | grep 'not found'
```

The RUNPATH should contain the nixpkgs `libpulseaudio`, `pipewire`, and
`onnxruntime` store paths (plus `sherpa-onnx` for the local variant), and must
not contain `/usr`.

### Verification

- fcitx5 5.1.22 (flake pin) and 5.1.23 (current `<nixpkgs>`): the addon loads
  and unloads under a headless fcitx5 session without crashing. A real
  Wayland session still needs the manual check below.
- onnxruntime 1.27.1: builds, links, and loads; `ldd` reports no missing
  libraries.
- sherpa-onnx 1.13.3 (flake pin) and 1.13.8 (current `<nixpkgs>`): builds
  against the system headers and libraries.
- Both variants pass `nix build`, impure `nix-build ./default.nix -A ...`,
  and `nix flake check`.

Manual check: add the package to `i18n.inputMethod.fcitx5.addons`, restart
fcitx5, confirm **Voice Input** appears in `fcitx5-configtool`, switch to it,
configure the DeepSeek key, and dictate.

### Updating

```bash
nix run nixpkgs#nix-update -- --flake fcitx5-voice-input
# or reproduce the current pin explicitly
nix run nixpkgs#nix-update -- --flake --version 0.8.0 fcitx5-voice-input
```

`nix-update` only updates the main `src` version/hash. The silero-vad and
sherpa-onnx submodule revisions are independent pins; if a release moves them,
update the `rev`/`hash` pairs from `git ls-tree HEAD third_party/...` and
`nix-prefetch-url --unpack` in `pkgs/fcitx5-voice-input/default.nix`.
