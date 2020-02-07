## Installation of youtube-dl

##### For **macOS/UNIX**

With [`apt-get`](https://packages.ubuntu.com/eoan/youtube-dl):
```bash
sudo apt-get install youtube-dl
```

With [`brew`](https://brew.sh/)  for macOS:
```bash
brew install youtube-dl
```

With [`npm`](https://www.npmjs.com/):
```bash
npm install youtube-dl
```

With [`pacman`](https://www.archlinux.org/packages/community/any/youtube-dl/) in Arch Linux
```bash
sudo pacman -S youtube-dl
```

Or you can use `curl`/`wget`:

```bash
sudo curl -L https://yt-dl.org/downloads/latest/youtube-dl -o /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl
```
```bash
sudo wget https://yt-dl.org/downloads/latest/youtube-dl -O /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl
```