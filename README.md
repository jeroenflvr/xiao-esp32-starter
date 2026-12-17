# XIAO ESP32-C5 / ESP32-C6 starter

Native C++ firmware using ESP-IDF v6.1.1, the stable release when this
starter was created. It blinks the onboard user LED every half second:
GPIO27 on the XIAO ESP32-C5 and GPIO15 on the XIAO ESP32-C6. Both LEDs are
active-low. There is no Arduino runtime or network stack in the application.

## Prerequisites

Install [Task](https://taskfile.dev/installation/), Git and Python 3.10 or
newer (including its `venv` support). On Windows, ensure `python` and `git`
are on PATH; use PowerShell or Command Prompt. On Linux and macOS the command
is `python3`. ESP-IDF does not support spaces in the project or IDF paths.

Install the host prerequisites for your system from Espressif's
[setup guide](https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32c5/get-started/linux-macos-setup-legacy.html);
Windows users can consult the [Windows guide](https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32c5/get-started/windows-setup.html).
For example, Debian/Ubuntu may require `python3-venv`, `libffi-dev`,
`libssl-dev` and `libusb-1.0-0`; macOS requires Xcode Command Line Tools.

```text
task setup
task build
task flash:monitor
```

`task setup` downloads ESP-IDF and installs its required compilers, build
tools and Python packages for both chips into the project's ignored `.tools/`
directory. It may take several minutes and needs internet access and disk
space. Rerun it to repair missing tool installations. Task, Git, Python and
the operating-system packages above must be installed first.

The default board is ESP32-C5. Select the ESP32-C6 and, if necessary, a port:

```text
task build BOARD=esp32c6
task flash:monitor BOARD=esp32c6 PORT=COM3
task flash:monitor BOARD=esp32c5 PORT=/dev/ttyACM0
```

Port autodetection is used if `PORT` is omitted. Linux users may need serial
device permissions. Use a USB data cable; if flashing fails, hold BOOT while
pressing RESET, release BOOT, then retry. Exit the monitor with Ctrl+].

`task --list` shows all commands. `task test` checks the launcher.
`task menuconfig BOARD=esp32c6` changes
that board's configuration; `task clean` cleans its build. Builds and
`sdkconfig` files are isolated under `build/esp32c5` and `build/esp32c6`.
Configuration there is local and ignored: use `sdkconfig.defaults` and the
per-target defaults to share project configuration. Changing defaults does not
override settings already saved in a board's `sdkconfig`.

The default configuration enables ESP-IDF's performance compiler optimization,
uses 8 MB flash for C5 and 4 MB for C6, and leaves other IDF defaults intact.
This is a starting point, not a performance benchmark; measure and tune for
your application. The minimal build includes only declared component
dependencies. Edit `main/main.cpp` and `main/CMakeLists.txt` to add code and
ESP-IDF component dependencies.

The C6 has an antenna switch that native applications using Wi-Fi must
configure: GPIO3 low enables it; GPIO14 selects the onboard antenna when low
or the external antenna when high. Consult the board documentation for your
hardware before enabling the radio.

Board references: [C5](https://wiki.seeedstudio.com/xiao_esp32c5_getting_started/)
and [C6](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/).
