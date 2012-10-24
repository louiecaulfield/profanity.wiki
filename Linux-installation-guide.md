This page describes how to install Profanity on various Linux distributions.  

The supplied install script will work for Ubuntu or Fedora until packages are built for those distributions.  

There are also instructions for installing on Gentoo using the "stuff" overlay, and an Arch PKGBUILD available from the Arch User Repository.

To install on Mac OSX or other Linux distributions, the install script should be a good guide, until they are incorporated.

## Ubuntu

Install git:

```
sudo apt-get install git
```

Download the latest source zip from the [downloads page](https://github.com/boothj5/profanity/downloads).

Unzip the file and `cd` into the directory e.g:

```
tar -xvf profanity-0.1.9.tar.gz
cd profanity-0.1.9
```

Run the installer:

```
./install-all.sh
```

## Fedora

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

Download the latest source zip from the [downloads page](https://github.com/boothj5/profanity/downloads).

Unzip the file and `cd` into the directory e.g:

```
tar -xvf profanity-0.1.9.tar.gz
cd profanity-0.1.9
```

Run the installer:

```
./install-all.sh
```

## Gentoo

To install the latest development version from source on Gentoo, run the following:

```
layman -a stuff
echo "=net-im/profanity-9999 **" >> /etc/portage/package.keywords
echo "=dev-libs/libstrophe-9999 **" >> /etc/portage/package.keywords
```

Profanity must be linked with the same XML parser library used with Libstrophe.

To link with libxml2 use the following:

```
USE="xml" emerge =profanity-9999
```

Or to link with expat use:

```
USE="-xml" emerge =profanity-9999
```

To install a particular release run the following:

```
layman -a stuff # to add a new overlay
```

or:

```
layman -s stuff  # to update an existing overlay
```

Profanity must be linked with the same XML parser library used with Libstrophe.

To link with libxml2 use the following:

```
USE="xml" emerge profanity
USE="xml" emerge =profanity-0.1.9  # to specify a particular version
```

Or to link with expat use:

```
USE="-xml" emerge profanity
USE="-xml" emerge =profanity-0.1.9  # to specify a particular version
```

## Arch

Profanity is available in the AUR:

http://aur.archlinux.org/packages.php?ID=63780

Instructions for installing from the AUR are at:

https://wiki.archlinux.org/index.php/AUR_User_Guidelines#Installing_packages

