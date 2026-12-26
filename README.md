# Proton 11.0-3 ARM64 (Steam) + ntdll fixes for World of Warcraft

Build of **Valve's Proton, tag [`proton-11.0-3`](https://github.com/ValveSoftware/Proton/tree/proton-11.0-3)**,
for **Linux ARM64 (glibc)**, as a Steam compatibility tool (Armada, etc.), with the two ntdll
patches of `patches/` applied to the wine submodule (see [The fixes](#the-fixes)).

## How it is built

The `.github/workflows/build-proton-arm64.yml` workflow follows the "ARM64 Builds" section of
[Proton's README](https://github.com/ValveSoftware/Proton/blob/proton_11.0/README.md):

- GitHub ARM64 runner (`ubuntu-24.04-arm`): Valve requires an ARM64 build machine;
- `configure.sh --target-arch=arm64`, then `make redist`; everything is built inside
  Valve's SDK container (`registry.gitlab.steamos.cloud/proton/steamrt4/sdk/arm64-llvm`);
- the patches are applied to the `wine` submodule (`ValveSoftware/wine@957ac7c`) before the build;
- after the build, `scripts/check-thunks.py` checks that **all** syscall thunks of the produced
  aarch64 `ntdll.dll` load the pointer from `0x7ffe1000`, and fails the build otherwise.

A full Proton build on a 4-core runner can take a long time. `make` is stopped at 5 h 20 min to
stay under GitHub's 6 h job limit; the ccache cache is saved in every case, so **re-running the
workflow** ("Re-run jobs") resumes where it stopped. With a restored cache, the two 11.0-3 builds
of 2026-12-25 took 39 and 23 minutes of `make`.

## Installation

Each successful build publishes a `proton-11.0-3-arm64-fix-<n>` pre-release containing
`proton-11.0-3-arm64-fix.tar.xz`:

```sh
mkdir -p ~/.steam/root/compatibilitytools.d
tar -xJf proton-11.0-3-arm64-fix.tar.xz -C ~/.steam/root/compatibilitytools.d/
```

Restart Steam, then pick `proton-11.0-3-arm64-fix` in the game's Properties > Compatibility.

To update to a newer build of the same tool, close the game and Battle.net, delete the old folder
first (`rm -rf ~/.steam/root/compatibilitytools.d/proton-11.0-3-arm64-fix`), extract the new archive
and restart Steam. The tool keeps its name, so the shortcuts need no change.
Valve's ARM64 `toolmanifest.vdf` requires the Steam tool with appid `4185400`, which Steam
installs by itself.

## Additional steps for World of Warcraft (native ARM64 client) on Armada

The Proton build alone is not enough for the native `WowB-ARM64.exe` client. Two points:

1. **DXVK / vkd3d-proton loadable by a pure ARM64 process: nothing to do since 11.0-3.** Up to
   Proton 11.0-2e (ARM64), these DLLs were ARM64EC only, which a pure ARM64 process cannot load
   (`LoadLibrary(dxgi.dll) Failed (HR:0x000000C1)`). Proton 11.0-3 builds them as ARM64X
   (Proton commits [`784ab1c`](https://github.com/ValveSoftware/Proton/commit/784ab1c) and
   [`d5b5b76`](https://github.com/ValveSoftware/Proton/commit/d5b5b76)), which both kinds of process
   can load. Confirmed on an Armada device (2026-12-25): WoW starts with the extracted tool as is.
   The build log prints the PE machine of these DLLs ("Report the PE machine…" step).

   Only for a build older than 11.0-3: replace them with the ones from Proton Experimental (ARM64):

   ```sh
   scripts/install-dxvk-arm64.sh ~/.local/share/Steam/compatibilitytools.d/<tool>
   ```

2. **A Turnip Vulkan driver newer than Armada's.** Mesa 26.2.x crashes while compiling two
   login-screen shaders (`err:vulkan:vkCreateGraphicsPipelines Exception 0xc0000005`).
   A Turnip built from upstream Mesa, with two patches from
   [jareqpl/steam-frame-fixes](https://github.com/jareqpl/steam-frame-fixes), is used for the
   game's shortcut only. Building, installing and updating it: [`docs/TURNIP-UPDATE.md`](docs/TURNIP-UPDATE.md).

Launch options of the shortcut that starts the game directly (`_forever_/Wow-ARM64.exe`, or `_classic_beta_/WowB-ARM64.exe` for the beta):

```
VK_ICD_FILENAMES=/var/home/armada/.local/share/wow-turnip/current/freedreno_icd.aarch64.json VK_DRIVER_FILES=/var/home/armada/.local/share/wow-turnip/current/freedreno_icd.aarch64.json /usr/libexec/armada/armada-game-launch %command%
```

### Launching from Battle.net (no manual login)

Battle.net is installed in the same Wine prefix as the game (its own non-Steam shortcut, pointing at
`Battle.net Launcher.exe`). To start WoW from Battle.net's **Play** button, so the client receives
`-launcherlogin` and skips the login screen, the **Battle.net** shortcut needs the same setup as the game shortcut:

- compatibility tool: `proton-11.0-3-arm64-fix`;
- the same launch options (`VK_ICD_FILENAMES=… VK_DRIVER_FILES=… /usr/libexec/armada/armada-game-launch %command%`).

Battle.net passes its environment to the game it starts, so this is what makes `Wow-ARM64.exe` load the
patched Turnip. Without these variables, WoW started from Battle.net uses Armada's Mesa 26.2.x and never
shows up. Battle.net itself runs fine with the newer Turnip.

In the gamescope session, the WoW window can stay behind Battle.net's: wait for the game to load, or pick
the WoW window from the Steam button menu.

Do not play with `PROTON_LOG=1`: the log grows by about 100 MB/s and makes the game lag.

## The fixes

### 1. Syscall dispatcher pointer at a fixed address

The aarch64 syscall thunks loaded the address of `__wine_syscall_dispatcher` through a literal
pointing to a variable in ntdll's data section. An application that runs the thunks from its own
copy of ntdll (e.g. the anti-tamper code of the native ARM64 World of Warcraft client, see
[Winlator-Ludashi#632](https://github.com/StevenMXZ/Winlator-Ludashi/issues/632)) reads that
variable as 0 and jumps to address 0 (`c0000005`, `pc=0`, `x16=0`). The fix does what x86_64
does: the pointer is stored at the fixed address `0x7ffe1000`, right after the
`KUSER_SHARED_DATA` page.

#### Known limitation: 16 KB page kernels

`0x7ffe1000` is not 16 KB aligned. On a kernel with 16 KB pages, `anon_mmap_fixed()` fails and
this address falls into the host page of `KUSER_SHARED_DATA`, which is read-only: writing the
pointer in `signal_init_process()` should crash every process at startup. Analysis based on the
code (`dlls/ntdll/unix/virtual.c`), not tested on a device.
Check with `getconf PAGE_SIZE` (it must print `4096`).

### 2. Debug registers zeroed in exception contexts

Symptom: WoW sometimes stops at startup with "Game Initialization Failed", and starts fine on the
next try with the same setup.

`save_context()` (`dlls/ntdll/unix/signal_arm64.c`) fills the general and FP registers of the
`CONTEXT` given to exception handlers, but leaves `Bcr`, `Bvr`, `Wcr` and `Wvr` with whatever was on
the signal stack. According to
[Droid-Deck/DroidDeck-Proton#2](https://github.com/Droid-Deck/DroidDeck-Proton/issues/2) (arusiasotto)
and [GameNative/proton-wine#122](https://github.com/GameNative/proton-wine/pull/122) (Dmage22), the
game's vectored exception handler takes stale bits there for hardware breakpoints. The patch is
GameNative's commit `80f9361`, adapted to Valve's wine: it zeroes these four arrays.

The cause is the one given by these two authors; it was not re-analysed here. Valve's wine has the
same gap in both Proton 11.0-2e and 11.0-3. The patch is in the builds from
`proton-11.0-3-arm64-fix-3` on. The failure is random, so whether the patch removes it is not
confirmed yet: it takes many launches to tell.
