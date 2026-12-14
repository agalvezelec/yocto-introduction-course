# 02 U-boot
I used a remote WSL to compile the binaries and a Raspberry Pi 3b+ to run U-boot, debugging with a UART serial adapter.

![Serial connections](3bplus_setup.jpg)

![3B+ Pinout](RPI-3B-GPIO-Pinout.jpg)


Hardware connections:

- GND: USB GND
- GPIO14 (TX): USB RX 
- GPIO14 (RX): USB TX

The board was externally powered through the micro-usb connection.

Install dependencies in WSL: 

```bash
sudo apt update && sudo apt install -y libgnutls28-dev libssl-dev bison flex bc swig python3-dev device-tree-compiler 
```

The toolchain PATH was set from previous lesson. The make configuration argument for compiling u-boot for the 3B+ was copied from: https://git.u-boot-project.org/u-boot/u-boot/-/blob/main/doc/board/broadcom/raspberrypi.rst


```bash
make O=build rpi_3_b_plus_defconfig
```

Then all the required binaries are flashed to the vfat partition of the sdcard and the debugging session is started with `tio /dev/ttyUSB0`

The propietary binaries for 3B+ can be found in the same repository used in the lesson: [raspberrypi/firmware](https://github.com/raspberrypi/firmware/tree/master). Here we list these binaries inside the U-boot shell:

```bash
U-Boot> fatls mmc 0:1
    52624   bootcode.bin
  2959552   start.elf
    35272   bcm2710-rpi-3-b-plus.dtb
       65   config.txt
     7234   fixup.dat
            overlays/
   661200   u-boot.bin

6 file(s), 1 dir(s)

# printenv

U-Boot> printenv
arch=arm
baudrate=115200
board=rpi
board_name=3 Model B+
board_rev=0xD
board_rev_scheme=1
board_revision=0xA020D3
boot_targets=mmc usb pxe dhcp
bootcmd=bootflow scan
bootdelay=2
bootm_size=0x20000000
bootp_arch=b
bootp_vci=PXEClient:Arch:0000b:UNDI:003000
cpu=armv8
dhcpuboot=usb start; dhcp u-boot.uimg; bootm
ethact=lan78xx_eth
ethaddr=b8:27:eb:8e:a6:3d
fdt_addr=3af46020
fdt_addr_r=0x05600000
fdtcontroladdr=3af46020
fdtfile=broadcom/bcm2837-rpi-3-b-plus.dtb
kernel_addr_r=0x00080000
kernel_comp_addr_r=0x02000000
kernel_comp_size=0x03400000
loadaddr=0x1000000
preboot=usb start
pxefile_addr_r=0x05500000
ramdisk_addr_r=0x05700000
scriptaddr=0x05400000
serial#=000000002c8ea63d
soc=bcm283x
stderr=serial,vidconsole
stdin=serial,usbkbd
stdout=serial,vidconsole
usb_ignorelist=0x1050:*,
usbethaddr=b8:27:eb:8e:a6:3d
vendor=raspberrypi

Environment size: 837/16380 bytes
```
