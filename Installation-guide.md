This page describes how to install Profanity on a fresh install of Ubuntu 12.04, and should be similar for most versions of Ubuntu.

Different linux distributions will have slightly different ways of installing packages, but the instructions should be mostly the same. You just need to find out how to install packages, and what those packages are called on the distribution.

Until packages are available for the various distributions, this is the only way of installing profanity.  Most of the dependencies can be installed using a package manager, but head-unit (optional, for running unit tests), libstrophe and profanity itself must be built from source.

All instructions are to be run in a terminal window.

## Install all dependencies

Make sure your repositories are up to date:

```
sudo apt-get update
```

Install the dependencies

```
sudo apt-get install git g++ autoconf libssl-dev libexpat1-dev libncurses5-dev libxml2-dev libglib2.0-dev libnotify-dev
```

## Clone the required github repositories

In your home directory:

```
mkdir projects-git
cd projects-git
git clone git://github.com/metajack/libstrophe.git
git clone git://github.com/boothj5/head-unit.git
git clone git://github.com/boothj5/profanity.git
```

## Install head-unit (optional)

```
cd ~/projects-git/head-unit
make
sudo make install
```

## Install libstrophe

```
cd ~/projects-git/libstrophe
./bootstrap.sh
./configure
make
sudo make install
```

## Install Profanity

```
cd ~/projects-git/profanity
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
## That's it!

To run:

```
profanity
```

If you have problems connecting over VPNs or with old jabber servers, you can try:

```
profanity -notls
```

For help on using it, type the following in Profanity:

```
/help
```