# Work in Progress

The first step is to clone the repository

```bash
git clone https://github.com/Khroki/MCEdit-Unified
cd MCEdit-Unified
```

or if you've cloned the repository in the past...

```bash
git pull
```

If you don't have it already, install [Homebrew](http://brew.sh). Please follow the instructions presented at the end of installation to make sure your Homebrew is set up properly.

```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
```

Now you have to install PyGame. These instructions will detail building `PyGame 1.9.1` from the [PyGame Downloads](http://pygame.org/download.shtml) page.

First, download PyGame and open it. You can also download it from the link above and unarchive it however you want.

```bash
curl -OfSL# http://pygame.org/ftp/pygame-1.9.1release.zip
unzip pygame-1.9.1release.zip
rm pygame-1.9.1release.zip
cd pygame-1.9.1release
```

Then run `config.py`. Answer `Y` to any setup questions you receive.

```bash
sudo python config.py
```

It should show you a list of items and indicate wether it found them or not. Compare the list to the one presented here

* Framework SDL

To build...

```bash
sudo python setup.py install
```