The Xilinx data2mem dump bitstream commands mode outputs information on some of the registers required to overvolt.
This is the data2mem partial output after changing CTL1 and Mask registers using prjxray

Write of CTL1 (Control 1) register with 0x0003E018 CTL1 value.
    BSPI_STOP_AT_DESYNCH (BPI/SPI state machine terminate at DESYNC, not EOS.)       = off.
    PER_FRAME_CRS        (Force check CRC after each FDRI frame and FAR)             = off.
    ICAP_ENCRYPT         (Force ICAP to accept encrypted bitstream)                  = off.
    ICAP_SWITCH_AUTO     (ICAP auto switch mode)                                     = off.
    ICAP_SWITCH_EN       (Enable ICAP auto switch on ICAP port)                      = off.
    VGG_FLAT_GAIN_SEL    (Controls Vgg flat voltage level)                           = 31.
    ADRV_SPLY_ENABLE     (Enable address supply generators in HCLK for selected row) = off.
    EN_TALL_MFW          (Enable mfw to write to all rows)                           = off.
    VGG_NEG_GAIN_SEL     (Controls Vgg neg voltage level)                            = 0.
    VGG_OPT_GAIN_SEL     (Sets the low temp gain system to g < 1 or g > 1)           = on.
    ENABLE_VGG_CLAMP     (Turns on Vgg clamp)                                        = on.
    DIS_VGG_REG          (Turns off Vgg regulation system)                           = off.
    MODE_TEST1           (Observe internal signals through mode pins)                = off.
    MODE_TEST0           (Observe internal signals through mode pins)                = off.

you can set mask to 0x3e7dc
and CTL1 to 0x3e7dc
The only FPGA this has been tested with is one xc7z010clg400-1 on a EBAZ4205.
and then change the VCCAUX voltage to 3.3V and VCCP to something between 2.1 and 2.2V.
VCCAUX is TP3 on the EBAZ4205, and VCCP is TP4 on the EBAZ4205.
The FPGA will need lots of extra cooling if you want to attempt doing this.
PicoRV32 ran at 633MHz with this, and VexRiscV ran at 366MHz.
Very simple logic might run at over 1GHz too.
I tested this on a EBAZ4205 FPGA board mostly because they are really inexpensive in case something burns up.