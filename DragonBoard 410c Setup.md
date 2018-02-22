# DragonBoard 410c Setup Notes

## Linux Environment Setup

### Modify getty service for color terminal

`systemctl edit serial-getty@ttyMSM0`

Enter the following and save

```
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin root --keep-baud 115200,38400,9600 %I linux
```

### Install package for `resize` commando

`sudo apt install xterm`

## Build Kernel and Device Tree

export ARCH=arm64
export CROSS_COMPILE=<path to your GCC cross compiler>/aarch64-linux-gnu-
make defconfig distro.config
make -j9 Image.gz dtbs KERNELRELEASE=4.9.56-linaro-lt-qcom
make -j9 modules KERNELRELEASE=4.9.56-linaro-lt-qcom
make modules_install KERNELRELEASE=4.9.56-linaro-lt-qcom INSTALL_MOD_STRIP=1 INSTALL_MOD_PATH=<folder>

./skales/dtbTool -o dt.img -s 2048 arch/arm64/boot/dts/qcom/

./skales/mkbootimg --kernel arch/arm64/boot/Image.gz \
                   --ramdisk initrd.img-4.9.56-linaro-lt-qcom \
                   --output boot-carrier.img \
                   --dt dt.img \
                   --pagesize 2048 \
                   --base 0x80000000 \
                   --cmdline "root=/dev/disk/by-partlabel/rootfs rw rootwait console=ttyMSM0,115200n8"

## Updating Image

## I2S Configuration

### I2S Primary
i2s1_sclk = 113
i2s1_mclk = 116
i2s1_ws   = 110
i2s1_d0   = 114
i2s1_d1   = 115

### I2S Secondary (HDMI)
i2s2_sclk = 118
i2s2_ws   = 117
i2s2_d0   = 119

### Notes

I2S Secondary works for MI2S_QUATERNARY as output and MI2S_TERTIARY as input. MI2S_PRIMARY we are unsure if it was working.
