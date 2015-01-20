**Windows**

- Download visual studio (if you haven't already)
- Open ```src/SampSharp.sln```
- In the toolbar select ```Debug``  or ```Release```
- In the Solution Explorer, right click on ```SampSharp > build.```
- If you build in Debug mode, the library will be saved in ```env/plugins``` . If you build in ```Release```  mode, the library wil be saved in ```bin```.

**Linux**

*The following guide is for Ubuntu, it might be a little different on different distros*

- Install premake4 and g++: ```sudo apt-get install premake4 g++```
- Change to the directory ```src/SampSharp```
- Build the makefiles: ```premake4 gmake```
- Build the plugin: ```make``` (builds in debug mode) -or- ```make config=release32``` (builds in release mode).
- If you build in debug mode, the library will be saved in ```environment/plugins```. If you build in release mode, the library wil be saved in ```src/SampSharp/bin/linux/Release```.

[![Analytics](https://ga-beacon.appspot.com/UA-58691640-2/SampSharp/wiki.building.the.plugin?pixel)](https://github.com/igrigorik/ga-beacon)