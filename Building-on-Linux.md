## Step 0 - Make sure you can compile C/C++ sources

We're assuming a standard Linux or OS X environment where you can compile source code from the command line.  If you can run "gcc" and "g++", you should be good to go.

#### Special help for ubuntu linux users

If you're running ubuntu linux, the following packages will be of use:
- git
- build-essential

Or run the following in your terminal.
```bash
sudo apt-get update
sudo apt-get install build-essential git
```
#### Special help for OS X users

You will need to install the latest XCode app.  In addition, you will need to install the Command Line Tools package in order to run the gcc compiler from a terminal window.

## Step 1 - Download all software

The following packages will need to be downloaded and built, in the order specified.  Of course, you may substitute a different version of any of the following, but these are known to work.
- [libsodium-1.0.8.tar.gz](https://github.com/jedisct1/libsodium/archive/1.0.8.tar.gz)
- [zeromq-4.1.3.tar.gz](http://download.zeromq.org/zeromq-4.1.3.tar.gz)
- [czmq-3.0.2.tar.gz](https://github.com/zeromq/czmq/archive/v3.0.2.tar.gz)
- [fncs-2.1.0.tar.gz](https://github.com/FNCS/fncs/archive/v2.1.0.tar.gz)

## Step 2 - Build and install all software

It really helps to install everything into the same install location.  All packages will default to installing into /usr/local, but that directory requires root privileges.  We find it useful to install into a subfolder of your $HOME directory.

To make things easy, it will be assumed that you will be installing all software into $HOME/fncs-install. Doing so will greatly simplify the steps of this guide since we can set and/or append $HOME/fncs-install/lib to the $LD_LIBRARY_PATH as well as $HOME/fncs-install/bin to the $PATH accordingly.  It also helps while building many of the dependent software packages. In fact, now would be a good time to set a shortcut environment variable, like so:

`export FNCS_INSTALL="$HOME/fncs-install"`

NOTE: You could, in theory, change this to point to wherever you wish to install FNCS2 and all related software packages.

It is also assumed that you are using a Bourne shell, e.g., /bin/sh; all of the step-by-step instructions (like the one above) that appear in this tutorial will assume a Bourne shell. If you are using a C shell, we hope you can adapt the steps as needed, mostly in how environment variables are set.

#### General build steps

All software will follow the commonplace `configure`, `make`, `make install` steps.  This is how most software is built for Linux so it should be familiar to most.

One extra step will be to set your PKG_CONFIG_PATH environment variable.  The zeromq and czmq packages rely on the pkg-config package management tool in order to locate the installation location of software packages.  You can set this value during configure.  See the examples below.

#### Build and install libsodium
```bash
cd libsodium-1.0.8
./configure --prefix=$FNCS_INSTALL
make
make install
```

#### Build and install zeromq
```bash
cd zeromq-4.1.3
./configure --prefix=$FNCS_INSTALL PKG_CONFIG_PATH=$FNCS_INSTALL/lib/pkgconfig
make
make install
```

#### Build and install czmq

```bash
cd czmq-3.0.2
./configure --prefix=$FNCS_INSTALL PKG_CONFIG_PATH=$FNCS_INSTALL/lib/pkgconfig
make
make install
```

#### Build and install fncs

```bash
cd fncs-2.1.0
./configure --prefix=$FNCS_INSTALL --with-zmq=$FNCS_INSTALL --with-czmq=$FNCS_INSTALL
make
make install
```

## Step 3 - Environment variable helper script

This step is optional, but useful.  Now that all of the FNCS and related software is installed, now would be a great time to set some important environment variables. If you have been following the steps exactly, then you can copy-and-paste the following into a handy shell script that you can source before running any co-simulation.
```bash
#!/bin/sh

export FNCS_INSTALL="$HOME/fncs-install"

# update LD_LIBRARY_PATH
if test "x$LD_LIBRARY_PATH" = x
then
    export LD_LIBRARY_PATH="$FNCS_INSTALL/lib"
else
    export LD_LIBRARY_PATH="$FNCS_INSTALL/lib:$LD_LIBRARY_PATH"
fi

# update PATH
if test "x$PATH" = x
then
    export PATH="$FNCS_INSTALL/bin"
else
    export PATH="$FNCS_INSTALL/bin:$PATH"
fi
```