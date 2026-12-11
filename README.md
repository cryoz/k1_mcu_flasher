# Creality K1 MCU flasher
## Pure python implementation

Command flags and parameters compatible with official mcu_util flasher.
Notes:
bootloader awaits handshake 15 seconds after powerup MCU,
handshake need for any operation and only ONCE

Requires Python 3 and `pyserial` (`python3 -m pip install pyserial`).
Bootloader communication uses 115200 baud. `-br` sets the baudrate of the
running application only, for the `-b` bootloader-entry request.

Exit status is `0` on success and nonzero on failure (`1` for operation
errors, `2` for invalid CLI arguments, `234` if bootloader-entry attempts
are exhausted). A failed operation stops the command sequence. `-u` starts the
application only after a confirmed transfer; combining `-u -s` starts it once.
`-b` already performs the handshake, including when combined with `-c`.

Do not repeat an update in the same bootloader session after an error. Reset
or power-cycle the MCU and enter the bootloader again before recovery. The
reviewed toolhead bootloader retains its flash write pointer between update
commands; this client therefore does not automatically retry transfers.

Firmware file must be a nonempty raw application binary with an even byte length.

Protocol success confirms transfer/start acknowledgement, not functioning
Klipper firmware or an independent flash readback.

Examples:
 - Run handshake only (after handshake other commands may be used without handshake):

    `mcu_util.py -c -i /dev/ttyS1`

- Get HW and FW version:

    `mcu_util.py -c -i /dev/ttyS1 -g`

- Flash firmware (remember - power cycle mcu before run update, or insert update command into init script):

    `mcu_util.py -c -i /dev/ttyS1 -u -f /usr/data/klipper/fw/K1/bed_klipper.bin`

- Startup firmware (if not started yet):

    `mcu_util.py -c -i /dev/ttyS1 -s`

- Reboot to bootloader (previously flashed supported firmware and stopped klipper service required)
    `mcu_util.py -b -i /dev/ttyS1 -br 230400 -g`
