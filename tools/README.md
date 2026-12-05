# `openboot` host tool

`openboot` is the Rust CLI for probing and updating OpenBoot devices over USB
HID or UART. It runs on Linux, macOS, and Windows and learns flash geometry and
chip identity from HELLO.

## Build

```sh
cargo build --release
cargo test
```

The binary is `target/release/openboot`. Linux requires the `libudev`
development package (for example, `libudev-dev` on Debian/Ubuntu); macOS and
Windows need no additional system library.

## Usage

Read-only probing is the default. `flash` and `erase` show a plan unless
`--force` is supplied.

```sh
openboot                                      # probe USB HID
openboot probe --serial 0123456789ABCDEF      # select USB device
openboot --port /dev/ttyUSB0 probe            # probe UART
openboot flash app.bin                        # dry-run
openboot flash app.bin --force                # erase, write, commit, verify, boot
openboot flash app.hex --force --no-boot
openboot verify app.bin
openboot erase --all --force
openboot erase --start 0x2000 --length 0x2000 --force
openboot boot
openboot boot --stay
openboot bless app.bin
openboot bundle create -o app.obb --chip ch592 \
    app-slot-a.bin@0x2000 app-slot-b.bin@0x39000
openboot bundle info app.obb
openboot flash app.obb --force                # picks the slot's build itself
```

Global selectors:

- `--transport usb|uart|qmk` (USB by default; `qmk` is never implied and must
  be asked for)
- `--port PATH` (implies UART; there is no port auto-scan)
- `--serial SN` (implies USB; serial is the 16-hex-digit ROM UID. With `qmk` it
  picks *which keyboard*, so the two compose rather than conflict)
- `--vid` and `--pid` (defaults `0x1209:0x0001`; a product may ship its
  bootloader on its own identity, in which case pass both. **Required, with no
  default, for `--transport qmk`** — see below)
- `--usage-page` and `--usage` (`--transport qmk` only; default
  `0xFF61`/`0x62`)

Flat binaries default to base `0x2000`; use `--base` to override it. Intel HEX
files use addresses from their records. Images are padded to a 4-byte boundary
with `0xFF`.

`flash` and `bless` require the image to start at the device-reported
**write base** — the base of the slot the device is willing to write, which is
whichever one it is not currently running. That base alternates between
updates, so the artifact to supply alternates too: an application is linked
for a slot base and cannot be relocated on these parts. `probe` prints the
active slot, the write slot and the window, and a mismatch is refused before
anything is erased.

## Slot bundles

Handing over a single `.bin` means deciding which slot's build it is and
passing the matching `--base` — a decision that changes every update and is
silently wrong if you get it backwards. A bundle removes the decision: it
carries every per-slot build together with the base each was linked for, and
the tool asks the device which slot it is writing.

```sh
openboot bundle create -o app.obb --chip ch592 \
    app-slot-a.bin@0x2000 app-slot-b.bin@0x39000
openboot flash app.obb --force
```

`PATH@BASE` is the address the image was **linked** for. A `.bin` has to state
it, because the file does not carry one and guessing is the mistake bundles
exist to prevent. Intel HEX takes its base from its own records, so `PATH`
alone is used and `@BASE` is rejected.

One release is then one file with one digest, whichever slot each device
happens to be on. `flash` and `bless` select the variant for the write slot;
`verify` selects the one the device is **running**, which is the variant that
is not the write target. A bundle with no build for the slot the device wants
is refused by name, and so is one whose `--chip` does not match what HELLO
reports — a wrong-family image can share the same addresses and still not run,
and the device cannot tell, because OBP carries addresses, a length and a CRC,
never what the code is.

`bundle info` prints the contents without a device attached. Everything is
covered by a CRC over the whole file, so a truncated or edited bundle fails
before any of it is believed.

Exit status is `0` for success, `1` for device, I/O, or usage errors, and `2`
for a verification mismatch. Idempotent commands are retried up to three times
with fresh sequence numbers. BOOT is never retried because a lost response may
mean the device already reset.

## USB permissions

USB uses a vendor-page HID interface and needs no custom driver. The tool
selects on VID:PID **plus** HID usage page `0xFF00` usage `0x01`, so a device
whose bootloader shares its application's VID:PID is still found unambiguously
— verified against a production dongle running its application and a
bootloader on the same `0C45:FEFE`, ten HID interfaces between them.

`--serial` chooses between *devices*; it cannot choose between interfaces on
one device, because every interface reports the same serial. If more than one
interface still matches, the tool refuses rather than guessing.

Linux users may need a udev rule for the hidraw node:

```udev
# /etc/udev/rules.d/70-openboot.rules
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="1209", ATTRS{idProduct}=="0001", MODE="0660", TAG+="uaccess"
```

Reload the rules and reconnect the device:

```sh
sudo udevadm control --reload-rules
sudo udevadm trigger
```

For UART, use the platform's normal serial permissions and port name, such as
`/dev/ttyUSB0`, `/dev/cu.usbserial-*`, or `COMn`.

## UART wiring

UART is fixed at 115200 8N1, 3.3 V, with no flow control. Pins are from the
device's perspective; cross TX and RX to the adapter and connect ground.

| Family | Device TX | Device RX |
|---|---|---|
| CH570 / CH572 | PA3 | PA2 |
| CH591 / CH592 | PA9 | PA8 |

CH59x boards may remap UART1 to PB13 TX / PB12 RX with `OB_UART1_REMAP`.

## QMK tunnel

When the module is soldered into a keyboard its UART pins are usually not
reachable. If the keyboard's QMK firmware carries the OpenBoot bridge, the same
UART transport can be driven through a vendor HID interface on the keyboard
instead:

```sh
openboot --transport qmk --vid 0x4D4B --pid 0x0002 flash fw.obb --force
```

The keyboard is a **dumb byte bridge**. It parses none of this protocol — the
client stays on the PC and the device still reports `transport = UART` — so no
bootloader firmware knows the tunnel exists, and a protocol revision needs no
keyboard reflash.

`--vid`/`--pid` are mandatory here and have no default: `0x1209:0x0001` is the
*bootloader's* identity, while the tunnel carries the *keyboard's*.

**The keyboard goes off air for the duration.** Opening the tunnel reboots the
module into the bootloader, so 2.4 GHz and Bluetooth stop until it comes back.
USB typing keeps working throughout — the bridge pins the keyboard's output to
USB while it works, and restores the previous setting afterwards.

**Every invocation costs that downtime, including read-only ones.** `probe`,
`verify` and a dry-run `flash` all begin with a HELLO, and a successful HELLO
is exactly what disables the bootloader's ten second idle auto-boot. So the
tool boots the application back itself when it closes the tunnel, on every exit
path including errors — but expect a few seconds of downtime even from `probe`.
If that hand-back fails, or the keyboard does not confirm it, the tool prints a
`WARNING` saying so; the exit status still reflects the command itself.

`--no-boot` and `boot --stay` ask to leave the module in the bootloader. Over
this transport that does not persist: they reset the module into the
bootloader, but once the tool closes the tunnel no session holds it, so the
bootloader auto-boots the application after its ~10 s idle timeout — the
keyboard is off air only until then. Both print a warning.

Rather than sleeping out a fixed post-reset settle, the tool asks the keyboard
how long it has been since the module acknowledged — the keyboard holds the
only usable anchor, since the host cannot observe the reset — and probes HELLO
across the window, typically connecting around 2.4 s in.

On Linux this needs a hidraw rule for the **keyboard's** VID:PID; the rule
under "USB permissions" only covers `1209:0001`.

```udev
# /etc/udev/rules.d/70-openboot-qmk.rules
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="4d4b", ATTRS{idProduct}=="0002", MODE="0660", TAG+="uaccess"
```

## Bless an SWD-flashed image

An application written directly through SWD has no OpenBoot boot record.
`bless` computes the file CRC and sends a zero-write COMMIT:

```sh
minichlink -w app.bin 0x2000
openboot bless app.bin
openboot boot
```

On CH57x, bless must run before OpenBoot performs any flash mutation in that
power cycle. If it returns a non-sequential verification error, power-cycle and
try again. A mismatch exit status means flash does not match the padded input
file.

## CH57x verification caveat

CH570/CH572 may return stale XIP data after a flash-controller write in the
same power cycle. They clear `OB_FEAT_CRC_LIVE`, so `flash` relies on COMMIT's
stream CRC and skips the live post-COMMIT CRC check. Run `verify` after a power
cycle for an authoritative result. CH59x reports live CRC support.

## Using it as a library

The crate is a library with the CLI as a thin front end, so another program
can drive a bootloader with the same code. Turn the `cli` feature off to leave
out the argument parser:

```toml
openboot = { git = "https://github.com/openkeyboard-org/OpenBoot", default-features = false }
```

- `flows` holds probe, flash, verify, erase, boot and bless. They print
  nothing: each reports its steps to a `flows::Observer` and returns what it
  found. `console` is the CLI's rendering of those events as text.
- `flows::prepare_flash` and `flows::execute_flash` split a flash at the point
  where the plan is known and nothing has been changed, for a caller that
  shows the plan before going on. The job `prepare_flash` returns keeps hold
  of the client and is used up by `execute_flash`: the flash goes to the
  device that was checked, and another attempt starts from a new
  `prepare_flash`.
- An observer can stop a flash or an erase between requests, up to and not
  including COMMIT. The flow then returns `flows::Cancelled`; the device stays
  in the bootloader with its session open, and booting it is the caller's
  decision.
- `flows::Verification` says how a flashed image was checked. On a device
  without `FEAT_CRC_LIVE` that is `CommitOnly`, which is not the same claim as
  a live CRC cross-check and should not be shown as one.
- `Transport::close` hands the device back and reports whether that worked.
  Dropping a transport does the same but cannot report a failure.
- `HidTransport::list` and `HidTransport::open_path` enumerate bootloader
  interfaces and open one by path. A path selects an interface, not a physical
  device: after a re-enumeration it may belong to a different unit. The
  `serial` each listed interface carries is the bootloader's UID, the same
  value HELLO reports, so compare the two before changing anything.

## Tests

The tests require no hardware. They cover protocol synchronization and golden
frames, image parsing, retry rules, command flows, cancellation, and
verification errors.

The CLI's text is pinned as well, in `tests/golden/`: one transcript per case
of everything a flow prints against a scripted device, plus the built binary's
output for the commands that need no device. A deliberate change is accepted
with

```sh
UPDATE_GOLDEN=1 cargo test
```

and reviewed as a diff of that directory.
