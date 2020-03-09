This page is about Python, and because we need to choose a distribution, we choose Ubuntu.

```
$ cat /etc/lsb-release
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=18.04
DISTRIB_CODENAME=bionic
DISTRIB_DESCRIPTION="Ubuntu 18.04.4 LTS"
```

As of date, the available versions of Python are the following:
```
$ apt-cache pkgnames | grep '^python[0-9]\.[0-9]$'
python2.7
python3.6
python3.7
python3.8
```

So let's install all of them
```
$ sudo apt-get install `apt-cache pkgnames | grep '^python[0-9]\.[0-9]$'`
```

So what do we get?
```
$ python^T
python      python2     python2.7   python3     python3.6   python3.6m  python3.7   python3.7m  python3.8   python3m
```

Here are the exact versions:
```
$ python2.7 --version
Python 2.7.17
$ python3.6 --version
Python 3.6.9
$ python3.7 --version
Python 3.7.5
$ python3.8 --version
Python 3.8.0
```

You can see that for Python 3, there are also m-suffixed versions, `python3.6m`, `python3.7m`, and that there is no `python3.8` version. I don't know why this is so yet.

The other shorter variant are aliases:
```
$ ls `which python` -l
lrwxrwxrwx 1 root root 9 Apr 16  2018 /usr/bin/python -> python2.7
$ ls `which python2` -l
lrwxrwxrwx 1 root root 9 Apr 16  2018 /usr/bin/python2 -> python2.7
$ ls `which python3` -l
lrwxrwxrwx 1 root root 9 Oct 25  2018 /usr/bin/python3 -> python3.6
$ ls `which python3m` -l
lrwxrwxrwx 1 root root 10 Oct 25  2018 /usr/bin/python3m -> python3.6m
```
