# Quick How To

## Getting the Zephyrboards code

### Setup Python Virtual Environment

```shell
rm -rf workspace-zephyrboards && mkdir workspace-zephyrboards && cd workspace-zephyrboards

python3.10 -m venv --clear --copies --prompt="$(basename $(pwd))[$(python3.10 --version)]" .env
source .env/bin/activate

pip3 install --upgrade pip
pip3 install --upgrade setuptools
```

### Installing `west` and cloning the repositories

```shell
pip3 install --upgrade west

west init -m https://github.com/rexut/zephyrboards.git --mr devel/albg-pcb-ruler
west update
```

### Installing additional Python dependencies

Also [export the Zephyr CMake](https://docs.zephyrproject.org/latest/build/zephyr_cmake_package.html#cmake-pkg) package.

```shell
west zephyr-export
pip3 install --upgrade --requirement zephyr/scripts/requirements.txt
```

Looking for the two CH32X035 based boards:

```shell
west boards | grep usb_pdmon
west boards | grep albg_pcb_ruler_ch32x035
```

## Build OpenOCD with WCH-LinkE support

**Execute all commands inside your local workspace (folder `workspace-zephyrboards`)!**

```shell
wget https://raw.githubusercontent.com/dragonlock2/miscboards/refs/heads/main/wch/SDK/riscv-openocd.tar.xz

tar xvf riscv-openocd.tar.xz
cd riscv-openocd

./bootstrap
CFLAGS=-Wno-error=implicit-function-declaration ./configure --disable-werror --enable-wlinke --disable-ch347
make
```

## Build Zephyr upstream `blinky` for the two CH32X035 based boards

**Execute all commands inside your local workspace (folder `workspace-zephyrboards`)!**

### ALBG PCB Ruler CH32X035C8T6

```shell
west build -p -b albg_pcb_ruler_ch32x035 -d build/albg_pcb_ruler zephyr/samples/basic/blinky
```

Optional programm the target:

```shell
export WCH_RISCV_OPENOCD_BIN=$(pwd)/riscv-openocd/src/openocd
west flash -d build/albg_pcb_ruler
```

### USB-PD Module

```shell
west build -p -b usb_pdmon -d build/usb_pdmon zephyr/samples/basic/blinky
```

Optional programm the target:

```shell
export WCH_RISCV_OPENOCD_BIN=$(pwd)/riscv-openocd/src/openocd
west flash -d build/usb_pdmon
```