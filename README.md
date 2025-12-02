
STM32_KPK - Minimal SDK for STM32F103 bootloader + kernel skeleton
=================================================================

This archive contains a **starter project** with: 
- Bootloader skeleton (uses STM32Cube HAL; see notes)
- Kernel skeleton (buildable with arm-none-eabi toolchain)
- Packing script `pack_boot.py` to create `boot.stm1`
- Makefiles and linker script templates

IMPORTANT:
- You must install **arm-none-eabi-gcc** toolchain and **STM32Cube HAL** (or use STM32CubeIDE).
- FATFS, ILI9341, and full HAL drivers are referenced but not bundled (placeholder stubs are present).
- This is a starting point — integrate your HAL drivers (MX generated) and platform specifics.

Folder structure
----------------
- bootloader/      - Bootloader source (HAL-based skeleton)
- kernel/          - Kernel source and linker script
- libs/            - Small helper libraries (uart, utils, stub drivers)
- tools/pack_boot.py - Script to pack kernel.bin -> boot.stm1
- build/           - output (created after building)

How to build
------------
1. Install arm-none-eabi toolchain.
2. Build kernel:
   $ cd kernel
   $ make
   This produces kernel.bin

3. Pack kernel into boot.stm1:
   $ python3 ../tools/pack_boot.py kernel/build/kernel.bin kernel/build/boot.stm1

4. Build bootloader:
   The bootloader is HAL-based and expects STM32Cube HAL headers/libraries.
   You can import this into STM32CubeIDE or adapt the supplied Makefile and link against HAL.

Flash bootloader binary to 0x08000000 (use STM32CubeProgrammer).

Notes
-----
- The provided sources are intentionally minimal and annotated. Integrate your platform-specific initialization (clocks, SPI, FATFS).
- If you want, I can expand any specific driver (ILI9341, FATFS integration, SD card SPI) into full source files.

