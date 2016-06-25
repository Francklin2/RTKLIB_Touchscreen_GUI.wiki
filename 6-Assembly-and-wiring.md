o 1 Mount Battery and Ubec
- Mount the battery plate to the main body and plug it to the Ubec via the power switch :
- Weld the positive from battery to the middle pin of the switch and weld the positive of the Ubec to one of the 2 free pin  of the switch
- Weld the GND of the battery plate on GND of the Ubec input

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Wiring_Ubec.jpg)

o 2 Wiring the Raspberry pi
- take the angled minu USB wire and cut it to hzvr zround 15 cm of wire
- plug the part lef of the Usb wire on the Usb port of the Raspberry pi( to find with one ,put ithe rapberry on the main body to see the port with a cap), use this to check with a tester if your wiring is correct (wire colors may change..)

You should get this

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Wiring_USB.jpg) 

- Connect the Ubec output to the GPIO of the rapsberry, the GPIO port is used by the touchescreen so we have to weld the wire on the other side of the PCB, you can refer to this GPIO map (remenber it's mirrored because it's on the other side)

![](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2012/06/Raspberry-Pi-GPIO-Layout-Model-B-Plus-rotated-2700x900.png)

- Weld the radio connector to the serial port of the raspberry, dont forget to cross TX and RX (Rpi2 TX wired to radio RX ands  Rpi2 RX wired to radio TX)

Wiring will be like this at the end :+1: 
![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Wiring_RTKbase.jpg)

- Mount the Raspberry on the main body with screws, plug the radio module , dont forget to put the SD card (not accessible when screen is mounted)

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Mounting_Rpi2.jpg)

-Mount the touchscreen,plug the HDMI dongle and plug the GNSS usb to the Raspberry, fix the antenna and front screen cover to the main body and RTKbase is ready 

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Mounting_Touchscreen.jpg)

