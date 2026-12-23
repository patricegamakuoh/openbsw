# S32K344 Real Hardware Test Checklist

Actionable checklist for running the `pytest` suites in this directory against a real
S32K344 evaluation board. Work through the sections in order; later steps depend on earlier ones.

## 1. Environment prerequisites

- [ ] ARM GNU toolchain (`arm-none-eabi-gcc`, `arm-none-eabi-gdb`) installed and on `PATH`
- [ ] Working build environment (`cmake`, `ninja`) as documented in `doc/learning/setup`
- [ ] Python >= 3.10 installed
- [ ] Python test dependencies installed:
      ```
      cd test/pyTest
      pip install -r requirements.txt
      ```
- [ ] `udstool` installed (needed for `uds/test_udsToolRDBI.py`):
      ```
      cd tools/UdsTool
      pip install .
      ```
- [ ] Linux environment (native or WSL) — `target_s32k344.toml` expects `/dev/ttyACM0` and SocketCAN `can0`

## 2. Hardware setup

- [ ] S32K344 evaluation board powered and connected to the host via USB
- [ ] P&E Micro debug probe connected to the board's debug connector
- [ ] `pegdbserver_console` running with the correct device string:
      ```
      sudo ./pegdbserver_console -startserver -device=NXP_S32K3xx_S32K344F2M0M11
      ```
- [ ] CAN transceiver connected to the board's FlexCAN pins and wired to the host CAN adapter
- [ ] Host SocketCAN interface `can0` up, e.g.:
      ```
      sudo ip link set can0 up type can bitrate 500000
      ```
      (must match the baudrate configured in
      `executables/referenceApp/platforms/s32k3xx/bspConfiguration/include/bsp/can/canConfiguration.h`
      — currently `BAUDRATE_HIGHSPEED`)
- [ ] (Optional) External hardware tester board connected and visible as `/dev/ttyACM1`
      — required only for `--target=s32k344_with_hwtester` tests

## 3. Build the reference application

- [ ] Configure the build for the S32K344 target:
      ```
      mkdir cmake-build-s32k344
      cd cmake-build-s32k344
      cmake -DOPENBSW_PLATFORM=s32k3xx -DCPU_S32K344=1 ..
      ```
- [ ] Build:
      ```
      cmake --build . --target app.referenceApp
      ```
- [ ] Confirm the ELF exists at the exact path expected by `target_s32k344.toml`:
      ```
      cmake-build-s32k344/application/app.referenceApp.elf
      ```

## 4. Board bring-up verification

- [ ] Flash manually once to validate the toolchain/debugger path:
      ```
      arm-none-eabi-gdb -batch -x flash.gdb ../../cmake-build-s32k344/application/app.referenceApp.elf
      ```
      (run from `test/pyTest`)
- [ ] Verify the board boots — watch the serial console (`/dev/ttyACM0`, 115200 baud) for:
  - [ ] boot start: `INFO: Run level 1`
  - [ ] boot complete: `DEBUG: Run level 8 done` (within `max_time = 1.0` s per `[boot]` config)
- [ ] Interactively send a console command and confirm the response `Console command succeeded`
- [ ] Validate the toml config parses correctly before running pytest:
      ```
      python target_info.py --target=s32k344 --no-restart
      ```

## 5. Test execution (in order)

- [ ] CAN smoke test:
      ```
      pytest --target=s32k344 can/test_can.py -v
      ```
- [ ] Console tests:
      ```
      pytest --target=s32k344 console/ -v
      ```
      covers `test_adc.py`, `test_lc_reboot.py`, `test_lifecycle.py`, `test_logger.py`,
      `test_restart.py`, `test_stats_cpu.py`, `test_stats_stack.py`
- [ ] UDS diagnostics tests:
      ```
      pytest --target=s32k344 uds/ -v
      ```
      covers `test_DiagSession.py`, `test_RDBI.py`, `test_WDBI.py`, `test_TesterPresent.py`,
      `test_udsToolRDBI.py`
- [ ] Full suite without per-test restarts (faster):
      ```
      pytest --target=s32k344 --no-restart
      ```
- [ ] Full suite with per-test restarts (more rigorous):
      ```
      pytest --target=s32k344
      ```
- [ ] (Optional, needs hwtester board) Hardware loopback tests:
      ```
      pytest --target=s32k344_with_hwtester
      ```

## 6. Results recording

- [ ] Record pass/fail counts per suite (date, board revision, git commit hash)
- [ ] File issues for any test that passes on `s32k312` or `posix` but fails on `s32k344`

## 7. Troubleshooting

| Symptom | Things to check |
| --- | --- |
| Serial device not found | Board enumerates as something other than `/dev/ttyACM0` — update `port` in `target_s32k344.toml` or re-plug USB |
| `arm-none-eabi-gdb` flash fails | `pegdbserver_console` running? correct `-device=NXP_S32K3xx_S32K344F2M0M11` string? probe firmware up to date? |
| Boot timeout (`wait_for_boot_complete` fails) | `max_time = 1.0` too short for cold boot — try increasing; verify flash succeeded; check watchdog reset loop |
| `send_command` fails | Console echo/`write_byte_delay = 0.01` mismatch; verify `send_command_expected` string matches actual console output |
| CAN tests fail | `can0` interface up (`ip link show can0`)? bitrate matches firmware config? transceiver powered and termination resistors fitted? |
| UDS tests fail | CAN smoke test must pass first; check `udstool` installed for `test_udsToolRDBI.py` |
