This page describes how to install Profanity on a fresh install of Ubuntu 12.04, and should be similar for most versions.

Different linux distributions will have slightly different ways of installing packages, but the instructions should be mostly the same.

All instructions are to be run in a terminal window.

## Install all dependencies

Make sure your repositories are up to date:

```
sudo apt-get update
```

Install the dependencies

```
sudo apt-get install git g++ autoconf libssl-dev libexpat1-dev libncurses5-dev libxml2-dev
 libglib2.0-dev libnotify-dev
```

## Create a projects directory and clone the libstrophe and profanity repositories.

```
mkdir projects-git
cd projects-git
git clone git://github.com/metajack/libstrophe.git
git clone git://github.com/boothj5/head-unit.git
git clone git://github.com/boothj5/profanity.git
```

## Intall head-unit

```
cd projects-git
cd head-unit
make
sudo make install
```

## Install libstrophe

```
cd projects-git
cd libstrophe
./bootstrap.sh
./configure
make
sudo make install
```

## Install Profanity

```
cd projects-git
cd profanity
./bootstrap.sh
make
sudo make install
```

## Run profanity

Thats it, to run:

```
profanity
```

If you have problems connecting over VPNs or with old jabber servers, you can try:

```
profanity -notls
```

To find out the commands once started, run the following command:

```
/help
```