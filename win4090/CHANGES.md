# Changes from the Latence.app AD104 / MSI port (2026-10-25)

Retarget to the GeForce RTX 4090 (AD102, 10de:2684) as a board-independent module.

- Removed every machine pin: subsystem, bus/device/function, BAR addresses, config dword pins, VRAM size, PROM hash,
  FWSEC geometry, the exact cold-register table (and the idea of learning more of it), cold SS1, the Windows ESP and home
  partition identities, the MSI USB/console graph code, driver code hashes and sizes.
- Admission is the Linux module's: PCI ID and capability chain, asset SHA-256 pins, FWSEC parsed from the VBIOS at run
  time (bounds only), GFW halted / PLM level 0 / boot complete, feature PLM not already open, WPR2 down.
  Retained UEFI safety: fault latch, DMA retention, one-shot SS0/SS1 selector latch with the SS1_FULL policy.
- `GuCheckConfig` is a tolerant capability finder, not a validator: it needs the PCI ID, an endpoint header, memory decode, a PCIe capability with FLR support and D0 if a PM capability exists (what the Linux module needs); unknown capabilities, MSI state, PCIe version, overlaps, the ROM-enable bit etc. are skipped, never refused. Firmware assets are only checked for presence and exact size.
- `port.c` `GuEnableMaster` judges memory decode and bus master only; the firmware PciIo caches an IO attribute the
  command register does not have (found on the surveyed board, would have refused the transaction).
- New `release.c` (generic display-driver handoff), `boot_io.c` (run-time volume and Windows discovery, log ring,
  3 s countdown, two-entry Esc menu), `app.c` (new flow and failure policy), `build.sh`, `make-package.sh`, `package/`.
- The VBIOS is never written; see ../README.md.

## Fast Startup and sleep (2026-10-25)

- `Install-Gpu4090Unlock.ps1` turns Windows Fast Startup off (`HiberbootEnabled=0`) after the boot entry is verified.
  It stores the old value in `install.json` before the change. `-KeepFastStartup` opts out. If a Group Policy forces
  Fast Startup on, the installer warns and leaves the policy alone.
- `Uninstall-Gpu4090Unlock.ps1` restores the stored value, unless it was changed after the install. Records from
  v0.1.0 have no stored value, so nothing is restored for them.
- `Test-Gpu4090Unlock.ps1` (`Check.cmd`) reports the Fast Startup state. It fails when the installer turned Fast Startup
  off and something turned it back on, and it explains a stock benchmark result after sleep.
- Measured on the reference PC: S3 sleep returns the card to stock. Before the sleep, FP16 and BF16 with FP32 accumulate
  ran at 333 / 332 TF/s against 334 for FP16 accumulate. After a 31 second sleep they ran at 165 / 165 against 333.
  Resume does not go through the firmware boot path, so the app does not run again.
- New Pester cases in `tests/windows/Gpu4090Common.Tests.ps1` use a scratch HKCU key.

## More than one monitor (2026-10-26)

- With two monitors on the card, the app skipped the unlock at `display-preflight` and started stock Windows. The
  firmware display driver keeps one child per connected output but draws on only one of them, and `release.c` refused
  any child that was not a GOP with a framebuffer mode. Nothing was written to the GPU.
- `release.c` now records every child of the display driver. A child counts as a screen when it has a GOP with a sane
  framebuffer mode. A child with no GOP, no mode or a blt-only mode is an output without a screen; it is still part of
  the owner comparison before the release, and no GOP of the card may remain once the driver is stopped. After the
  reconnect at least one screen must come back if there was one before. A child with a GOP still needs a device path
  that descends from the card, and the preflight log now says for each child whether it is a screen.
- New `tests/test_release.c` scenarios cover a second output with no GOP, no GOP and no path, a blt-only GOP with and
  without a framebuffer address, and a GOP without a mode, through release, recovery and the post-transaction path.

## Other boards: upstream bridges and the display reconnect (2026-11-02)

Both changes follow findings from [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)
(GPL-2.0): its `docs/bridge-bme-root-cause.md` and its reconnect handling in `loader/src/tx_detach.rs`. The code here is
written for this app. Neither change has run on a board that needs it; `tests/test_release.c` simulates those boards.

- Bus master on the PCI bridges above the GPU. The firmware's PciIo does not pass bus master on to upstream bridges, and
  field logs from that project show desktop boards with it off, where the Booter stops with status 0x89.
  `GuFindBridges` (`port.c`, called from the display preflight) records and logs the bridges whose bus range holds the
  GPU, without writing. `GuEnableMaster` sets the bit where it is off and reads it back; `GuClearMaster` clears what it
  set. A bridge that cannot be restored is logged as `bridge_restore=` and is not a stop.
- The display driver is a convenience after the transaction, because Windows starts its own console. A driver that does
  not come back, or a `ConnectController` error, now leads to Windows instead of a halt, after the final check on the
  card (selectors, PLM, READOUT_1, identity, command register, BARs). The same goes for the stock start when nothing was
  written. Lost or changed selectors and config drift still stop.
- A GOP without a device path, such as a firmware console splitter's, no longer refuses the preflight. With one present
  the driver is connected non-recursively, because a recursive connect rebuilds the console over it and resets some AMI
  boards.
- `\GPU4090-ASSETS\no-reconnect.txt` (`Install-Gpu4090Unlock.ps1 -NoReconnect`) skips the connect, for boards that hang
  in that call. `ConnectController: begin` is logged before the call, so a hang leaves it as the last line.
- `benchmark.py` gains a `tf32_fp32` mode (`CUBLAS_COMPUTE_32F_FAST_TF32`). Results from earlier versions fail
  `compare.py`'s script hash and mode list checks, so measure before and after with the same version.
