# Build for OSX and Python3

    $ brew install sdl2
    $ brew install sdl2_image
    $ brew install sdl2_ttf
    $ brew install sdl2_mixer
    $ brew install gstreamer

Modify the setup.py to [skip detection of sdl2 libraries](https://github.com/uclatommy/kivy/commit/04dac0f5f70b29475f9449462e1bdfad0c79b962). Set the link flags manually. If you need to find the correct link flags, use

    $ sdl2-config --cflags --libs

For gstreamer, use

    $ pkg-config --cflags gstreamer-1.0
    $ pkg-config --libs gstreamer-1.0

to find the necessary flags. [Here's how I modified setup.py to compile with gstreamer.](https://github.com/uclatommy/kivy/commit/3b5c4193d4ad21682b7c6c7184b5e2b52e44ea05)

Open terminal and `cd` into the kivy directory. Compile kivy

    $ python3 setup.py build_ext --inplace -f