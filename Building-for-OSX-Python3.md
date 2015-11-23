# Build for OSX and Python3

    $ brew install sdl2
    $ brew install sdl2_image
    $ brew install sdl2_ttf
    $ brew install sdl2_mixer
    $ brew install gstreamer

Modify the setup.py to skip detection of sdl2 libraries. Set the link flags manually. If you need to find the correct link flags, use

    $ sdl2-config --cflags --libs

Open terminal and `cd` into the kivy directory. Compile kivy

    $ python3 setup.py build_ext --inplace -f