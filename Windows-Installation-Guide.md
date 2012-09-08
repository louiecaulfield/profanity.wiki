You will need Cygwin to run profanity on Windows:

http://www.cygwin.com

If you don't already have it, install Cygwin by downloading and running:

http://cygwin.com/setup.exe

You will need `git`, `wget` and `unzip` to install profanity which are not by default installed with Cygwin.  When running setup.exe (or running it again to install these packages) you can search for them and add them to the install when you are asked to select packages.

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
