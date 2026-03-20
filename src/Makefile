
DTS_FILE=adlink-fpga-int-from-fpga
OVERLAY_NAME := "FPGA-X-INT Device Tree Overlay"

#obj-m := adlink-base-gpio.o adlink-fsync-gpio.o adlink-pps-gpio.o adlink-pps-mcu.o adlink-pps-gen-gpio.o adlink-pps-i210.o
obj-m := adlink-fpga-int.o
#rqx-fpga.o
#tegra194_gte_test.o

.PHONY: all
all: modules dtbo

modules:
	make -C /lib/modules/`uname -r`/build M=`pwd` modules

dtbo:
	dtc -O dtb -o $(DTS_FILE).dtbo -@ $(DTS_FILE).dts
	sudo cp -rf $(DTS_FILE).dtbo /boot
	
clean:
	rm -rf *.o *.ko *.mod.* *.symvers *.order *.mod.cmd *.mod .*.cmd
