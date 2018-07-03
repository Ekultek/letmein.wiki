# Installing letmein

The easiest way to install letmein is to download the the binary file attached to the [current release](https://github.com/Ekultek/letmein/releases/tag/0.0.1.5). Letmein does not currently have a pip release.

# Current releases

All releases can be found [here](https://github.com/Ekultek/letmein/releases/tag/0.0.1.5). If the release is a beta release or a pre-release be warned that it is still in production and there is a possibility of security vulnerabilities in it.

# Downloading zip or tar

You can download source code zip files [here](https://github.com/Ekultek/letmein/zipball/master) and source code tarballs [here](https://github.com/Ekultek/letmein/tarball/master). It will be up to you to freeze the package. Each release comes with supplied binaries.

# Freezing the package

Freezing the package is simple with [`PyInstaller`](https://www.pyinstaller.org/). All you have to do is the following:
```
git clone https://github.com/ekultek/letmein.git && \
  cd letmein && \
  pip install -r requirements.txt && \
  pip install pyinstaller && \
  pyinstaller letmein
```

The executable will be in a folder called `dist`.

# Installing from source

Installing from source is possible with or without a virtual environment, like so;

##### Without virtual environment 
```
git clone https://github.com/letmein.git && \
  cd letmein && \ 
  pip install -r requirements.txt
```
##### With virtual environment
```
pip install virutalenv && \
  virtualenv venv --python=python2 && \
  source venv/bin/activate && \
  git clone https://github.com/ekultek/letmein.git && \
  cd letmein && \
  pip install -r requirements.txt
```

