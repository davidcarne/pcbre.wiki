# Introduction

This page documents the installation of pcbre onto Debian Jessie and derivative distributions. The known and expected compatibility list is shown below.

OS                         | Notes
-------------------------- | -----------------------------------
Debian 8.1 "Jessie"        | Tested working Aug 15, 2015
Ubuntu 14.04 "Trusty Tahr" | Tested working Aug 15, 2015
Ubuntu 15.10 "Wily Werewolf" | Tested working Feb 4, 2016
Ubuntu 16.04 "Xenial Xerus" LTS | Tested working July 25th 2017
Mint 17 and later 'Qiana'  | Expected to work - debian upstream


While the following process sounds complex - it should be relatively painless to complete. If things don't work, please visit us in #pcbre on freenode, and someone will be happy to assist.

# Installation

The install process is broken down into 3 major steps:

1. Installing pcbre dependencies
1. Building and installing opencv
1. Building the pcbre virtualenv and pcbre

## Installing PCBRE dependencies

PCBRE needs a number of packages for functionality. A subset of these can be found in the Ubuntu / Debian repositories. The following commands first install dependencies required for pcbre.

    sudo apt-get -y install python3 python3-pip python3-numpy python3-scipy python3-pyside libspatialindex-dev libgeos-dev libpotrace-dev libagg-dev libfreetype6-dev cython3 python3-mock python-virtualenv python3-shapely python3-opengl libpython3-all-dev libpython3-dev python3-dev

## Building and installing OpenCV

PCBRE requires OpenCV 3.0 or greater, as prior versions do not support python3. Unfortunately, OpenCV 3 is not yet available from the OS package repositories, so we will need to build it from source. This section will go away once Ubuntu and Debian have an OpenCV 3.0 package.

First - we need to install all of the dependencies for building OpenCV:

    sudo apt-get -y install libopencv-dev build-essential cmake git libgtk2.0-dev pkg-config python-dev python-numpy libdc1394-22 libdc1394-22-dev libjpeg-dev libpng12-dev libtiff5-dev libjasper-dev libavcodec-dev libavformat-dev libswscale-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev libv4l-dev libtbb-dev libqt4-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev libvorbis-dev libxvidcore-dev x264 v4l-utils unzip wget

Create a directory to build and OpenCV in. I usually do this in `/tmp`, but anywhere will do.

    cd /tmp
    mkdir opencv-build
    cd opencv-build

Now - we need to fetch, build and install OpenCV:

    wget https://github.com/Itseez/opencv/archive/3.0.0.zip
    unzip 3.0.0.zip
    cd opencv-3.0.0
    mkdir build
    cd build
    cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=ON ..
    make -j $(nproc)
    sudo make install

As we installed the libraries in a non system location, we need to tell the dynamic linker where to find them:

    sudo bash -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf'
    sudo ldconfig

## Building the PCBRE virtualenv and pcbre

First - cd to the location at which to install pcbre. As PCBRE is currently in development, it probably shouldn't be installed to the system as a whole. I suggest checking out pcbre in your homedir; but feel free to do this wherever you want.

    cd ~/
    git clone https://github.com/davidcarne/pcbre
    cd pcbre
    
A 'virtualenv' is a python environment isolated from the rest of your system. We create and use one of these environments to try and avoid contaminating the rest of your system with some of the more 'custom' packages that pcbre uses. We still rely on the system packages environment though, since certain packages (PySide, OpenCV) are somewhat infeasible to install in a VM.

CHECK YOUR VERSION OF PYTHON using command: python3 -V. If the command returns python3.5 then change the python version below.

    virtualenv --system-site-packages -p python3.4 .env
    . .env/bin/activate
    pip install --upgrade signalslot freetype_py git+https://github.com/davidcarne/pypotrace.git git+https://github.com/davidcarne/poly2tri.python.git pycapnp rtree nose pyopengl

Now all that remains is to get pcbre built and installed in the virtualenv. I recommend installing pcbre in 'development' mode, because you do want to hack on pcbre, right?

    python setup.py develop
    
Now you should be able to run pcbre (from within the virtualenv) by typing `pcbre`

Remember, the `pcbre` executable is within the virtualenv, so to use pcbre later, you'll need to `cd ` into the virtualenv, then activate the virtualenv by `. .env/bin/activate`, and then you can run pcbre as normal.