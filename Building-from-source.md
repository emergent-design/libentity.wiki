Prerequisites
-------------

You will require a working build chain that must include at the very least:
* make
* g++ >= 4.7

You will also need to install [premake4](http://industriousone.com/premake) which is not up to date in the standard repositories but there are a [couple](https://launchpad.net/~codegear/+archive/release) of Ubuntu [PPAs](https://launchpad.net/~pasgui/+archive/ppa/) available. We use premake to generate makefiles on our build server and [codelite](http://codelite.org/) project files for development on our local machines.

One of the post-build steps is to strip the symbols from the library into a .dbg file. For this step to work you must have objcopy installed (from the package binutils). If you aren't worried about this then simply disable the step.

The post-build step for the test library will invoke the test runner. An x64 version of the test runner is included in the bin folder, for all other platforms please download the appropriate version from the [xUnit++](https://bitbucket.org/moswald/xunit/wiki/Home) website.


Building
--------

```bash
$ premake4 gmake
$ make all
```

Installing
----------

At this time premake4 does not support the generation of installation steps and so you must install libentity manually.

* Copy or symlink the ```include/entity``` folder to ```/usr/local/include/```.
* Copy or symlink ```lib/libentity.so``` to ```/usr/local/lib/libentity.so.0.0.0```.
* Run ```ldconfig``` as root.
* For development work you must also add a symlink from ```libentity.so.0``` to ```libentity.so``` in the ```/usr/local/lib``` directory.



