   **INSTALLATION**   

- Install a working raspbian imange on the Raspberry pi
 
 To install system on a raspberry pi 2 with the touchscreen you can download a raspian image with all the touchscreen drivers preinstalled here :

https://drive.google.com/file/d/0B2SuLGFxizpVMzRtODVkN0tZVjA/view?usp=sharing

Create a bootable SD card with the downloaded disk image, you can use Rufus for that : 

https://rufus.akeo.ie/ 

- Copy the RTKBASE folder in the /home/pi folder 
- launch the RTKBASE file in the RTKBASE folder to start the GUI, the is also a RTKBASE.sh script , you can use it to launch the GUI at startup in the autostart file of raspian in the folder /etc/xdg/lxsession/LXDE-pi/ .Edit the autostart file and add the path of the RTKBASE.sh :

 @/etc/xdg/lxsession/LXDE-pi/RTKBASE.sh

If you dont use the RTKBASE.sh script to launch the GUI, some graphics may not appear and the power off button will not work. you have to lauch the GUI as root to make it work for the moment (I'm still looking for the good trick to to a clean shutdown)

You can build the software with graphic interface (**I**) or terminal (**II**)


**I Building with Qt**

- 1.) Create the static library: From a terminal (in the lib folder) run : 

`chmod +x make_library.sh`

`./make_library.sh`

The file librtk.appear if the construction of the library was carried out optimally. The file must rtklib.hremain at the same level as librtk.a. 

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Libraryinstall.jpg)

- 2.) Compile .pro files and project: 

 o Compiling with Qt4: Launch the .pro file. Make a "clean all" then "run qmake" then "Build All" then "run". The RTKBASE interface must embark. Otherwise, go to 3.); 


**II Building with terminal and Qmake**

Install qmake with 

`sudo apt-get install qt4-qmake` 

in the RTKBASE folder enter the following command to compile RTKBASE : `

`./build_rtkbase.sh`

Now you can run the software by typing in the terminal :
`./RTKBASE`
  

Note : File access Rights  Think about putting rights into "execution" of the .pro well as executable file. 
Warning: Raspberry does not maintain an updated clock! Copying new filescompile may result in errorbecause the Raspberry notes file change schedules in the future ... Check the time, adjust, via GPS or internet (automatic)!  


- Conf files:  Some configuration files "type" are included in the source code folder. They are at used to launch the "Rover" mode.   



- Note that:
  
1. ) To perform the "NTRIP caster" must use "static";
2. ) For the calculation on phase L1 must be used "kinematic";
3. ) For differential on the code use the "dgps" mode. 