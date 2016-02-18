Although MATLAB can call native Python code, we have made MATLAB bindings to FNCS available via MATLAB's mex capabilities.  See [this mathworks webiste](http://www.mathworks.com/help/matlab/ref/mex.html?s_tid=gn_loc_drop) for more details.

All of the mex files are located in the matlab subfolder of the FNCS source distribution.  The process of building the mex interfaces will depend on whether you're running on Windows, OSX, or Linux.

### Windows instructions

This assumes you have followed the instructions for [building on windows](Building-on-Windows).

First, create a new folder to hold the MEX files and the FNCS libraries together.  Let's create `Documents\FNCS_MEX` in your user document folder.  Assuming you've built FNCS and its dependencies, copy the contents of perhaps `Documents\FNCS\fncs\bin\x64\Release\v100\dynamic` into the new folder.  Then copy the contents of the FNCS source distribution's "matlab" directory to this folder, as well.  Lastly, copy the FNCS C++ header file `Documents\FNCS\fncs\src\fncs.hpp` to this folder, as well.  If you've followed these directions, you should have something that looks like:

[[images/winmex.png]]

You'll notice a helper batch file called "build_mex.bat".  Double-click.  It assumes the "mex" utility that came with your MATLAB installation is in your %PATH% (and it should be).  It simply loops through all of the *.cpp files in the directory and calls "mex" for each one, passing appropriate linker and preprocessor flags to the mex utility.  This assumes you have an appropriate C++ compiler installed, for example Visual Studio 2010 if you followed the [building on windows](Building-on-Windows) instructions, or perhaps the Microsoft Windows SDK for Windows 7 if someone else built the FNCS library and dependencies for you.

Assuming all goes well, you'll get a bunch of files that look perhaps like *.mexw64.  This indicates you've installed a 64-bit version of MATLAB.  This is the most common practice on modern, 64-bit workstations.  That's why we had you copy the "x64" build of the FNCS libraries so that it matched the 64-bit platform.

In order to use FNCS from MATLAB, you'll need to set the [MATLAB search path](http://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html).  Something like the following, with your username replacing the `<user>` in the path below.

```matlab
>> path(path, 'C:\Users\<user>\Documents\FNCS_MEX')
```

By default, MATLAB uses C:\Users\<user>\Documents\MATLAB as part of its path.  You could place your fncs.zpl configuration file there and/or all of the compiled MEX files there and then not have to worry about setting your path each time.  Then you can call fncs functions as if they were built-in MATLAB functions.  For example,

```matlab
>> fncs_initialize()
```

### OSX instructions

TODO.

### Linux instructions

TODO.