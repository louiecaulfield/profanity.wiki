This page describes how to install Profanity using the supplied install script and will work for Ubuntu, Fedora or Windows (using Cygwin).

To install on Mac OSX or other Linux distributions, the install script should be a good guide, until they are incorporated.

## Ubuntu

Install git:

```
sudo apt-get install git
```

Download the latest source zip from the [downloads page](https://github.com/boothj5/profanity/downloads).

Unzip the file and `cd` into the directory e.g:

```
unzip profanity-0.1.8.zip
cd profanity-0.1.8
```

Run the installer:

```
./install-all.sh
```

That's it, to run:

```
profanity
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
unzip profanity-0.1.8.zip
cd profanity-0.1.8
```

Run the installer:

```
./install-all.sh
```

That's it, to run:

```
profanity
```

## Windows (Cygwin)

If you don't already have it, install Cygwin by downloading and running:

http://cygwin.com/setup.exe

You will need both `git`, `wget` and `unzip` to install profanity which are not by default installed with Cygwin.  When running setup.exe (or running it again to install these packages) you can search for them and add them to the install when you are asked to select packages.

Download the latest source zip from the [downloads page](https://github.com/boothj5/profanity/downloads).

Put the zip somewhere on your Cygwin drive for example:

```
C:\cygwin\home\james
```

Unzip the file and `cd` into the directory e.g:

```
unzip profanity-0.1.8.zip
cd profanity-0.1.8
```

Run the installer:

```
./install-all.sh
```

That's it, to run:

```
profanity
```
