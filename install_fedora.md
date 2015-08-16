# Introduction

This page documents the installation of pcbre onto Fedora Workstation 22. These instructions were tested as working on Aug 16, 2015.

While the following process sounds complex - it should be relatively painless to complete. If things don't work, please visit us in #pcbre on freenode, and someone will be happy to assist.

# Installation

The installation of PCBRE is broken down into 3 major phases:

1. Installing overall dependencies
1. Building and installing OpenCV
1. Building the virtualenv and installing pcbre

## Installing overall dependencies

Fedora doesn't appear to ship with general development tools installed. First, install the development tools:

    dnf groupinstall 'Development Tools'
    dnf install gcc-c++

Now - install all of the dependencies that PCBRE needs from the OS.

    sudo dnf install python3 python3-pip python3-numpy python3-scipy spatialindex spatialindex-devel geos geos-devel potrace potrace-devel agg agg-devel freetype freetype-devel python3-Cython python3-mock python3-virtualenv python3-shapely python3-PyOpenGL qt qt-devel

## Building and installing OpenCV

Fedora 22 does not have  OpenCV 3 available in its package repository. PCBRE require OpenCV 3 or later so as to support python 3. This step will be removed once Fedora has OpenCV 3 available. For now, we need to build OpenCV.

OpenCV has a number of build-time dependencies. First - install them:

    sudo dnf install cmake libjpeg-turbo libjpeg-turbo-devel libpng libpng-devel libtiff libtiff-devel unzip wget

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

# Building the virtualenv and installing pcbre

First - cd to the location at which to install pcbre. As PCBRE is currently in development, it probably shouldn't be installed to the system as a whole. I suggest checking out pcbre in your homedir; but feel free to do this wherever you want.

    cd ~/
    git clone https://github.com/davidcarne/pcbre
    cd pcbre
    
A 'virtualenv' is a python environment isolated from the rest of your system. We create and use one of these environments to try and avoid contaminating the rest of your system with some of the more 'custom' packages that pcbre uses. We still rely on the system packages environment though, since certain packages (OpenCV) are somewhat infeasible to install in a VM.

    virtualenv --system-site-packages -p python3.4 .env
    . .env/bin/activate
    pip install --upgrade signalslot freetype_py git+https://github.com/davidcarne/pypotrace.git git+https://github.com/davidcarne/poly2tri.python.git pycapnp rtree nose pyopengl

Fedora doesn't ship with PySide for python3, so we need to custom build it. One of the QT tools (qmake) used by the PySide install script is named differently on Fedora, so we need to symlink it into the virtualenv. Note - the PySide install will likely take quite some time.

    ln -s /usr/bin/qmake-qt4 ./.env/bin/qmake
    pip install PySide

Now all that remains is to get pcbre built and installed in the virtualenv. I recommend installing pcbre in 'development' mode, because you do want to hack on pcbre, right?

    python setup.py develop
    
Now you should be able to run pcbre (from within the virtualenv) by typing `pcbre`

Remember, the `pcbre` executable is within the virtualenv, so to use pcbre later, you'll need to `cd ` into the virtualenv, then activate the virtualenv by `. .env/bin/activate`, and then you can run pcbre as normal.
