This page describes how to install Profanity on a fresh install of Ubuntu 12.04 and Fedora 16.

Until packages are available for the various distributions, this is the only way of installing profanity.  Most of the dependencies can be installed using a package manager, but head-unit (optional, for running unit tests), libstrophe and profanity itself must be built from source.

All instructions are to be run in a terminal window.

# Scripted Install - The quick way

You can do the following to run all the steps automatically, if you'd rather do things step by step, you can follow the manual section below this one.

## Install git

### Ubuntu

```
sudo apt-get install git
```

### Fedora

If your user doesn't have Sudoer rights, add them to the list.

```
su
<enter password>
visudo
```

Find the line:

```
root ALL=(ALL) ALL
```

And add your user under it:

```
<username> ALL=(ALL) ALL
```

You can then install git:

```
sudo yum install git
```

## Clone the Profanity git repository

```
git clone git://github.com/boothj5/profanity.git
```

## Go into the newly created repository

```
cd profanity
```

## Run the installer

```
./install-all.sh
```

## That's it!

To run:

```
profanity
```

If you have problems connecting over VPNs or with old jabber servers, you can try:

```
profanity --disable-tls
```

For help on using it, type the following in Profanity:

```
/help
```

# Manual install

## Install all dependencies

Install the dependencies

### Ubuntu

```
sudo apt-get install git g++ autoconf libssl-dev libexpat1-dev libncurses5-dev libxml2-dev libglib2.0-dev libnotify-dev libcurl3-dev
```

### Fedora

```
ARCH=`arch`
sudo yum -y install gcc gcc-c++ autoconf automake openssl-devel.$ARCH expat-devel.$ARCH ncurses-devel.$ARCH libxml2-devel.$ARCH glib2-devel.$ARCH libnotify-devel.$ARCH libcurl-devel.$ARCH
```

Make a directory in your home directory for your git repositories:

```
cd ~
mkdir projects-git
```

## Install head-unit (optional)

Head-unit is only required if you want to run the unit tests for Profanity.

```
cd ~/projects-git
git clone git://github.com/boothj5/head-unit.git
cd head-unit
make
sudo make install
```

## Install libstrophe

```
cd ~/projects-git
git clone git://github.com/metajack/libstrophe.git
cd libstrophe
./bootstrap.sh
./configure
make
sudo make install
```

## Install Profanity

```
cd ~/projects-git
git clone git://github.com/boothj5/profanity.git
cd profanity
./bootstrap.sh
./configure
make
sudo make install
```

You can ignore the following warnings when running ./bootstrap.sh:

```
Can't exec "libtoolize": No such file or directory at /usr/bin/autoreconf line 196.
Use of uninitialized value in pattern match (m//) at /usr/bin/autoreconf line 196.
```

### Running unit tests (optional)

If you installed head-unit and want to run the tests:

```
make check
```