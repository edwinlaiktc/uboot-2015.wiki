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
<br>

### Multi Mode DDR Controller (MMDC)
Now it's time to go through DRAM! Hooray~! <br>
No matter you knew it or not, the very first and necessary stuff that CPU have to do is waking DRAM up.<br>
In order to do that, CPU have to give the correct clock and arguments to let DRAM know what it is. <br>
And that's what we called DRAM initialized and DRAM calibration.<br>
I won't mention it very detail here, so... let Spec torture you, and you will figure it out, lol.<br>
<br>
Here is some information form iMX6 Documents : <br>
MMDC Initialized (Spec page 3818)<br>
MMDC1 : 0x021b0000 | MMDC2 : 0x021b4000 <br>
#### DRAM INFORMATION
Here is the DRAM I used in this case.

| Manufacturer | Part Number | Clock Freq | MMDC Chanel | Gb per CS | Chip Select | Bank | Row | Col | Data Width |
| ----------- | ------------ | -------------- | ------------ | ------------- | ------------ | ----------- | ----------- | ----------- | ----------- |
| None | None | 400MHz | MMDC0 | 4 | 2 | 8 | 14 | 10 | 32 |

#### Initialized DRAM
```c
DATA 4 0x021b001c 0x00008000    // MMDC0_MDSCR, set the Configuration request bit during MMDC set up
DATA 4 0x021b085c 0x1b5f0107    // LPDDR2 ZQ params
DATA 4 0x021b0800 0xa1390000    // DDR_PHY_P0_MPZQHWCTRL, enable one time ZQ calibration
```
#### Calibration
Actually, we have to calibrate correct value before. <br>
When the iMX6 boot up, it won't calibrate data eye, it will just write the register directly instead.<br>
![820](https://user-images.githubusercontent.com/27261252/49934247-cda89980-ff08-11e8-95a3-24679222e5cf.JPG)
```c
DATA 4 0x021b0890 0x00400000    //ca bus abs delay 
DATA 4 0x021b0848 0x24282826    //Read calibration 
DATA 4 0x021b0850 0x383a443e    //Write calibration 
DATA 4 0x021b083c 0x20000000    //dqs gating dis
DATA 4 0x021b0840 0x0

// Read Data Bit Delay
// MMDC PHY Read DQ Byte # Delay Register
DATA 4 0x021b081c 0x00000000    // DDR_PHY_P0_MPREDQBY0DL3
DATA 4 0x021b0820 0x44444444    // DDR_PHY_P0_MPREDQBY1DL3
DATA 4 0x021b0824 0x66666666    // DDR_PHY_P0_MPREDQBY2DL3
DATA 4 0x021b0828 0x00000000    // DDR_PHY_P0_MPREDQBY3DL3
// Write Data Bit Delay
// MMDC PHY Write DQ Byte # Delay Register
DATA 4 0x021b082c 0xf3333333    //all byte 0 data & dm delayed by 3
DATA 4 0x021b0830 0xe2222222    //all byte 1 data & dm delayed by 3
DATA 4 0x021b0834 0xf3333333    //all byte 2 data & dm delayed by 3
DATA 4 0x021b0838 0xf3333333    //all byte 3 data & dm delayed by 3

DATA 4 0x021b08b8 0x00000800	// Measure Unit Register, force measurement[11]
```
#### MMDC Configuration
Memory controller also decide what timing that DRAM is going to run,<br>
Such as tRCD, tRAS .etc. <br>
Make sure your timing are compatible with speed and other parameters.<br>
```c
DATA 4 0x021b0004 0x00020036    // MMDC0_MDPDC
DATA 4 0x021b0008 0x00000000    // MMDC0_MDOTC
DATA 4 0x021b000c 0x444961a5    // MMDC0_MDCFG0
DATA 4 0x021b0010 0x00160e83    // MMDC0_MDCFG1
DATA 4 0x021b0014 0x000000dd    // MMDC0_MDCFG2

DATA 4 0x021b0018 0x00001748    // MMDC0_MDMISC
DATA 4 0x021b001c 0x00008000    // MMDC0_MDSCR
DATA 4 0x021b002c 0x149F26D2    // MMDC0_MDRWD;
DATA 4 0x021b0030 0x00000010    // MMDC0_MDOR
DATA 4 0x021b0038 0x0021099B    // MMDC0_MDCFG3LP
DATA 4 0x021b0040 0x00000017    // CS0_END 
DATA 4 0x021b0400 0x11420000    // MMDC0_MAARCR ADOPT optimized priorities
DATA 4 0x021b0000 0x83110000    // MMDC0_MDCTL

DATA 4 0x021b001c 0x003f8030    // MRW: BA=0 CS=0 MR_ADDR=63 MR_OP=0
DATA 4 0x021b001c 0xff0a8030    // MRW: BA=0 CS=0 MR_ADDR=10 MR_OP=ff
DATA 4 0x021b001c 0xc2018030    // MRW: BA=0 CS=0 MR_ADDR=1  MR_OP=c2
DATA 4 0x021b001c 0x05028030    // MRW: BA=0 CS=0 MR_ADDR=2  MR_OP=6. tcl=8, tcwl=4
DATA 4 0x021b001c 0x02038030    // MRW: BA=0 CS=0 MR_ADDR=3  MR_OP=2.drive=240/6
```
Finally, set the default clock gate to save power.<br>
```c
DATA 4 0x021b0800 0xa1390003    // DDR_PHY_P0_MPZQHWCTRL, enable automatic ZQ calibration
DATA 4 0x021b0020 0x00001800    // MMDC0_MDREF
DATA 4 0x021b0818 0x0           // DDR_PHY_P0_MPODTCTRL
DATA 4 0x021b0004 0x00025576
DATA 4 0x021b0404 0x00011006
DATA 4 0x021b001c 0x00000000
```

 * Checkout the full file on my [GitHub](https://github.com/edwinlaiktc/uboot-2015/blob/master/board/freescale/mx6_ktc/mx6q_lpddr2.cfg)

<div align="center">
  <a href="https://github.com/edwinlaiktc">
    <img src="https://user-images.githubusercontent.com/27261252/49929350-41dd4000-fefd-11e8-99f7-d7067f204b56.png" alt="edwin" />
  </a>
![Edwin](https://user-images.githubusercontent.com/27261252/49929350-41dd4000-fefd-11e8-99f7-d7067f204b56.png)