Welcome to my version of the famous MPWFoundation (and related repositories) wiki!

# Frameworks
The whole project relies on 'Frameworks' (MPWFoundation, Objective-Smalltalk, ObjectiveHTTPD), which is the standard for Apple environments. GNUstep supports Frameworks, but prefers libraries (static or dynamic), especially on unix operating systems.

Frameworks are only a real issue if you want to use 'stsh' (from Objective-Smalltalk/Stsh) and it's `framework:<Name of Framework>` message. But this is easily solvable.

## Step One: Define FRAMEWORK_NAME in GNUmakefile
This is already done in the related GNUmakefile of ObjectiveHTTPD. ObjectiveHTTPD is the first repository which needs this, because MPWFoundation and Objective-Smalltalk are needed to build 'stsh' and therefore are linked into it. 

You also have to define <Frameworkname>_HEADER_FILES, <Frameworkname>_OBJC_FILES and so on.

## Step Two: Add the Framework in GNUmakefile for building
Add `include $(GNUSTEP_MAKEFILES)/framework.make` to the GNUmakefile.preamble. 

    -include GNUmakefile.preamble
    include $(GNUSTEP_MAKEFILES)/library.make
    include $(GNUSTEP_MAKEFILES)/framework.make
    -include GNUmakefile.postamble

## Step Three: Build and deploy
`$ make` builds now the library and the framework. Fine. You have to decide in which way you want to use the resulting library (and framework). 

The "easy" way for the library is to add your "Build/obj" directory to the environment variable `LD_LIBRARY_PATH`. The framework is also stored in this directory.

The "official" way is, to do a `$ sudo -E make install`. Libraries are stored now also into `/usr/GNUstep/Local/Library/Libraries` and frameworks into `/usr/GNUstep/Local/Frameworks`.

## Step Four: Let GNUstep find your Framework at runtime
Maybe it's my insufficient knowledge about GNUstep and/or missing skills using a search engine. 'strace' reveals, that Framework files are only searched in a `/Library/Frameworks' directory.

If you use the 'make install' way:

    $ sudo mkdir /Library
    $ sudo ln -s /usr/GNUstep/Local/Library/Frameworks /Library/Frameworks

If you use the 'easy' way:

    $ sudo mkdir -p /Library/Frameworks
    $ sudo ln -s $HOME/Build/obj/<Frameworkname>.framework /Library/Frameworks/<Frameworkname>.framework
    # e.g sudo ln -s /home/gpummer/Build/obj/ObjectiveHTTPD.framework /Library/Frameworks/ObjectiveHTTPD.framework

