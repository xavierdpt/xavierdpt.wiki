One thing that many users struggle with is installing Pip.

Should you use the system pip? There are two:
```
$ apt-cache pkgnames | grep 'python.*-pip$' | sort
python-pip
python3-pip
```

But that's not very cool. What if you want PIP for python3.8? It is not there...

It would be nice if every Python installation came with PIP included. But that's not the case, and actual details vary across distribution.

In Ubuntu, there is module called `ensurepip`, but it is package with the `venv` package which is used to create virtual environments.

So let's install those:
```
$ apt-cache pkgnames | grep 'python[0-9]\.[0-9]-venv$'
python3.8-venv
python3.7-venv
python3.6-venv
$ sudo apt-get install `apt-cache pkgnames | grep 'python[0-9]\.[0-9]-venv$'`
```

Now we can install pip locally for, say, Python 3.8.
```
$ python3.8 -m ensurepip --user
```

But we get a nasty message telling us that "ensurepip is disabled in Debian/Ubuntu for the system python".

But we can try to create a virtual environment and see what happen.
```
$ python3.8 -m venv myenv
```

And that will fail, because we **also** need to install `python3-venv`, so let's do that and try again
```
$ sudo apt-get install python3-venv
$ rm -Rf myenv
$ python3.8 -m venv myenv
```

And now we can activate the virtual environment, and see what we've got:
```
$ source myenv/bin/activate
$ which pip
/home/user/myenv/bin/pip
$ pip --version
pip 9.0.1 from /home/user/myenv/lib/python3.8/site-packages (python 3.8)
```

And we can even upgrade pip.
```
$ pip install --upgrade pip
$ pip --version
pip 20.0.2 from /home/user/myenv/lib/python3.8/site-packages/pip (python 3.8)
```

Let's leave the virtual environment now.
```
$ deactivate
```

And let's install the system pip.
```
$ sudo apt-get install python3-pip
```

Now, pip is there, but only for Python3.6
```
$ pip3 --version
pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.6)
```

Here's how to run it for Python 3.8:
```
$ python3.6 -m pip --version
pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.8)
```

It seems that the system pip is in a directory shared across all Python3 versions.

Let's try something, I really would like to have pip on a command line resolve to the latest version and for Python 3.8.

Let's update pip in the user's directory.
```
$ python3.8 -m pip install --user pip
$ ls .local/bin
pip  pip3  pip3.8
```

And if we update the PATH variable, we'll get the desired effect:
```
$ export PATH="$HOME/.local/bin:$PATH"
$ pip --version
pip 20.0.2 from /home/user/.local/lib/python3.8/site-packages/pip (python 3.8)
```