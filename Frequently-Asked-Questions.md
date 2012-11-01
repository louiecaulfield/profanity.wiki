### Q: Why another console based Jabber client?

A: I wanted something with a similar minimalist look and feel to Irssi, but for simple use directly with Jabber/XMPP.  It was also partly a learning exercise in building something with C on Linux.

### Q: What alternatives are there?

A: There are quite a few terminal based chat clients, here's a few I've tried:

* [Freetalk](http://www.gnu.org/software/freetalk/)
* [Irssi](http://www.irssi.org/)
* [CenterIM](http://www.centerim.org/index.php/Main_Page)
* [Mcabber](http://mcabber.com/)

### Q: Will Profanity run on Linux?

A: Yes, Profanity was developed for Linux.  See the [[Linux Installation Guide]].

### Q: Will Profanity run on Windows?

A: Yes, Profanity will run on Windows using Cygwin.  See the [[Windows Installation Guide]].

### Q: Will Profanity run on MAC?

A: In principle it should run on a Mac.  In practice, I've not yet tried.

### Q: Will Profanity work with Google Talk/Facebook chat?

A: I've done minimal testing and it works fine on both.  It should have no problems as they both use XMPP.  Non XMPP standard features provided by Google and Facebook will not be supported.

### Q: How do I install Profanity?

A: See the [Installation guides](https://github.com/boothj5/profanity/wiki) on the homepage of this wiki.

### Q: Why does the F1 key open terminal help rather than going back to the main console window?

A: Some terminal have a key binding for F1 to open help.  You'll need to change the terminal setting and rebind the F1 key.

### Q: Can Profanity notify me when people are typing a message to me?

A: Yes, see the `/intype` and `/notify typing` commands.

### Q: Does Profanity send typing notifications when I am composing a message to someone?

A: This is in the latest source builds and will be in release 0.1.10.

### Q: Can I use profanity to manage my subscriptions to other users?

A: Currently not but this is planned for release 0.1.10.

### Q: Can I connect to more than one account at a time?

A: No, the recommended way is to use multiple terminals or GNU Screen.

### Q: Can I use Profanity with MSN/Yahoo/AIM etc?

A: No, only the XMPP chat protocol is supported.

### Q: Can I use Profanity in chat rooms (Multi User Chat)?

A: Currently not, planned for a future release.

### Q: Where does Profanity store its configuration/logs?

A: All Profanity files can be found in ~/.profanity

### Q: I've found a bug, can I log it somewhere?

A: If you have a github account, you can log an issue on the [issue tracker](https://github.com/boothj5/profanity/issues?direction=desc&page=1&sort=created&state=open).  Otherwise you can email me at: boothj5web@gmail.com.

### Q: I want to contribute, what should I do?

A: Contributors are very welcome.  You can fork my repository on Github and submit a pull request, or email me a patch at: boothj5web@gmail.com.

### Q: I'm a beginner at C/Linux development, can I still contribute?

A: Beginners are also very welcome, there is some basic info on this wiki, and I'm happy to help out.
