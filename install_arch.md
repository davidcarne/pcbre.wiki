# Introduction

This page documents the installation of pcbre onto Arch linux. These instructions were tested as working on Aug 15, 2015.

While the following process sounds complex - it should be relatively painless to complete. If things don't work, please visit us in #pcbre on freenode, and someone will be happy to assist.

# Installation

The installation process is broken down into 3 phases:

1. Installing system-supported packages
1. Installing packages from AUR
1. Building the PCBRE virtualenv and pcbre

## Installing system-supported packages

Arch has recent versions of the majority of packages needed for pcbre. Install them with:

    sudo pacman -S base-devel python python-pip python-numpy python-scipy python-pyside geos potrace agg freetype2 python-virtualenv cython python-mock python-shapely git 

## Installing packages from AUR

pcbre requires OpenCV >= v3.0 to support python3, and libspatialindex. OpenCV in the arch package tree is only version 2.x. However, both of these packages are available in the AUR tree. These are thirdparty - I can't vouch for their accuracy, but they seem to work. To install OpenCV:

    git clone https://aur.archlinux.org/opencv-git.git/
    cd opencv-git.git
    makepkg -sri
    cd ..

Installing libspatialindex is similar, but the AUR package seems to have a bug. You need to run `makepkg -sri` twice (as shown below - that's not a typo).

    git clone https://aur.archlinux.org/libspatialindex-git.git/
    cd libspatialindex-git.git
    makepkg -sri
    # Yes, twice, fails the first time...
    makepkg -sri
    cd ..

## Building the PCBRE virtualenv and pcbre

First - cd to the location at which to install pcbre. As PCBRE is currently in development, it probably shouldn't be installed to the system as a whole. I suggest checking out pcbre in your homedir; but feel free to do this wherever you want.

    cd ~/
    git clone https://github.com/davidcarne/pcbre
    cd pcbre
    
A 'virtualenv' is a python environment isolated from the rest of your system. We create and use one of these environments to try and avoid contaminating the rest of your system with some of the more 'custom' packages that pcbre uses. We still rely on the system packages environment though, since certain packages (PySide, OpenCV) are somewhat infeasible to install in a VM.

    virtualenv --system-site-packages -p python3.4 .env
    . .env/bin/activate
    pip install --upgrade signalslot freetype_py git+https://github.com/davidcarne/pypotrace.git git+https://github.com/davidcarne/poly2tri.python.git pycapnp rtree nose pyopengl

Now all that remains is to get pcbre built and installed in the virtualenv. I recommend installing pcbre in 'development' mode, because you do want to hack on pcbre, right?

    python setup.py develop
    
Now you should be able to run pcbre (from within the virtualenv) by typing `pcbre`

Remember, the `pcbre` executable is within the virtualenv, so to use pcbre later, you'll need to `cd ` into the virtualenv, then activate the virtualenv by `. .env/bin/activate`, and then you can run pcbre as normal.