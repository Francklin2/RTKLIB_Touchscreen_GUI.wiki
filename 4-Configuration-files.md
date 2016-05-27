**Configuration files**

- Some *.UBX configuration files are included in the /ConfFiles folder. They are used to launch the 6 "Rover" mode button. They can be edited manual in texedit to suit you configurations, but you have to keep the same filename. 

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/ConfFilesFolder.jpg)

The 6 UBX configuration files

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/ConfFilesUBX.jpg)

Inside the UBX files you can edit the input type, path and format (in blue), if you want to record a log for post processing, it can be activated in logstr1-type=file and in logstr1-path= you can add the path of a USB drive before the filename to record the log on it

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/ConfFilesPPP.jpg)

- For more detail about setting the conf files you can look the RTKLIB 2.42 manual in the /doc folder.

**-How to Get a free NTRIP account to test RTKBASE:**

**G**o to the GNSS data center to register : 

https://register.rtcm-ntrip.org/cgi-bin/registration.cgi

A world map of the Ntrip stations is avalaible here to find the nearest station:

https://igs.bkg.bund.de/map/map

When you have a user accout and password you have to setup the input stream (inpstr3 or inpstr2 if you want to use the NTRIP station as a base)

`inpstr3-path=login:password@www.euref-ip.net:2101/BRST0`


here `www.euref-ip.net:2101` is the provider adress and `/BRST0` is the name of the station you want to use. You can also use the windows GUI to brownse stations .
 



**Note that:** 

- To perform the "NTRIP caster" must use "static";

- For the calculation on phase L1 must be used "kinematic";

- For differential on the code to "dgps".