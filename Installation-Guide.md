# Install Sunlight on your computer
## Linux
1. [Install OpenGL package](https://doc.ubuntu-fr.org/opengl).
``` bash
sudo apt-get install freeglut3-dev
```

2. Install libXml2 package.
``` bash
sudo apt-get install libxml2-dev
```

3. [Install git LFS](https://dev.to/felipelujan/how-to-install-git-lfs-on-debian-10db)
``` bash
sudo apt-get install git-lfs
```

4. Clone the repository and move to sunlight folder.
``` bash
git clone https://github.com/VCityTeam/Sunlight.git
cd Sunlight
```

5. Fetch all cityGML files.
``` bash
git lfs fetch --all
```

6. Create a build folder in Sunlight that will contains the build of sunlight.
``` bash
mkdir build/
```

7. Compile Sunlight.
``` bash
cd build/
cmake .. && make
```

## Windows
1. [Follow this tutorial to install and configure Visual Studio](https://learn.microsoft.com/en-us/cpp/build/vscpp-step-0-installation?view=msvc-170).

2. Clone the repository and move to sunlight folder.
``` bash
git clone https://github.com/VCityTeam/Sunlight.git
cd Sunlight
```

3. Fetch all cityGML files.
``` bash
git lfs fetch --all
```

4. Create a build folder in Sunlight that will contains the build of sunlight.

5. [Download CMake 3.27](https://cmake.org/download/).

6. Open CMake and specify the source code path (Sunlight Folder) and the build binaries path (Sunlight/build).

7. Click on configure, Generate then Open Project and you are good to go.