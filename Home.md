# HP 320K
HP 320K keyboard has a fixed function. 
So, "Fn" key should be pressed to have "print" or "Tone control"
Check --> fn presss + F8 -> print screen?

https://askubuntu.com/questions/1240575/automatic-screen-lock-not-working-ubuntu-20-04/1245067
sudo systemctl status display-manager

https://itectec.com/ubuntu/ubuntu-cant-lock-screen-with-shortcut-on-ubuntu-20-04-gnome/


# see the syslog
https://help.ubuntu.com/community/LinuxLogFiles

# reset (not recommending)
dconf reset -f /

# gnome screensaver
https://askubuntu.com/questions/831490/ubuntu-16-04-screen-lock-suddenly-not-working

# dconf-editor
https://itectec.com/ubuntu/ubuntu-how-to-restore-default-keyboard-shortcuts/


https://askubuntu.com/questions/17626/how-can-i-restore-default-keyboard-shortcuts

gsettings reset-recursively org.gnome.settings-daemon.plugins.media-keys