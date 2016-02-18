## Step 1 - Download all software

The following packages will need to be downloaded and built, in the order specified.  Of course, you may substitute a different version of any of the following, but these are known to work.
- [libsodium-1.0.8.zip](https://github.com/jedisct1/libsodium/archive/1.0.8.zip)
- [zeromq-4.1.3.zip](http://download.zeromq.org/zeromq-4.1.3.zip)
- [czmq-3.0.2.zip](https://github.com/zeromq/czmq/archive/v3.0.2.zip)
- [fncs-2.1.0.zip](https://github.com/FNCS/fncs/archive/v2.1.0.zip)

You should place all files into the same working directory.  Here, we have created a directory "FNCS" in our default user Documents folder.

*Note: zeromq-4.1.4.zip is known to not build properly on windows.  Either use 4.1.3 as recommended above, or download the latest sources from the libzmq github repository.*

[[images/win1.png]]

## Step 2 - Unzip and strip off version numbers from folders

Unzip all of the archives, so you should have the following.

[[images/win2a.png]]

Due to some hard-coded path names within the Visual Studio solution files we are about to use, we must rename all of the folders we just unzipped, effectively stripping off version information.  Due note that zeromq-4.1.4 should be renamed to libzmq; the rest simply strip version info.

[[images/win2b.png]]

## Step 3 - Build each package using Visual Studio 2010, 2012, or 2013

We currently support Visual Studio builds for 2010, 2012, and 2013.  If you don't have Visual Studio installed, you must install one of them now to continue.  The following images will be based on Visual Studio 2010, however the steps are universal to any of the Visual Studio options above.

The following steps will be identical for every package.  This is intentional.  All software packages were developed using the same build system setup.  Each software package contains the folder <package_name>\builds\msvc\vs2010 (or similarly, vs2012 and vs2013).  For example, starting with libsodium, navigate to Documents\FNCS\libsodium\builds\msvc\vs2010.  You will find a <package_name>.sln Visual Studio Solution file, e.g., libsodium.sln.  Either double-click on the solution to open Visual Studio, or as in my case, I have multiple Visual Studio versions installed so I must right-click and pick the corresponding version.

[[images/win3.png]]

From within Visual Studio, we recommend using the "batch build" in order to build all versions of the libraries (debug, static, 32-bit, 64-bit, etc.)  Select from the menu Build->Batch Build..., and within the Batch Build dialog, click on Select All and then Build.

[[images/win3b.png]]

As the libraries are built, they are deposited at the top level of the package being built.  Continuing our libsodium example, they will be placed in the folder Documents\FNCS\libsodium\bin.  There will be almost too many choices if you poke around in that folder, from first selecting either Win32 (32-bit) or x64 (64-bit), then either the Debug or Release version, then the compiler version (v100 - Visual Studio 2010, v110 - Visual Studio 2012, v120 - Visual Studio 2013), then whether the libraries are "dynamic", "static", or "ltcg".  The following image shows one particular case of Documents\FNCS\libsodium\bin\x64\Release\v100\dynamic.

[[images/win3c.png]]

Do the same steps for libzmq, czmq, and fncs.

## Step 4 - What you should see when you're done

When you're finished with building fncs, the corresponding "bin" folder such as Documents\FNCS\fncs\bin\x64\Release\v100\dynamic will contain *all* libraries and dependencies.  Very useful.  This is what you'll be after for setting your PATH appropriately to point to these libraries and dependencies.  Then you'll be able to use the Python bindings, building the MATLAB mex bindings, or run the fncs_broker application.

[[images/win4.png]]