# Linux-Kernel Build

Linux Kernel for UBoot is very easy to build,<br>
but the thing we care about is which version of kernel is going to used.<br>
Moreover, how UBoot switch to the kernel, have you ever met __"bad zImage"__ error message?<br>

## Build Kernel
### Download Kernel Source Code
Here is the Official website of Linux kernel.<br>
I picked 4.9 since this one is stablest from my experience.<br>
[Kernel.org](https://www.kernel.org/)

### Build it up!
To make the kernel we have to pick the modules that we want to include into kernel<br>
, build them as module, or even disable them.<br>
To choose what module you want run "__make <defconfig>__" for it. And it will create a .config file for you.<br>
then run "__make menuconfig__" to customize your own kernel!
```bash
make imx_v6_v7_defconfig
make menuconfig
```
![Menuconfig](https://user-images.githubusercontent.com/27261252/49979025-1a7f8500-ff88-11e8-94c7-8d65a756690a.png)
<br>
Make it ! Don't forget to install modules~
```bash
export KERNEL_SRC=$PWD
export ARCH=arm
export CROSS_COMPILE=arm-linux-gnueabihf-

make -j 12 zImage dtbs modules

make INSTALL_MOD_PATH=./modules modules_install
```
Kernel will be made as zImage in directory : __./arch/arm/boot__<br>
![kernel](https://user-images.githubusercontent.com/27261252/49979601-b1e5d780-ff8a-11e8-863f-dab4da3e4dd2.png)
<br>
Module will be make as .ko file in directory : __./modules/lib/modules__<br>
![module](https://user-images.githubusercontent.com/27261252/49979718-32a4d380-ff8b-11e8-907e-b654146f72b9.png)
<br>

### Bump
Copy Kernel to your SD Card
```bash
cp ./arch/arm/boot/zImage /mnt
```

### DONE
Let's watch the result<br>
![kboot](https://user-images.githubusercontent.com/27261252/49979779-8ca59900-ff8b-11e8-8e87-c2530342cdc6.png)

## How it works?
In UBoot, if you look into it deeper, there is a place hard code the environment args.<br>
Using `printenv` in UBoot image can dump all the script command and parameters from source code.<br>
<br>
For loading kernel, UBoot will run the __loadimage__ which equivalent to following command:
 * NOTE : You might found your UBoot using __fatload__ instead, that's fine. I'll explain it in Busybox Page.
```bash
# ext4load <interface> [<dev[:part]> [<addr> [<filename> [bytes [pos]]]]]
ext4load mmc 1:1 0x12000000 zImage 
```
This command will load kernel to the specific address in the flash device we used.<br>
Whenever, Uboot run __boot__, it will fetch the kernel at the address, and start kernel.<br>

<div align="right">
  <a href="https://github.com/edwinlaiktc">
    <img src="https://user-images.githubusercontent.com/27261252/49929350-41dd4000-fefd-11e8-99f7-d7067f204b56.png" alt="edwin" />
  </a>
</div>