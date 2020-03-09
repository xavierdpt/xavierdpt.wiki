One thing that many users struggle with is installing Pip.

Should you use the system pip? There are two:
```
$ apt-cache pkgnames | grep 'python.*-pip$' | sort
python-pip
python3-pip
```

But that's not very cool. What if you want PIP for python3.8? It is not there.

As it turns out, every Python installation comes with PIP included. You just need to know how to summon it in your local environment.
