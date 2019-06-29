## How to compile and install the plugin ##

There are three versions of the plugin, one built using [RtAudio library](http://www.music.mcgill.ca/~gary/rtaudio/) which is free and open-source,  
another relying on [Bassasio library](https://www.un4seen.com/bassasio.html) which is closed-source and free for non-commercial use;  
and lastly one relying on [Portaudio library](http://portaudio.com/) which is free and open source.

* RtAudio plugin: due to ASIO sdk limitations it is not possible to load more than one ASIO driver at a time.  
This means a single ASIO source can be created in OBS. Duplication of the source however is still possible.  
* Portaudio plugin (released):  due to ASIO sdk limitations it is not possible to load more than one ASIO driver at a time.  
But several sources can be created with different channel selections.  
* Bassasio plugin: the Bassasio library is able to bypass the ASIO sdk limitations. As a result several ASIO devices can be used at the same time.  
Additionally, it is possible to create several ASIO sources from the same device with different channel selections (not duplicates).

Due to superiour capabilities we advise the use of the bassasio plugin if you are able to compile and build the plugin for yourself.

### Build instructions for bassasio plugin ###

#### Prerequisites: ####   

* Microsoft Visual Studio (tested on VS Community 2015 and 2017 but 2013 should work).
* Qt  : [donwload ffrom here](https://www.qt.io/download)  
* cmake-gui [download here](https://cmake.org/download/).    
* Download bassasio dll and lib from [Bassasio website](https://www.un4seen.com/download.php?bassasio13).    
(Be careful there are x86 and x64 versions of the dll and lib ; pick the versions according to your OBS Studio binary.)    

#### Compilation of Asio Plugin. ####
    
##### Instructions for compiling the plugin as stand-alone. #####
   
* Git clone this repo : https://github.com/pkviet/obs-asio/ : `git clone https://github.com/pkviet/obs-asio/`
* Git clone obs-studio: `git clone https://github.com/obsproject/obs-studio/`
* Create a build folder in obs-asio folder
* Open cmake-gui, choosing as build folder : obs-asio/build and main folder: obs-asio.
* Set the following vars in cmake-gui by clicking "Add Entry":
  * QTDIR (path) : location of the Qt environment suited for your compiler and architecture; for instance for me it is `C:/Qt/5.10.1/msvc2017_64`
  * LIBOBS_INCLUDE_DIR (path) : location of the libobs subfolder in the source code of OBS Studio; for instance for me it is `C:/obs-studio/libobs`
  * LIBOBS_LIB (filepath) : location of the obs.lib file; this is in the deps/libobs folder; for instance for me it is: `C:/obs-asio/deps/libobs`
  * BASS\_ASIO\_INCLUDE_DIR (path): path to the folder where bassasio.h is located; for me it is for instance `E:/Downloads/streaming/bassasio14/c`
  * BASS\_ASIO\_LIB (path) : path to the folder where bassasio.lib is located. For instance: `E:/Downloads/streaming/bassasio14/c/x64/bassasio.lib`

* In cmake-gui, hit Configure, Generate and open Visual Studio.    
* Build in Visual Studio. (You'll want to select a RelWithDeb build.)  
* This will create obs-asio.dll in `obs-asio\build\RelWithDebInfo`; copy it with bassasio.dll in obs-studio Program folder: in "C:\Program Files\obs-studio\obs-plugins\64bit\"     
(if you have compiled the 64 bit versions). 
* Lastly copy the en-US.ini file from `obs-asio\src\data\locale` to   "C:\Program Files\obs-studio\data\obs-plugins\obs-asio\locale" (create the necessary folders and sub-folders if they don't exist).

##### Compile the plugin as well as OBS-Studio #####

* `git clone --recursive https://github.com/pkviet/obs-studio`    
* In obs-studio folder, `git checkout asiobass_master`        
* Create a build folder in obs-studio folder.    
* Start cmake-gui, choosing as build folder : obs-studio/build and main folder: obs-studio.    
* As explained in OBS-Studio wiki [here](https://github.com/jp9000/obs-studio/wiki/install-instructions#windows-build-directions) add DepsPath and QtDir paths.      
* Either drop bassasio.h in the folder $DepsPath/win64/include or $DepsPath/win32/include folder (given by DepsPath)    
    * OR indicate BASS\_ASIO\_INCLUDE_DIR = path to the folder where bassasio.h is located.   
* Similarly drop bassasio.dll & bassasio.lib in $DepsPath/win64/bin or $DepsPath/win32/bin     
    * OR provide BASS\_ASIO\_LIB = filepath to library bassasio.lib ; the bassasio.dll should be dropped in the folder mentioned above.     
*  The rest is as explained in OBS-Studio wiki.

### Build instructions for RtAudio plugin ###

#### Prerequisites: ####
Same as above for plugin with bassasio, except that one needs to compile the RtAudio library.   
   
#### RtAudio library compilation with ASIO SDK: ####

* Donwload RtAudio [HERE](http://www.music.mcgill.ca/~gary/rtaudio/) or git clone https://github.com/thestk/rtaudio.git for master HEAD.  
* In RtAudio folder, create a build folder : mkdir build.    
* With cmake-gui, give the paths of RtAudio folder and build folder. Click Configure and Generate.
* Open the Project in Visual Studio. Select either Release or Debug. In the Build Menu, hit build.   
* If you followed the instructions carefully, you should end up with : 
    * rtaudio.dll and rtaudio_static.lib in build/Release folder.    

#### Compilation of Asio Plugin. ####

##### Instructions for compiling the plugin as stand-alone. #####

* Git clone this repo : https://github.com/pkviet/obs-asio/
* The build instructions are similar to those given [here](https://github.com/Palakis/obs-websocket/blob/master/BUILDING.md).  
* The only difference is that you need to define the include and bin folders of RtAudio library (see above) with RTAUDIO\_INCLUDE\_DIR and  RTAUDIO\_LIBRARY .    


##### Compile the plugin as well as OBS-Studio #####

* `git clone https://github.com/pkviet/obs-studio`    
* In obs-studio folder, `git checkout asiort` (select asiort branch).        
* compile following instructions given in OBS Studio wiki [here](https://github.com/jp9000/obs-studio/wiki/install-instructions#windows-build-directions)      
* In particular, the locations of 'rtaudio.dll', 'rtaudio.h' and 'rtaudio\_static.lib' must be given to cmake (cmake-gui).    
* Either drop rtaudio.h in the deps/win64/include or deps/win32/include folder (given by DepsPath)    
    * OR indicate RTAUDI\O_INCLUDE_DIR = path to dir with rtaudio.h   
* Similarly drop rtaudio.dll & rtaudio\_static.lib in deps/win64/bin or win32/bin
    * OR provide RTAUDIO\_LIBRARY = filepath to libraries.
*  The rest is as explained in OBS Studio wiki.
    
### Build instructions for PortAudio plugin ###

* This is similar to RtAudio.  
* Check the CMakelists.txt file for info on the parameters to define and libs to include.  
