The Xilinx data2mem dump bitstream commands mode outputs information on some of the registers required to overvolt.<br>
This is the data2mem partial output after changing CTL1 and Mask registers using prjxray<br>
<br>
Write of CTL1 (Control 1) register with 0x0003E018 CTL1 value.<br>
    BSPI_STOP_AT_DESYNCH (BPI/SPI state machine terminate at DESYNC, not EOS.)       = off.<br>
    PER_FRAME_CRS        (Force check CRC after each FDRI frame and FAR)             = off.<br>
    ICAP_ENCRYPT         (Force ICAP to accept encrypted bitstream)                  = off.<br>
    ICAP_SWITCH_AUTO     (ICAP auto switch mode)                                     = off.<br>
    ICAP_SWITCH_EN       (Enable ICAP auto switch on ICAP port)                      = off.<br>
    VGG_FLAT_GAIN_SEL    (Controls Vgg flat voltage level)                           = 31.<br>
    ADRV_SPLY_ENABLE     (Enable address supply generators in HCLK for selected row) = off.<br>
    EN_TALL_MFW          (Enable mfw to write to all rows)                           = off.<br>
    VGG_NEG_GAIN_SEL     (Controls Vgg neg voltage level)                            = 0.<br>
    VGG_OPT_GAIN_SEL     (Sets the low temp gain system to g < 1 or g > 1)           = on.<br>
    ENABLE_VGG_CLAMP     (Turns on Vgg clamp)                                        = on.<br>
    DIS_VGG_REG          (Turns off Vgg regulation system)                           = off.<br>
    MODE_TEST1           (Observe internal signals through mode pins)                = off.<br>
    MODE_TEST0           (Observe internal signals through mode pins)                = off.<br>
<br>
you can set mask to 0x3e7dc<br>
and CTL1 to 0x3e7dc<br>
The only FPGA this has been tested with is one xc7z010clg400-1 on a EBAZ4205.<br>
and then change the VCCAUX voltage to 3.3V and VCCP to something between 2.1 and 2.2V.<br>
VCCAUX is TP3 on the EBAZ4205, and VCCP is TP4 on the EBAZ4205.<br>
The FPGA will need lots of extra cooling if you want to attempt doing this.<br>
PicoRV32 ran at 633MHz with this, and VexRiscV ran at 366MHz.<br>
Very simple logic might run at over 1GHz too.<br>
I tested this on a EBAZ4205 FPGA board mostly because they are really inexpensive in case something burns up.<br>