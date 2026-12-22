# AGENTS.md — SUSFS work for this kernel

This file guides future AI agents who update SUSFS or fix SUSFS regressions in this repository. Read it before you change SUSFS code.

## Project context

- Device: Samsung Galaxy A52s 5G (SM7325), Linux 5.4.289.
- ROM target: AOSP and One UI branches. The SUSFS work was validated on AOSP with crDroid Lawnchair.
- Root solution: BakaSU v1.0.0 (formerly ReSukiSU). Do not use KernelSU-Next for this work.
- Branch used for the SUSFS v2.4 work: `bakasu-susfs-aosp`.
- Current SUSFS implementation commit: `33f884f1eb5f` (`susfs: implement SUSFS v2.4.0`).
- Current SUSFS version string: `v2.4.0` in `include/linux/susfs.h`.
- The device is tested manually by the user. Do not assume that this machine has adb or the device.

## Hard rules

1. Do not modify anything under `KernelSU/` or `NoMount/`. Changes for BakaSU come from the BakaSU repository itself.
2. `CONFIG_KSU_MANUAL_HOOK` must stay unset. SUSFS uses inline hooks.
3. Keep `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y`.
   - BakaSU's `KernelSU/kernel/manager/throne_tracker.c` includes `linux/susfs.h` only when this option is enabled.
   - If you disable it, the build fails with an implicit declaration of `susfs_parse_sus_path_app_strings`.
   - Fixing that by patching KernelSU is forbidden.
4. Do not use `688e956` (`susfs: implement SUSFS v2.3.0`) as a base. Use it only for comparison and commit-message style.
5. Do not commit or push unless the user asks. Do not build unless the user asks; the user normally builds and flashes manually.

## Sources and reference links

- Guide: [Embedding KernelSU and Patching SUSFS](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd/wiki/en-Embedding-KernelSU-and-Patching-SUSFS)
- Build section: [Part 5 — Build](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd/wiki/en-Embedding-KernelSU-and-Patching-SUSFS#part-5--build)
- Patch used for v2.4.0: [susfs_patch_to_5.4.patch](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd/blob/mainline/Patches/Patch/susfs_patch_to_5.4.patch)
  - Raw URL: `https://raw.githubusercontent.com/JackA1ltman/NonGKI_Kernel_Build_2nd/mainline/Patches/Patch/susfs_patch_to_5.4.patch`
  - Verified v2.4.0 copy at the time of writing: 203,406 bytes, SHA-256 `289b4e1fd40886e12d0e712cc7c0d40bf53f90f83e617eddcc903e979c05c682`.
  - The file is updated over time. Check `SUSFS_VERSION` after download.
- Upstream SUSFS: [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)
  - Kernel 5.4 branch: [kernel-5.4](https://gitlab.com/simonpunk/susfs4ksu/-/tree/kernel-5.4)
  - Upstream uses `kernel_patches/50_add_susfs_in_kernel-5.4.patch`. The JackA1ltman guide carries the non-GKI 5.4 patch named `susfs_patch_to_5.4.patch`.
- BakaSU: [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU)
- SUSFS userspace addon: [sidex15/susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module)
  - Auto Hide Settings notes: [wiki](https://github.com/sidex15/susfs4ksu-module/wiki/SUSFS-Auto-Hide-Settings)

## Current SUSFS v2.4.0 implementation

Core files added by SUSFS:

- `fs/susfs.c`
- `include/linux/susfs.h`
- `include/linux/susfs_def.h`

Patched kernel files include:

- `block/ioprio.c`
- `drivers/input/input.c`
- `fs/Makefile`
- `fs/exec.c`
- `fs/namei.c`
- `fs/namespace.c`
- `fs/notify/fdinfo.c`
- `fs/open.c`
- `fs/proc/base.c`
- `fs/proc/cmdline.c`
- `fs/proc/fd.c`
- `fs/proc/task_mmu.c`
- `fs/proc_namespace.c`
- `fs/read_write.c`
- `fs/readdir.c`
- `fs/stat.c`
- `fs/statfs.c`
- `fs/super.c`
- `kernel/reboot.c`
- `kernel/sys.c`
- `mm/memory.c`
- `scripts/kallsyms.c`
- `scripts/link-vmlinux.sh`
- `security/selinux/avc.c`
- `security/selinux/hooks.c`

Some files (`drivers/input/input.c`, `fs/exec.c`, `fs/open.c`, `fs/read_write.c`, `kernel/reboot.c`, `security/selinux/hooks.c`) receive hooks from the guide's `susfs_inline_hook_patches.sh`, not only from the `.patch` file. If you update SUSFS, run the matching inline-hook script and check every hook call site.

### Defconfig

File: `arch/arm64/configs/vendor/a52sxq_kor_single_defconfig`

The SUSFS section is explicit. Keep it explicit even when Kconfig defaults are `y`:

```text
CONFIG_KSU=y
# CONFIG_KSU_MANUAL_HOOK is not set
CONFIG_KSU_SUSFS=y
CONFIG_KSU_SUSFS_SUS_PATH=y
CONFIG_KSU_SUSFS_SUS_MOUNT=y
CONFIG_KSU_SUSFS_SUS_KSTAT=y
CONFIG_KSU_SUSFS_SPOOF_UNAME=y
CONFIG_KSU_SUSFS_ENABLE_LOG=y
CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS=y
CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG=y
CONFIG_KSU_SUSFS_OPEN_REDIRECT=y
CONFIG_KSU_SUSFS_SUS_MAP=y
CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y
```

Also confirm:

```text
CONFIG_KALLSYMS=y
CONFIG_KALLSYMS_ALL=y
CONFIG_KALLSYMS_BASE_RELATIVE=y
CONFIG_NOMOUNT=y
```

All guide SUSFS options default to `y` in `KernelSU/kernel/Kconfig` except `CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS`, which defaults to `n`. List all options explicitly to avoid future drift.

Current kernel reported feature list in BakaSU:

- `SUSFS_SUS_PATH`
- `SUSFS_SUS_MOUNT`
- `SUSFS_SUS_KSTAT`
- `SUSFS_SPOOF_UNAME`
- `SUSFS_ENABLE_LOG`
- `SUSFS_HIDE_KSU_SUSFS_SYMBOLS`
- `SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG`
- `SUSFS_OPEN_REDIRECT`
- `SUSFS_SUS_MAP`
- `SUSFS_PRIORITY_UID_FILTER`

### Required local launcher workarounds

SUSFS v2.4 broadened two visibility checks and caused a blank launcher icon regression on this device. Keep these two targeted v2.3-style gates unless a newer SUSFS version fixes the problem and device testing proves it:

1. `fs/susfs.c` — `susfs_is_inode_sus_path()`
   - Require `susfs_is_current_proc_umounted_app()` before filtering.
   - Hide only when the current UID differs from the inode owner, for both FUSE and normal inodes.
   - Keep the v2.4 `inode->i_mapping->flags` storage and `susfs_is_uid_allowed_for_sus_path()` allowlist.
   - The FUSE branch must keep its `fi` / `fi->inode.i_mapping` NULL checks.
2. `fs/namespace.c` — `__lookup_mnt()`
   - Gate the filter with `susfs_is_current_proc_umounted_for_zygote_next()`.
   - Keep the v2.4 mount filtering body.

Do not add the optional `sus_kstat` umounted-app gate without a real `SUS_KSTAT` problem. It was audited and left as pure v2.4 behavior.

### Manual-fix equivalents to preserve

These are intentional equivalents for this Samsung 5.4 tree; do not blindly replace them with upstream text:

- `fs/Makefile`: detects the Samsung backported `ssize_t kernel_read` signature (`SUSFS_KERNEL_READ_NEW`). A version-only guard mis-detects this kernel.
- `fs/proc/base.c`: include guard uses `#if defined(CONFIG_KSU_SUSFS_SUS_MAP) || defined(CONFIG_KSU_SUSFS_OPEN_REDIRECT)`. This is equivalent with the current defconfig.
- `kernel/sys.c`: declaration/call placement differs from upstream but has one correct call site under `CONFIG_KSU_SUSFS`.

## Updating SUSFS

Follow this order:

1. Read the user's request and check the current branch and worktree:
   ```bash
   git status --short
   git branch --show-current
   git log -5 --oneline
   ```
2. Download the current guide patch into a temporary location.
   ```bash
   curl -fL -o /tmp/susfs_patch_to_5.4.patch \
     "https://raw.githubusercontent.com/JackA1ltman/NonGKI_Kernel_Build_2nd/mainline/Patches/Patch/susfs_patch_to_5.4.patch"
   grep -n 'SUSFS_VERSION' /tmp/susfs_patch_to_5.4.patch | tail -5
   sha256sum /tmp/susfs_patch_to_5.4.patch
   ```
3. Confirm the patch's version and check the new upstream changes. Compare with `include/linux/susfs.h`, `include/linux/susfs_def.h`, and `fs/susfs.c`.
4. Apply the patch to the kernel tree. Expect rejected hunks on this Samsung tree and resolve them manually:
   ```bash
   patch -p1 < /tmp/susfs_patch_to_5.4.patch
   find . -name '*.rej' -not -path './out/*'
   ```
   - Inspect every `.rej` file with the target file side by side.
   - Do not leave `.rej` files.
   - `.orig` files are generated backups and are ignored by Git. Remove them after you finish, but they do not affect the build.
   - Check `git status --short` after applying and review every modified file.
5. Apply the matching inline hooks from the guide's `susfs_inline_hook_patches.sh`. Confirm there are no duplicate hook calls and no old `CONFIG_KSU_MANUAL_HOOK` code.
6. Check the v2.4+ kallsyms design:
   - Symbol hiding moved from runtime `kernel/kallsyms.c` to build-time `scripts/kallsyms.c` plus `scripts/link-vmlinux.sh` (`--ksu-susfs-symbol-hide`).
   - Do not restore the old v2.3 runtime `kernel/kallsyms.c` hide unless the user asks for defense in depth beyond upstream.
7. Re-check the two launcher gates in `fs/susfs.c` and `fs/namespace.c`. If the updated code no longer has them, add the equivalent gates. Do not downgrade the whole patch to v2.3.
8. Update the defconfig flags explicitly. Keep `PRIORITY_UID_FILTER=y` and `MANUAL_HOOK` unset.
9. Regenerate `out/.config`:
   ```bash
   export PATH="$PWD/toolchain/clang/bin:$PATH"
   make -C "$PWD" O="$PWD/out" ARCH=arm64 vendor/a52sxq_kor_single_defconfig
   grep -n "CONFIG_KSU_SUSFS" out/.config
   ```
10. Build fully. A modules-only build does not apply kallsyms changes:
    ```bash
    export PATH="$PWD/toolchain/clang/bin:$PATH"
    make -j24 -C "$PWD" O="$PWD/out" ARCH=arm64 \
      CC=clang LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-gnu- \
      CONFIG_SECTION_MISMATCH_WARN_ONLY=y
    ```
    The repository also has `build_kernel_zip.sh` for the full flashable build flow.
11. Run the host checks and device checks below.
12. After the user confirms that the build and launcher work, update this file if the version, patch hash, or workaround details changed.

## Build and validation checks

### Version and config

```bash
grep -n 'SUSFS_VERSION' include/linux/susfs.h
grep -n 'CONFIG_KSU_SUSFS\|CONFIG_KSU_MANUAL_HOOK' out/.config
grep -n 'CONFIG_KALLSYMS' out/.config
```

### Symbol-hide check against `System.map`

Run after a full build and before flashing:

```bash
python3 - <<'PY'
import re
txt = open('scripts/kallsyms.c').read()
m = re.search(r'ksu_susfs_prefixes\[\] = \{(.*?)\};', txt, re.S)
names = set(re.findall(r'"([^"]+)"', m.group(1)))
syms = {}
for line in open('out/System.map'):
    p = line.split()
    if len(p) >= 3:
        syms.setdefault(p[2], []).append(p[1])
hit = {k: syms[k] for k in names & syms.keys()}
print('hidden-and-present:', len(hit))
for k, v in sorted(hit.items()):
    print(k, v)
print('resolver targets hidden:', [
    t for t in ['kallsyms_lookup_name', 'kallsyms_on_each_symbol',
                'selinux_ops', 'security_hook_heads'] if t in hit
])
PY
```

Pass criteria:

- Every global text/data hit must be a KSU or SUSFS symbol.
- The only acceptable non-KSU static hit noted in the audit was `anon_inode_mnt`.
- No BakaSU symbol resolver target may be hidden.
- `CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS` hides names only from `/proc/kallsyms`. It does not remove exports, does not affect module loading, and does not affect the launcher.

### Device checks

1. Boots to the lock screen.
2. `su -c id` works.
3. BakaSU manager opens and reports SUSFS `v2.4.0`.
4. BakaSU's SUSFS page lists the enabled features, including `CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS`.
5. Launcher icons, app drawer, widgets, and recent apps work. Reboot once and check again.
6. Check `/proc/kallsyms` as root:
   ```bash
   su -c 'grep -wE "getenforce|is_zygote|is_init|fsnotify_ops|susfs_is_inode_sus_path|ksu_handle_setresuid" /proc/kallsyms'
   su -c 'grep -wE "kallsyms_lookup_name|kallsyms_on_each_symbol|vfs_read|do_sys_open" /proc/kallsyms'
   ```
   Hidden names should be absent. BakaSU resolver names should remain.
7. Test kernel modules, NoMount paths, and LSPosed if used.
8. Check logs:
   ```bash
   su -c 'dmesg | grep -iE "susfs|kallsyms|symbol_resolver|not found|Unknown symbol"'
   logcat -b crash -d
   logcat -d | grep -iE "launcher|lawnchair|gralloc|AssetManager|overlay" | tail -n 200
   ```

## Regression troubleshooting

If the launcher loses icons again:

1. Confirm the two launcher gates are still present:
   - `fs/susfs.c`: `susfs_is_current_proc_umounted_app()` gate and owner checks in `susfs_is_inode_sus_path()`.
   - `fs/namespace.c`: `susfs_is_current_proc_umounted_for_zygote_next()` gate in `__lookup_mnt()`.
2. Roll back only the most recent change first. For a HIDE-only build, set `CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS` back to off, rebuild, and retest.
3. Do not blindly roll back all SUSFS features. Test one variable at a time.
4. If needed, test `CONFIG_KSU_SUSFS_SUS_PATH` off, then `CONFIG_KSU_SUSFS_SUS_MOUNT` off, using the previous working kernel as the comparison point.
5. Never remove `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y` unless `SUS_PATH` is also disabled, because BakaSU requires it at build time.
6. If a build fails at `KernelSU/kernel/manager/throne_tracker.c` with an implicit declaration of `susfs_parse_sus_path_app_strings`, re-enable `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y`. Do not patch `KernelSU/`.

## Notes that save time

- The SUSFS addon's "Auto Hide Settings" section has no toggles on SUSFS v2.4. It depends on old features (`AUTO_ADD_SUS_KSU_DEFAULT_MOUNT`, `AUTO_ADD_SUS_BIND_MOUNT`, `AUTO_TRY_UMOUNT_FOR_BIND_MOUNT`, `TRY_UMOUNT`) that v2.4 no longer reports. This is expected and is not a kernel bug.
- `.patch` and `.orig` files are ignored by Git (`.gitignore:38` and `.gitignore:123`). They will not enter a commit.
- The earlier v2.4 audit found the compiled tree was genuine v2.4.0, with only the two launcher gates and three equivalent manual-fix deltas. The four other differences from v2.3 (`sus_kstat` scope, FUSE `/data` readdir handling, open-redirect flow, and `proc_namespace` static branch hints) are true upstream v2.4 behavior.