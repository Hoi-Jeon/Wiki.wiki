# Install Korean font in Raspberry pi

```bash
# Install fonts and Hangul input
sudo apt-get install fonts-unfonts-core ibus-hangul

# Check the wrong permission on the folder
ls -ld .config/ibus

# Delete ~/.config/ibus/
sudo rm -rf .config/ibus

# Run ibus daemon when booting
im-config -n ibus
```
[Link](http://shallweeee.blogspot.com/2019/12/ibus.html)

# Print Server: Setup a Network Printer
[Link](https://pimylifeup.com/raspberry-pi-print-server/)

# Samba: Set up a Raspberry Pi as a File Server for your local network
[Link](https://magpi.raspberrypi.org/articles/samba-file-server)

# youtube-dl
[Link](https://ytdl-org.github.io/youtube-dl/download.html)
