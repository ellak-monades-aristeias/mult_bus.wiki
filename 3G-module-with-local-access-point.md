#How to create a local access point which will be connected to the internet through a 3G module

#Connect the 3G module

Install some packages:

`sudo apt-get update`

`apt-get install wvdial ppp usb-modeswitch`

Connect the usb 3G module to the raspberry. Afterwards, run the command:

`sudo wvdialconf /etc/wvdial.conf`

Then, edit the file `/etc/wvdial.conf`. The `internet` option is the APN of the provider. The `Phone`, `Username` and `Password` are provider specific. The contents must be something like this:

    [Dialer Defaults]
    Modem = /dev/ttyACM0
    Init1 = ATZ
    Init2 = ATQ0 V1 E1 S0=0 &C1 &D2 +FCLASS=0
    Init3 = AT+CGDCONT=1,"IP","internet"
    Stupid Mode = 1
    Modem Type = USB Modem
    Phone = *99#
    ISDN = 0
    Username = { }
    Password = { }
    Baud = 460800

Start the wvdial

`sudo wvdial Defaults &`

This will create a network interface with name `ppp0`.