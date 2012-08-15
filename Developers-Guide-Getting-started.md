This page is intended for those who are interested in developing/testing/helping out with Profanity.  It starts from the assumption that you're a Windows user and know nothing about Linux, Git, or C development.  So you can skip down a bit if you already know something about them.

I haven't gone into detail where the instructions for something can be found elsewhere, but have tried to link to them where possible.

# Linux

Profanity should in theory work on [Cygwin](http://www.cygwin.com/) on Windows, in practice I doubt it will happen.  It should also in theory work on a Mac, but I don't have one, so any help there would be welcome.

The easiest place to start is on Linux. My distribution of choice is [Arch](http://www.archlinux.org/) but it will work fine on any.  The easiest to get up and running with is [Ubuntu](http://www.ubuntu.com/).

As a side note, try out [Awesome](http://awesome.naquadah.org/), if you want to get into the world of [tiling window managers](http://awesome.naquadah.org/images/6mon.medium.png), but that's completely optional.  Ubuntu comes with [GNOME](http://www.gnome.org/gnome-3/) which will be familiarish to Windows users.

If you don't have a spare machine, you can get [VirtualBox](https://www.virtualbox.org/) and install Linux in a virtual machine.  Virtual box is easy to set up and use.

Google `sudo apt-get install` to find out how to install software on your Ubuntu system.

## Install a Jabber server

You'll need a local Jabber server to test against. I'm using [Prosody](http://prosody.im/) which was easy to install and configure.  Docs are all on the website.

## Install a Jabber client

You'll also need a robust Jabber client so you can send messages back and forth to Profanity.  Most people use [Pidgin](http://www.pidgin.im/).

## Install an IDE

I use [Vim](http://www.vim.org/) but wouldn't recommend it to start learning C, a fully fledged IDE would probably be more useful.

Eclipse has the [CDT plugin](http://www.eclipse.org/cdt/) for C development.  If you're used to developing Java with Eclipse, this is probably the best option as you don't have to go and learn a whole new IDE on top of everything else, and code navigation is simple.

The only other alternatives I tried were [Code::Blocks](http://www.codeblocks.org/) and [Geany](http://www.geany.org/) which might be worth a look.

# Git

Install Git for your distribution.

Test it out by trying to clone a copy of the Profanity repository, create a directory in your home directory called `projects-git` or something similar, go into it and run:

`git clone https://github.com/boothj5/profanity.git`

This will create a folder called `profanity` and create a copy of the repository in it.

If you want to contribute you'll also need a GitHub account.  Since I have a free account, we can't have more than one collaborator on my Profanity repository, but you can fork it, make changes to your own repository and submit pull requests.

GitHub has plenty of information on the basics of [Using Git, and forking](https://help.github.com/).

# Dependencies

Before getting into the libraries used and how to install and use them, I have only one book recommendation [The C Programming Language](http://www.amazon.co.uk/The-Programming-Language-2nd-Edition/dp/0131103628) by Brian Kernighan and Dennis Ritchie.  It's old, but it's short and easy to read, and the language has changed so little that the fundamentals are still the same.

Profanity has a number of dependencies, in the form of third party libraries.

## C libraries in general

C libraries are supplied in the form of a binary or 'object' file, which you usually find in `/usr/lib` on a Linux system.  Take a look in there and you'll see all the libraries installed on your system.

The binary is enough to use the library in other compiled programs.

If you want to develop and compile something using the library (as we do), you need the interface or _header_ file associated with the library.  This just means you can include the header file in your code, and use the functions that it exposes. Without that header file, the compiler cannot tell that the functions you call a part of any library, you'll get compilation errors about things not being defined, or being defined for the first time.

The header files are usually found in `/usr/include` on most Linux systems.

So to develop against a library you need the headers, to just use the library on your system you only need the binaries.

For more info have a look at the [Linux documentation](http://tldp.org/HOWTO/Program-Library-HOWTO/index.html).

When installing libraries, most distributions have two packages, a binary package (usually named `libsomething`) which installs only the object files and a development package (usually named `libsomething-dev`) which also installs the header files.

Arch linux doesn't separate the two.

## ncurses

[NCurses](http://www.gnu.org/software/ncurses/) is used for interacting with the terminal window, it basically supplies functions to print to the terminal, get input, create windows (areas in the UI) and move the cursor around.

Most of the usage of NCurses can be found in [windows.c](https://github.com/boothj5/profanity/blob/master/windows.c).  For example:

```C
wattron(_cons_win, COLOR_PAIR(6));
wprintw(_cons_win, "%s\n", msg);
wattroff(_cons_win, COLOR_PAIR(6));
```

Means **W**indow **ATTR**ibute **ON**, where `_cons_win` is the name of an NCurses window, `COLOR_PAIR(6)` is an attribute representing foreground and background colour.  Then we **W**indow **PRINT** **W**ord to the `_cons_win` window, the text stored in `msg`.  And then we switch of the attribute.

The `"%s\n"` is a [format string](http://www.cprogramming.com/tutorial/printf-format-strings.html), the same as the standard C `printf` function.  `%s` is a place holder for the `msg` string, and `\n` is a newline character.

Any source file wishing to use NCurses will include the header file:

```C
#include <ncurses.h>
```

The difference between using angle brackets or quotes around the header filename is to do with where the compiler (actually the [preprocessor](http://gcc.gnu.org/onlinedocs/cpp/Overview.html#Overview)) will look.  Angle brackets will look on the preprocessor's path (and probably end up in `/usr/include/`), quotes means a path name relative to the source file itself.

## libstrophe

[Libstrophe](http://strophe.im/libstrophe/) takes care of all the details of talking to a Jabber server, or more precisely, its an [XMPP](http://xmpp.org/about-xmpp/) library.  It does the low level networking and provides an interface for creating and dealing with XMPP Stanzas (XML fragments).

The source code is also [available on GitHub](https://github.com/metajack/libstrophe).

All of the code that interacts with libstrophe can be found in [jabber.c](https://github.com/boothj5/profanity/blob/master/jabber.c).  For example:

```C
void jabber_send(const char * const msg, const char * const recipient)
{
    char *coded_msg = str_replace(msg, "&", "&amp;");

    xmpp_stanza_t *reply, *body, *text;

    reply = xmpp_stanza_new(jabber_conn.ctx);
    xmpp_stanza_set_name(reply, "message");
    xmpp_stanza_set_type(reply, "chat");
    xmpp_stanza_set_attribute(reply, "to", recipient);

    body = xmpp_stanza_new(jabber_conn.ctx);
    xmpp_stanza_set_name(body, "body");

    text = xmpp_stanza_new(jabber_conn.ctx);
    xmpp_stanza_set_text(text, coded_msg);
    xmpp_stanza_add_child(body, text);
    xmpp_stanza_add_child(reply, body);

    xmpp_send(jabber_conn.conn, reply);
    xmpp_stanza_release(reply);
}
```

Will create and send a message `msg` to the recipient `recipient` by using the libtrophe API to create (`xmpp_stanza_new`), manipulate (`xmpp_stanza_set_name` for example) and send (`xmpp_send`) the message.

Documentation can be created (similar to Javadoc), by getting the source code (cloning it like we did Profanity) and running

`doxygen` 

In the project directory.  You will need [doxygen](http://www.stack.nl/~dimitri/doxygen/) installed on your system if you don't already have it.

Libstophe has its own set of dependencies to compile and to run, these are documented in the project's [README](https://github.com/metajack/libstrophe/blob/master/README.markdown).

There is no binary package available, so you have to get the code and build and install it yourself according to the instructions in the README.

Any source file wishing to use libstrophe will include the header file:

```C
#include <strophe.h>
```

## GLib

C doesn't provide much in the way of standard APIs for common data structures.  There is nothing anywhere close to the Collections framework in Java for example, and there is no (or very little) automatic memory management.

When Profanity development started, everything was implemented from scratch, meaning implementing data structures such as linked lists and dealing with all the memory management needs around them.

After a while it became obvious that those data structures should be made generic and reused, rather than rewriting them each time they were needed.  This seemed like a good point to see if there were any well respected libraries out there that could do the work.

[GLib](http://developer.gnome.org/glib/) seemed like a good choice, its does a lot that C doesn't do on its own, its now used in Profanity for a lot of the data structures (such as [singly](http://developer.gnome.org/glib/2.32/glib-Singly-Linked-Lists.html) and [doubly](http://developer.gnome.org/glib/2.32/glib-Doubly-Linked-Lists.html) linked lists) and also for reading and writing user preferences to a file using the [key-value file parser](http://developer.gnome.org/glib/2.32/glib-Key-value-file-parser.html).

It's still more involved than using something like the Java Collections Framework and still needs you to think about memory management, but its well written, well tested and very popular.  I recommend downloading the source and having a look at some of it if you want to learn how to write good C code.

GLib is now used all over Profanity, for example, the [prof_autocomplete.c](https://github.com/boothj5/profanity/blob/master/prof_autocomplete.c) module is a generic text autocompleter that stores entries in a linked list and allows you to tab through them after typing the first few letters of one or more entries.  This autocompleter is used for autocompleting commands, recipient names, and login details using the tab key so you don't have to type everything.  The basic data structure uses [GSList](http://developer.gnome.org/glib/2.32/glib-Singly-Linked-Lists.html):

```C
struct p_autocomplete_t {
    GSList *items;
    GSList *last_found;
    gchar *search_str;
    PStrFunc str_func;
    PCopyFunc copy_func;
    PEqualDeepFunc equal_deep_func;
    GDestroyNotify free_func;
};
```

Which is then manipulated using the GLib functions:

```C
    if (ac->items == NULL) {
        ac->items = g_slist_append(ac->items, item);
        return TRUE;
```

Any source file wishing to use GLib will include the header file:

```C
#include <glib.h>
```

Whenever you see something named with the `g_` prefix, it's likely to be from GLib.

## libnotify

[libnotify](http://developer.gnome.org/libnotify/) is a small library (again by the GNU project) for sending desktop notifications to the desktop notification server if one exists.  Profanity uses it to show pop ups in the system tray when incoming messages are received.

It's all pretty much done by one function in [windows.c](https://github.com/boothj5/profanity/blob/master/windows.c) when a message is received. 

## libcurl

[libcurl](http://curl.haxx.se/libcurl/) is used to make requests to the [tinyurl API](http://scripting.com/stories/2007/06/27/tinyurlHasAnApi.html), for the `/tiny` command in Profanity.

The code that uses it can be found in [tinyurl.c](https://github.com/boothj5/profanity/blob/master/src/tinyurl.c), which is called from the `/tiny` command in [command.c](https://github.com/boothj5/profanity/blob/master/src/command.c) (search for the `_cmd_tiny` function).

## head-unit

[head-unit](https://github.com/boothj5/head-unit) is a very simple unit testing framework written whilst learning C.  It's only required to run the unit tests on Profanity, not at runtime.

The instructions for installing it are on the projects [README](https://github.com/boothj5/head-unit/blob/master/README.md).  If you're on Ubuntu, the debian binary package download is the quickest option and will install a pre-built version in `/usr/lib` and `/usr/include`.

If you build and install manually, you'll need `lib` and `include` directories in your home directory as that's where it currently puts the binary and header files.

# The build system

## GNU Make

Originally a [makefile](http://www.gnu.org/software/make/manual/make.html) was written and maintained manually.

The GNU Make tool serves a similar purpose to Apache Ant if you are familiar with it.  It allows you to build your program by specifying targets and what to do when those targets are invoked, for example:

```
make clean
```

Would clean the projects compiled files etc, defined something like:

```
.PHONY: clean
clean:
    rm -f *.o
    rm -f *.a
```

Make targets differ from Ant targets in that their name is supposed to represent the name of a file that they result in after they have been executed.  When the target is really just a list of things to do, rather than the steps to create a file with the same name as the target, the ```.PHONY:``` prefix is used as in the example above.

The [head-unit makefile](https://github.com/boothj5/head-unit/blob/master/Makefile) is a simple example.

## GNU Autotools

To allow profanity to be compiled on a wide variety of operating systems and environments the manual makefile would become huge, since checks for systems libraries, versions, compilers etc would all have to be scripted within it.

Fortunately the GNU project long ago started the [Autotools project](http://en.wikipedia.org/wiki/GNU_build_system).  It basically does all the hard work to make sure your environment has what is needed compile your software, and will generates lots of standard makefile targets given some basic information.

The tools we use on Profanity are [autoconf](http://www.gnu.org/software/autoconf/) and [automake](http://www.gnu.org/software/automake/).

The autotools are pretty complex and quite hard to learn. In a nutshell, autoconf checks everything that is required to build your software is present, and can generate header files that you can include in your programs.  Automake integrates with autoconf, and will generate a makefile for you.

You need two input files when using both autoconf and automake, here they are for Profanity:

* [configure.ac](https://github.com/boothj5/profanity/blob/master/configure.ac)
* [Makefile.am](https://github.com/boothj5/profanity/blob/master/Makefile.am)

The output will be a ```configure``` script (to configure the software) and a ```Makefile``` (to build and install it).

Which is why we run:

```
./configure
make
make install
```

To build and install Profanity.

The documentation is a bit unwieldy, but once you get the general gist of it, I found [this video tutorial](http://www.youtube.com/watch?v=4q_inV9M_us&feature=relmfu) very helpful.

