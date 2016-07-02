**SETTING The Ublox M8T**

o 1 Setting sérial port speed


Download and use the latset Ucenter, you can download it on Ublox site

https://www.u-blox.com/en/product/u-center-windows
 
By défault the port speed is often a 9600 bauds, for the first connexion attempt try 9600bauds, if you are not on the right speed you will see the settings but you wont be able to change them correctly. Once connected to the Ublox  , on main menu go to view>>configuration view, you can go in the PRT page to set serial speed a 115200bauds. click on send and go to the CFG page, click send again to save settings in flash (else modification will be lost at power off, do this each time you change a setting in Ucenter)

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Config_M8T.jpg) 

o 2 Set GNSS constellation

Go to the GNSS page, check that GPS , Glonass and SBAS are enable like this , other GNSS constellation like QZSS orBeidou or Gallileo can be enable too

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Config_M8T_3.jpg)


o 3 Set M8T refresh frequency

By default the M8T is set to run at 5Hz, to get better résults on mobile rover like drones, you can raise the update frequency to 10Hz, go to the rate page and change the measureùent peiod from 200ms to 100ms to change the measurement frequency to 10Hz

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Config_M8T_4.jpg)

o 4 Enable RAW output with RAWX and SFRBX

Go to the MSG(messages)page, On message go to 02-15 RXM-RAWX and check UART1 and USB port on , do the same for 02-13 RXM-SFRBX , save setting with send and send in the CFG page, your M8T is now ready for RTKlib

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Config_M8T_1.jpg)


![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Config_M8T_2.jpg)    