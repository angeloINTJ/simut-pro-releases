# SIMUT Pro releases

SIMUT Pro is the proprietary edition of SIMUT, the monitoring and telemetry firmware for the Raspberry Pi Pico W and Pico 2 W. This repository holds the binaries of its releases and nothing else: the source of SIMUT Pro is private. The public edition, under the MIT license, is at [angeloINTJ/simut](https://github.com/angeloINTJ/simut).

Each release is built by CI from a tagged commit and signed on the maintainer's machine. Its version carries the `pro` suffix, for example `2.15.0-pro`: that suffix tells a SIMUT Pro image from a public one.

## What a release holds

| File | What it is |
|---|---|
| `simut_vX.Y.Z-pro_release.uf2`, `_alpha.uf2`, `_air.uf2` | The Pico W images, to install over USB: `release` (TFT touch panel), `alpha` (16×2 LCD with a Bluetooth console) and `air` (headless battery logger, experimental). |
| `simut_vX.Y.Z-pro_releasetwo.uf2` | The Pico 2 W image, to install over USB. |
| `simut_vX.Y.Z-pro_*.bin` | The signed updates of the four images, for over-the-air updates. |
| `manifest.json` | The version, the oldest version the update can start from, and the size and sha256 of each image. |
| `language_pt-BR.lng`, `language_es-ES.lng` | The pt-BR and es-ES language packs. |
| `lgpl_relink_<env>_X.Y.Z-pro.tar.gz` | One for each image, with `<env>` one of `pico_w_release`, `pico_w_alpha`, `pico_w_air` and `pico2_w_release`: the object files and the command that relink it against another arduino-pico core (LGPL-2.1, section 6). |
| `lgpl_source_arduino-pico_<commit>.tar.gz` | The source of the arduino-pico core as the four images were built with it: the upstream's files at the commit whose first 12 digits the name carries, with SIMUT's changes applied, and a `SOURCE.md` that lists what differs (LGPL-2.1, section 6). About 100 MB. |
| `licences_X.Y.Z-pro.tar.gz` | `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` in one archive. |
| `LICENSE`, `THIRD_PARTY_NOTICES.md` | The same two texts, loose. |
| `history_v6.py` | The history converter. With Python 3.11 or later and `history_v5.py` in the same folder, `python3 history_v6.py --convert` turns the V5 history of a backup taken on v2.x into the H6 files that v3.0.0-pro and later read, and `--to-v5` turns it back. |
| `history_v5.py` | The V5 module that `history_v6.py` imports. Keep the two files in one folder: they need nothing but Python 3.11 or later. |
| `SHA256SUMS` | The sha256 of every other file of the release. |

## Check a download

Put the files you downloaded and `SHA256SUMS` in one folder, then run:

```
sha256sum -c --ignore-missing SHA256SUMS
```

The command exits with status 0 when every file you downloaded matches the release. If it exits with an error, read its output: a file it reports as failed does not match, so download that file again. The words it prints for each file (`OK` and `FAILED` in English) follow your language; the exit status does not.

`--ignore-missing` skips the files of the release you did not download. Without it, `sha256sum` reports each of them as failed and exits with an error. The option comes from GNU coreutils. If your `sha256sum` rejects it (BusyBox does), check one file at a time, with its name in place of `FILE`:

```
grep ' FILE$' SHA256SUMS | sha256sum -c -
```

## Install and update

- **First installation, over USB.** Hold BOOTSEL while you plug the board in, then copy the `.uf2` of your image to the drive that appears.
- **The license key.** A SIMUT Pro image measures only with a license key issued for the board it runs on. Without one the device stays locked: it keeps its network, its web page and its console, so that a key can be installed, and it does not read its sensors, record, raise alarms or send telemetry. While locked, a device with a screen shows its serial number there; the administrator also reads it on the `/license` page, and the console's `show license` command prints it. A key is issued for that serial number and works on no other board. It is installed once, from the USB console, the Bluetooth console of the images that have one, or the `/license` page, and it never expires.
- **Updates over the air.** Only a SIMUT Pro device accepts these images over the air. A device that runs the public edition refuses them, and a SIMUT Pro device refuses the public images, because each edition trusts only its own signing root. Do not send an image of one edition to a device of the other: the device refuses it, but a Pico W may have overwritten its filesystem by then.
- **The history of v2.x.** From v3.0.0-pro the history is H6 only, so the history of a device that ran v2.x is converted before it is restored: run `history_v6.py --convert` on the backup taken before the update, then restore the converted backup.
- **The fleet app.** The manifest of the latest release is at `https://github.com/angeloINTJ/simut-pro-releases/releases/latest/download/manifest.json`. The SIMUT Pro catalog of SIMUT-RX is built to read that address; no released version of SIMUT-RX reads it yet (2026-11-11).

The repository is public, so anyone can download these files. The signature decides what a device accepts over the air; it does not restrict who can write an image to a board over USB. Whichever way one of these images gets to a board, the board stays locked until it has a license key of its own.

## License

SIMUT Pro is proprietary. The terms are in the `LICENSE` file that goes with every release (in Portuguese). Third-party components keep their own licenses, listed in `THIRD_PARTY_NOTICES.md`. The arduino-pico core is under the LGPL-2.1: the `lgpl_relink_*.tar.gz` files hold the object files and the command that relink an image against a modified core, and `lgpl_source_arduino-pico_*.tar.gz` holds the source of the core the images were built with, SIMUT's changes included.
