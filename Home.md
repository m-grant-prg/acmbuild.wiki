# AutoTools (Configure and Make) Build Helper Script

--------
Contents
========

1 ... Project Description

2 ... AutoTools (configure and make) Installation

3 ... Ubuntu Installation

4 ... Debian and Raspbian Installation



-------------------------
1 ... Project Description
=========================

This is a simple script to reduce repetitive typing of some AutoTools commands.

The script offers the following options:-
-b, --build make the project.

-c, --config configure the project.

-C, --distcheck perform a normal make distcheck.

-d, --debug build with appropriate debug flags.

-D, --dist perform a make dist.

-F, --distcheckfake run a make distcheck using a fake AT standard directory as a
substitute for an absolute path which distcheck does not support.

-g, --gnulib run gnulib-tool --update. Checks for the existence of the cache
file proj-root/m4/gnulib-cache.m4. If it does not exist the update is not run.

-h, --help prints usage information.

-s, --sparse pass --enable-sparse=yes to configure.

-T, --source-tarball perform a make srctarball to build a source tarball.

-V, --version prints version information

Options b build, C distcheck, D dist, F distcheckfake and T source-tarball are
mutually exclusive.

Options d debug, F distcheckfake and s sparse are enabled by configure so
require option c config.


-------------------------------------------------
2 ... AutoTools (configure and make) Installation
=================================================

a) ... Download either the source or distribution tarball (the .tar.gz file)
	from:-
* 	https://github.com/m-grant-prg/acmbuild/releases

b) ... Extract the tarball preserving the directory structure.

c) ... cd to the directory created.

d) ... If you downloaded the source tarball type 'autoreconf -if'

e) ... Type './configure'

f) ... As root or sudo, type 'make install clean'

(Quote marks are for textual clarity only).

To uninstall the package:

1 ... cd to the directory created in the above install process.

2 ... As root or sudo, type 'make uninstall clean'


-------------------------
3 ... Ubuntu Installation
=========================
This script is available as an Ubuntu package hosted in a Personal Package
Archive (PPA). If you add this PPA to your software sources then you can easily
install, update and remove the package.

To view the details of this PPA please follow the link below:-
* 	https://code.launchpad.net/~m-grant-prg/+archive/ubuntu/utils


To add this PPA to your system please type the following:-
* 	sudo apt-get install software-properties-common
* 	sudo add-apt-repository ppa:m-grant-prg/utils
*  	sudo apt-get update

To install this script on your system for use please type the following:-
*  	sudo apt-get update
*  	sudo apt-get install acmbuild

To uninstall this package at any time please type:-
* 	sudo apt-get remove acmbuild


--------------------------------------
4 ... Debian and Raspbian Installation
======================================
Debian and Raspbian packages can be installed from a repository hosted at Bintray:-

To add this repository to your system please type the following:-
* 	sudo apt-get install software-properties-common apt-transport-https
* 	sudo add-apt-repository 'deb https://dl.bintray.com/mgrantprg/utils stretch stable'
*  	wget -qO - https://bintray.com/user/downloadSubjectPublicKey?username=mgrantprg | sudo apt-key add -
*  	sudo apt-get update

To install this script on your system for use please type the following:-
*  	sudo apt-get update
*  	sudo apt-get install acmbuild

To uninstall this package at any time please type:-
* 	sudo apt-get remove acmbuild
