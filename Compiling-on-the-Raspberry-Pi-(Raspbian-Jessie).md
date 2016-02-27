Steps to install Attract-Mode on Raspbian Jessie:

*  Create a build environment
    ```````
cd ~
mkdir develop
    ```````

*  Install SFML and Attract-Mode dependencies
    ```````
sudo apt-get install cmake libx11-dev libx11-xcb-dev libflac-dev libogg-dev libvorbis-dev libopenal-dev libjpeg62-turbo-dev libfreetype6-dev libxcb-randr0-dev libxcb-image0-dev libxcb-util0-dev libxcb-ewmh-dev libxcb-keysyms1-dev libxcb-icccm4-dev libudev-dev libavutil-dev libavcodec-dev libavformat-dev libavfilter-dev libswscale-dev libavresample-dev libfontconfig1-dev libxrandr2 libxrandr-dev libgles2-mesa-dev
    ```````

(Its possible you may need to patch some sfml libraries first from [here](http://forum.attractmode.org/index.php?topic=523.msg3671#msg3671)

*  Download and build SFML
    ```````
cd ~/develop
git clone -b rpi https://github.com/mickelson/SFML sfml-pi
mkdir sfml-pi/build;cd sfml-pi/build
cmake -DEGL_INCLUDE_DIR=/opt/vc/include -DEGL_LIBRARY=/opt/vc/lib/libEGL.so -DFREETYPE_INCLUDE_DIR_freetype2=/usr/include -DFREETYPE_INCLUDE_DIR_ft2build=/usr/include/freetype2 -DGLES_INCLUDE_DIR=/opt/vc/include -DGLES_LIBRARY=/opt/vc/lib/libGLESv1_CM.so -DSFML_BCMHOST=1 -DSFML_OPENGL_ES=1 ..
sudo make install
sudo ldconfig
    ```````

*  Build Attract-Mode
    ```````
cd ~/develop
git clone --depth 1 https://github.com/mickelson/attract attract
cd attract
make USE_GLES=1
sudo make install
    ```````

If all those steps worked, then it should be ready to go!

# Additional Notes

*   There is some image display corruption that can be fixed by adding:

```````
framebuffer_depth=32
```````
    to the config file in the /boot folder.

*   FFmpeg can be built with MMAL support to get hardware accelerated video decoding: https://ubuntu-mate.community/t/tutorial-build-or-download-ffmpeg-libavcodec-with-mmal-support-hardware-acceleration-video-decoding/3565 


[Forum Thread](http://forum.attractmode.org/index.php?topic=107.0)

## Notes for RetroPie

Attract mode needs an X environment to run (which RetroPie does not ship with)

to get it to work you can do 

```
sudo apt-get install xinit
```

then to start attract mode you type `xinit attract` in the terminal
