Unicon 
======

Unicon is a very high level programming language. It runs on many operating systems
including most Linux distributions, Windows, macOS, and BSD systems. It also supports
most modern CPU architectures such as i386, amd64, armhf, arm64, and ppc64el.


Installation
------------
The latest sources are available from Unicon's git repositories on Sourceforge and GitHub.
To get the sources from either repo do:

```
git clone https://github.com/uniconproject/unicon.git

```
or

```
git clone git://git.code.sf.net/p/unicon/unicon
```

For source tarballs and binary distributions, see unicon.org
[download page](http://unicon.org/downloads.html) 


Build Instructions
------------------

_Prerequisites_
- Gnu/Unix utilities such as shell, make, grep, etc.
- C language compiler that supports C99 such as gcc or clang


### Linux
Use the package manager in your Linux distribution to get a build utilities and C compiler.
For example, on a Debian system 
```
sudo apt install build-essential
```
Go into the Unicon directory and run:
```
./configure
make
```
After that you can add `unicon/bin` to the $PATH environment variable or install Unicon instead:
```
make install
```

### macOS
Install Xcode command line tools (or all of Xcode) from macOS app store.
After that the build steps are the same as those on Linux.

### Windows
Run configure --help for configuration options help. You can also invoke
make with -jN to run a faster/parallel build using up to N threads.



Help
----

Questions and comments to: jeffery@cs.uidaho.edu

