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
[Reference](http://shallweeee.blogspot.com/2019/12/ibus.html)


# 




