# Overview


# Installation

Installation of PCBRE is currently somewhat complex. The following pages document installing PCBRE on various OSes and distributions

- [Ubuntu 15.10 "Wily Werewolf" / Ubuntu 14.04 LTS "Trusty Tahr" / Debian 8.1 "Jessie" / Mint 17+ "Qiana"](install_ubuntu_14_04)
- [Arch](install_arch)
- [Fedora 22](install_fedora)
- Mac OS X - Coming Soon
- Windows - Coming Soon

## Unsupported Distributions and OS'es

- Anything older than the above. PCBRE requires a large set of bleeding edge packages. Supporting old installs will be quite painful.
- CentOS / RHEL. No python3

## Unsupported Hardware

- Graphics cards with less than OpenGL 3.0 (if this is not present the software will install but not load images due to the shaders).
 
To check run in terminal:

~~~~
sudo apt-get install mesa-utils
glxinfo | grep "OpenGL version"
~~~~

# Tutorials

- Getting Started with PCBRE - Coming Soon
- Aligning images - Coming Soon
