# Spindle Motor Firmware Project
This is a project template for using the STM32-base project with a STM32F1 series device. See the [STM32-base project](https://github.com/STM32-base/STM32-base) for more information on how to get started with this template.

**Note:** If you want to report an issue for this template, please report it on the [STM32-base project](https://github.com/STM32-base/STM32-base).

# Setup
Download this repo in a folder that has other STM32 files setup.

Create symbolic links to STM32-Base and STM32-base-STM32Cube after downloading from github STM32-base.

In the directory folder, open a new terminal:

```
ln -s ../../STM32-Base
```

```
ln -s ../../STM32-base-STM32Cube
```

The folder structure should look like this so all of the premade make files will work.
```
.
├── projects
│   ├── spindle_motor_firmware
│   │   └── bin
│   │       ├── stm32_bin_image.bin
│   │       └── stm32_executable.elf
│   └── ..
├── stlink-1.9.0
├── STM32-base
├── STM32-base-STM32Cube
└── tools
    ├── arm-none-eabi
    │   ├── bin
    │   ├── include
    │   └── lib
    ├── bin
    ├── include
    ├── lib
    └── ..

```

# Firmware Update

After updating the firmware `main.c`, open a terminal in `spindle_motor_firmware` folder and type
- `make` to compile the firmware
- `make flash` to flash the firmware to the device.

Compiled firmware will be in `./bin`.


