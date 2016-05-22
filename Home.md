**Welcome to the RTKLIB_Touchscreen_GUI wiki!**

It's still under construction...., for now this a copy of the user manual


![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Mainscreen.jpg)


SUMMARY:

 Preliminary information: 

I. Installation: 
- 1.) Create the static library:
- 2.) and .pro project
- 3.) File access Rights  

II. use 
- 1.) Rover mode:
- 2.) In Base mode:
- 3.) Configuration files:


**Preliminary information:**

- This project was requested by a "private" sponsor with the objective of achieving a positioning system in real-time at low cost. The system is based on RTKLIB. It is expected beforewhile for UNIX systems and formatted to best suit a Raspberry Pi2 equipped with a touch screen.All calculation results are from RTKLIB functions and thus their accuracy is directly related. This GUI program is intended only to make them easyly accessible for a user using a UNIX OS,for a Base/Rover System.The software is built around Rtkrcv and Str2str two applications "CUI" of RTKLIB.This software is initially built to run under Rapsberry with a touchscreen, without a keyboard or mouse. You have to edit the UBX files to suit you configuration (RF link, Ntrip user andGNSS stream .  

- Note 1: At this stage the needs of the sponsor have yet to be evaluated through testing "in charge"rover/base that it will perform. Returns will adapt better to the GUI "Proven" needs. The changes will focus on the data to display the data to save in the point file, and on the basis of the method configuration options menu.  
- Note 2: It remains to operate the Base mode beyond the only radio connection (functional), and understand   the intricacies of str2str (Rtklib). These subtleties are on the command line allowing the transfer of  the position of the base to the rover via radio.     
 - Note 3:   The version used here is RTKLIB RTKLIB 2.4.2.p11, it can be updated to the latest version, just place    the latest sources files of RTKlib in the lib folder before recompiling in Qtcreator   
