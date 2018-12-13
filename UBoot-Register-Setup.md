## What's this
  iMX6 UBoot loaded related board config file, which been set when run `make defconfig`. <br>
The default config will link to the board register config file, that UBoot will read it and compiled it to the .imx UBoot binary. <br>
<br>
  The config file include register address and proper value which fit to your platform devices. <br>
Such as DRAM, UART, SD Card .etc.  With __incorrect__ value, iMX6 will initialized failed and caused no boot issue. <br>
<br>
  To understand all the register and how it works, you should follow the Documentation of iMX6 and if you were able to get and figure out the hardware layout will be the best. <br>
Moreover, to initialized DRAM, same as my case, JEDEC LPDDR Spec and DRAM calibration documentation are needed.
<br>

## Documentation
__NXP IMX6DQ__ : [iMX6 Document](https://www.nxp.com/products/processors-and-microcontrollers/arm-based-processors-and-mcus/i.mx-applications-processors/i.mx-6-processors/i.mx-6quad-processors-high-performance-3d-graphics-hd-video-arm-cortex-a9-core:i.MX6Q?tab=Documentation_Tab)

__LPDDR2__ : [Micron - 4Gb: x16, x32 Mobile LPDDR2 SDRAM S4](https://www.micron.com/~/media/documents/products/data-sheet/dram/mobile-dram/low-power-dram/lpddr2/u80m_4gb_mobile_lpddr2_s4_sdram.pdf)

__LPDDR2 Calibration__ : [i.MX6 Series DDR Calibration](https://www.google.com/url?q=https://www.nxp.com/files-static/32bit/doc/app_note/AN4467.pdf&sa=D&source=hangouts&ust=1544774165760000&usg=AFQjCNEa50Si2M5fOpLylQswoQjOVxBogQ)
<br>

## Config Setting
__Config Path__ : `./board/freescale/mx6_ktc/mx6q_lpddr2.cfg`
### General Setting
To boot with sd card, the following setup is necessary. <br>
```c
/* image version */
IMAGE_VERSION 2
BOOT_FROM      sd
```
### Clock Control Module(CCM)
To boot up processor, CPU clock should be enabled first.<br>
In my case, I enabled all clock, though I just need PLL1, 2, and 3.<br>
```c
// Start from : 0x020c 4000 ~ 0x020c 7fff (16kb)
DATA 4	0x020c4068 0xffffffff		
DATA 4	0x020c406c 0xffffffff		
DATA 4	0x020c4070 0xffffffff		
DATA 4	0x020c4074 0xffffffff		
DATA 4	0x020c4078 0xffffffff		
DATA 4	0x020c407c 0xffffffff		
DATA 4	0x020c4080 0xffffffff		
DATA 4	0x020c4084 0xffffffff	
```
Check out the document: <br>
![CCM memory map](https://user-images.githubusercontent.com/27261252/49929670-faa37f00-fefd-11e8-98fb-433ff1661bf1.JPG)
<br>
And don't forget to initialized DDR clock. <br>
By default, it will run 528 MHz which represent to data rate 1066. <br>
In my case, I'll run it as 400 MHz (800)
```c
// CCM Bus Clock Multiplexer Register(CCM_CBCMR)
DATA 4	0x020c4018  0x00020324
```
![4018](https://user-images.githubusercontent.com/27261252/49931491-eb263500-ff01-11e8-9739-cbd3723fa347.JPG)
![400Hz](https://user-images.githubusercontent.com/27261252/49931490-ea8d9e80-ff01-11e8-984b-84cd07571eb0.JPG)
<br>
Some other option like Switch FAST2 to DDR Dual-channel mapping can also be set, up to your requirement.
```c
DATA 4 0x00B00000  0x1
```

### IO Mux Control (IOMUXC) 
IOMUX is one of extremely important part of boot up sequence.<br>
In IOMUX, it will set DRAM type, and all the DSE(Drive strength field) and [ODT](https://en.wikipedia.org/wiki/On-die_termination) of physical pin.<br>
Common format as below : <br>
![588](https://user-images.githubusercontent.com/27261252/49932722-b5cf1680-ff04-11e8-878e-1b5f1bf9a31b.JPG)
<br>
Since my platform is LPDDR2, as well as single channel,<br>
I just initialized DQ0~3, instead of init all the data pin, same as DQS and DQM.<br>
```c
// DDR IO TYPE:				
DATA 4	0x020e0798 0x00080000	// IOMUXC_SW_PAD_CTL_GRP_DDR_TYPE 
DATA 4	0x020e0758 0x00000000	// IOMUXC_SW_PAD_CTL_GRP_DDRPKE 
				
// CLOCK:				
DATA 4	0x020e0588 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDCLK_0	
DATA 4	0x020e0594 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDCLK_1	
				
// ADDRESS:				
DATA 4	0x020e056c 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_CAS	
DATA 4	0x020e0578 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_RAS	
DATA 4	0x020e074c 0x00000338	// IOMUXC_SW_PAD_CTL_GRP_ADDDS 
				
// Control:				
DATA 4	0x020e057c 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_RESET
DATA 4	0x020e058c 0x00000000	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDBA2
DATA 4	0x020e059c 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDODT0
DATA 4	0x020e05a0 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDODT1
// Use GRP to cover SDWE, SDCKE0/1, SDBA2, CS0/1
DATA 4	0x020e078c 0x00000038	// IOMUXC_SW_PAD_CTL_GRP_CTLDS 
				
// Data Strobes:				
DATA 4	0x020e0750 0x00000000	// IOMUXC_SW_PAD_CTL_GRP_DDRMODE_CTL 
DATA 4	0x020e05a8 0x00003038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDQS0 
DATA 4	0x020e05b0 0x00003038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDQS1 
DATA 4	0x020e0524 0x00003038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDQS2 
DATA 4	0x020e051c 0x00003038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_SDQS3 
				
// Data:				
DATA 4	0x020e0774 0x00020000	// IOMUXC_SW_PAD_CTL_GRP_DDRMODE	
DATA 4	0x020e0784 0x00000038	// IOMUXC_SW_PAD_CTL_GRP_B0DS 
DATA 4	0x020e0788 0x00000038	// IOMUXC_SW_PAD_CTL_GRP_B1DS 
DATA 4	0x020e0794 0x00000038	// IOMUXC_SW_PAD_CTL_GRP_B2DS 
DATA 4	0x020e079c 0x00000038	// IOMUXC_SW_PAD_CTL_GRP_B3DS 
				
DATA 4	0x020e05ac 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_DQM0	
DATA 4	0x020e05b4 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_DQM1	
DATA 4	0x020e0528 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_DQM2	
DATA 4	0x020e0520 0x00000038	// IOMUXC_SW_PAD_CTL_PAD_DRAM_DQM3
```

![Edwin](https://user-images.githubusercontent.com/27261252/49929350-41dd4000-fefd-11e8-99f7-d7067f204b56.png)