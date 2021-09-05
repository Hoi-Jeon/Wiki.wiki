# Difference between executing a script and sourcing it in Linux
Sourcing a script will run the commands in the current shell process.
Executing a script will run the commands in a new shell process.
[Difference between executing a script and sourcing it in Linux](https://dev.to/amrhrabdeen/difference-between-executing-a-script-and-sourcing-it-in-linux-570f)

```
#!/bin/sh
extBefore="JPG"
extAfter="PNG"

for f in *.${extBefore}; 
do
	#The ${variable%.*} notation means take the value of $variable, strip off the pattern .*#
	mv -- $f "${f%.${extBefore}}.${extAfter}"
done
```