## Ubuntu 14

First, I had to make sure to update pip:

```
python3 -m pip install --upgrade pip
```

I also had to install a number of libraries.  Here are the ones I wrote notes about, although there may have been a few more that I installed while struggling to figure out the names and versions of the different libraries that were needed to allow wxPython to build:

```
apt-get install libgtk-3-0 libgtk-3-dev 
apt-get install libtiff5 libtiff5-dev 
apt-get install mesa-utils freeglut3-dev
apt-get install libsdl2-2.0 libsdl2-dev
apt-get install gstreamer1.0
```