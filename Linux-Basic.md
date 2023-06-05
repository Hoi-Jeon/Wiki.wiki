# grep
How to use grep for finding a word recursively inside the files with some specific extensions
```bash
grep -irn  --include=*.{h,cpp} "Word2Find"  ./ 
```

# What is "Source"?
Sourcing a script will run the commands in the current shell process.<br>
Executing a script will run the commands in a new shell process.<br>
[Difference between executing a script and sourcing it in Linux](https://dev.to/amrhrabdeen/difference-between-executing-a-script-and-sourcing-it-in-linux-570f)

# Linux Screen Command
Named sessions are useful when you run multiple screen sessions. To create a named session, run the screen command with the following arguments:
```bash
screen -S session_name
```
You can detach from the screen session at any time by typing:
```bash
Ctrl+a d
```
To find the session ID list the current running screen sessions with:
```bash
screen -ls
```
If you want to restore screen 10835.pts-0, then type the following command:
```bash
screen -r "the session ID (e.g. 12345)"
```
[How To Use Linux Screen](https://linuxize.com/post/how-to-use-linux-screen/)

# What is /dev/null 2>&1?
* /dev/null special file. This is a Pseudo-devices special file. <br>
* 2>&1 (Merges output from stream 2 with stream 1)<br>Whenever you execute a program, the operating system always opens three files, standard input, standard output, and standard error as we know whenever a file is opened, the operating system (from kernel) returns a non-negative integer called a file descriptor. The file descriptor for these files are 0, 1, and 2, respectively.<br>
So 2>&1 simply says redirect standard error to standard output.<br>
[What is /dev/null 2>&1?](https://stackoverflow.com/questions/10508843/what-is-dev-null-21)

# Check if SSH is runnning
```bash
service sshd status
```
# How to mount Samba folder with /etc/fstab 
```bash
# Add in /etc/fstab
//192.168.xxx.xxx/SambaFolderNameServer /home/johndoe/SambaFolderNameClient cifs credentials=/home/johndoe/.smbcredentials,file_mode=0777,dirmode=0777,iocharset=utf8 0 0

# Remount /etc/fstab Without Reboot in Linux
sudo mount -a
```

# How to mount Samba folder in console
```bash
# Mount 
sudo mount -t cifs //192.168.xxx.xxx/SambaFolderNameServer /home/johndoe/SambaFolderNameClient -o username=johndoe,password=*****,iocharset=utf8,file_mode=0777,dir_mode=0777

# Unmount
sudo umount /home/pi/MountFolderName
```

[HowTo: Remount /etc/fstab Without Reboot in Linux](https://www.shellhacks.com/remount-etc-fstab-without-reboot-linux/)
