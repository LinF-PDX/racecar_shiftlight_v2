# Racecar shift light firmware

This project brings up the NUCLEO-F072RB for a future shift light and gear
indicator. The current firmware initializes STM32 HAL, the system clock,
GPIO and USART2, then blinks the onboard green LED. Vehicle data acquisition,
shift logic and gear indication are planned.

**Verified on Windows** — LD2 blinking and ST-LINK debugging.
macOS has not been tested.

## Hardware and blink test

The STM32F072RBT6 is an Arm Cortex-M0 in an LQFP64 package with 128 KiB
of flash and 16 KiB of SRAM. The system runs from the internal 48 MHz
HSI48 oscillator with AHB and APB1 dividers set to 1.

| Pins | Configuration in `firmware.ioc` | Current use |
| --- | --- | --- |
| PA5 | LD2, low-speed push-pull output, no pull | Green LED, initially low |
| PC13 | B1 blue button, falling-edge EXTI13 | No button handling |
| PA2 / PA3 | USART2 asynchronous TX / RX | Initialized at 38,400 baud, 8N1, no flow control in `main.c`. No application traffic |
| PA13 / PA14 | SWDIO / SWCLK | ST-LINK programming and debugging |
| PC14 / PC15 | LSE oscillator pins | Reserved in CubeMX |
| PF0 / PF1 | HSE oscillator pins, external clock input on PF0 | Reserved in CubeMX |

After reset, the loop in `Core/Src/main.c` toggles LD2 and calls
`HAL_Delay(1000)`. Expect about one second on and one second off per cycle.
The LED stays in its current state while the debugger halts the CPU.

## Development tools

The installed Windows STM32 bundle executables reported these versions.

| Tool | Version |
| --- | --- |
| Arm GCC (`arm-none-eabi-gcc`, GNU Tools for STM32) | 15.3.1 |
| CMake | 4.4.3 (project minimum 3.22) |
| Ninja | 1.13.2 |

`firmware.ioc` records STM32CubeMX 6.19.0 and STM32CubeF0 1.12.0.
These versions describe code generation. The project directory
includes the HAL and CMSIS sources needed to build without running CubeMX.

## Project layout

| Path | Contents |
| --- | --- |
| `Core/Inc/`, `Core/Src/` | Application, initialization, interrupt handlers and HAL configuration |
| `Drivers/` | STM32F0 HAL and CMSIS |
| `firmware.ioc`, `.mxproject` | CubeMX configuration and generation metadata |
| `CMakeLists.txt`, `CMakePresets.json`, `cmake/` | Targets, shared presets, toolchains and CubeMX source lists |
| `startup_stm32f072xb.s`, `STM32F072xx_FLASH.ld` | Startup code, vector table and memory layout |
| `.settings/`, `.clangd` | STM32 board and tool bundle metadata, clangd compilation database location |
| `build/` | Local build outputs, excluded from Git |

## Windows build, flash and debug

1. Install VS Code with ST's official STM32Cube extension and CMake Tools.
   Install the STM32 tool bundles for GCC, CMake, Ninja, STM32CubeProgrammer
   and the ST-LINK GDB server. Install the Windows ST-LINK USB driver if needed.
2. Open the `firmware/` folder in VS Code. Import the existing CMake project
   through the STM32 extension if prompted. Select the `Debug` configure
   preset, run **CMake: Configure**, then **CMake: Build** with `Debug`.
3. Connect a USB data cable to the board's ST-LINK port. In STM32CubeProgrammer,
   select ST-LINK and SWD, connect, open `build/Debug/firmware.elf`, download
   with verification enabled, then disconnect and reset the board. Check LD2.
4. For debugging, close any programmer connection. In VS Code's **Run and Debug**,
   select or create a local STM32 launch configuration for the STM32F072RBT6,
   ST-LINK over SWD and the Debug ELF. Set a breakpoint on
   `HAL_GPIO_TogglePin`, press F5 and resume to reach it. Disable the breakpoint
   and continue to observe uninterrupted blinking.

## Command-line build

Run from `firmware/` in PowerShell or a POSIX shell. Use a terminal with
CMake, Ninja and the Arm GNU bare-metal toolchain on `PATH`. The extension's
bundled programs may need their `bin` directories added to the terminal's
environment. Use a complete toolchain with Newlib Nano (`nano.specs`).

```sh
arm-none-eabi-gcc --version
cmake --version
ninja --version
cmake --preset Debug
cmake --build --preset Debug
```

For a size-optimized build without debug symbols, run the Release pair.

```sh
cmake --preset Release
cmake --build --preset Release
```

Each preset produces `firmware.elf` and `firmware.map` under its own
`build/Debug/` or `build/Release/` directory. Configure Debug for clangd
to find `build/Debug/compile_commands.json`.

## macOS setup and portability

Install the tools for the Mac's architecture (Apple silicon or Intel).
Use Arm GNU embedded GCC for the target. Run the version checks and Debug
commands above in a fresh checkout. Install the macOS STM32 programming
and debugging tools, then repeat the SWD and LED checks.

Keep filename case exact and create a separate build tree on each host.
CMake caches and compilation databases contain local paths. Keep local
overrides in `CMakeUserPresets.json` or VS Code workspace settings.

## Regenerating with STM32CubeMX

1. Start with a clean working tree. Open `firmware.ioc` with the recorded
   CubeMX and STM32CubeF0 versions. Check the CMake target and keep user
   code preservation enabled.
2. Keep edits to generated C files inside matching `USER CODE BEGIN` and
   `USER CODE END` markers. The blink loop body is in section `3`.
   Keep larger application modules in separate files.
3. Generate code into the existing project. Review changes to `.mxproject`,
   generated sources, drivers and CMake files, including path separators
   and line endings. Reconfigure, rebuild and repeat the blink test.
