Assuming you have already installed Profanity manually using the [[Installation Guide]], all you need to do to upgrade is update your repository:

```
cd ~/projects-git
cd profanity
git pull origin master
```

And run the upgrade script, this will clean, run configure, make and install:

```
./upgrade.sh
```