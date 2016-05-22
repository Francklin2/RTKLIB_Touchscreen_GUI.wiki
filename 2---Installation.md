   **I. INSTALLATION**   

- 1.) Create the static library: From a terminal (in the lib folder) start ./make-library.sh order. The file librtk.appear if the construction of the library was carried out optimally. The file must rtklib.hremain at the same level as librtk.a. 

![](http://z1300clubdefrance.pagesperso-orange.fr/wiki/Libraryinstall.jpg)

- 2.) .pro files and project: Launch the .pro file in QT. Make a "clean all" then "run qmake" then "Build All" then "run". The RTKBASE interface must embark. Otherwise, go to 3.);   
- 3.) File access Rights  Think about putting rights into "execution" of the .pro well as executable file.Warning: Raspberry does not maintain an updated clock! Copying new filescompile may result in errorbecause the Raspberry notes file change schedulesin the future ... Check the time, adjust, via GPS or internet (automatic)!  


- Conf files:  Some configuration files "type" are included in the source code folder. They are at used to launch the "Rover" mode.   



- Note that:
  
1. ) To perform the "NTRIP caster" must use "static";
2. ) For the calculation on phase L1 must be used "kinematic";
3. ) For differential on the code use the "dgps" mode. 