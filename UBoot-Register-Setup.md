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

### CPU Clock Register
