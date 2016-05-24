**Configuration files**

- Some *.UBX configuration files are included in the /ConfFiles folder. They are used to launch the 6 "Rover" mode button. They can be edited manual in texedit to suit you configurations, but you have to keep the same filename. 

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/ConfFilesFolder.jpg)

The 6 UBX configuration files

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/ConfFilesUBX.jpg)

Inside the UBX files you can edit the input type, path and format (in blue), if you want to record a log for post processing, it can be activated in logstr1-type=file and in logstr1-path= you can add the path of a USB drive before the filename to record the log on it

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/ConfFilesPPP.jpg)

- For more detail about setting the conf files you can look the RTKLIB 2.42 manual in the /doc folder.

Note that : 

- To perform the "NTRIP caster" must use "static";

- For the calculation on phase L1 must be used "kinematic";

- For differential on the code to "dgps".