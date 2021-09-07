# What is "Source"?
Sourcing a script will run the commands in the current shell process.<br>
Executing a script will run the commands in a new shell process.<br>
[Difference between executing a script and sourcing it in Linux](https://dev.to/amrhrabdeen/difference-between-executing-a-script-and-sourcing-it-in-linux-570f)

# Rename all files in the same folder
The ${variable%.*} notation means take the value of $variable, strip off the pattern .*
```bash
extBefore="JPG"
extAfter="PNG"

for f in *.${extBefore}; do
mv -- $f "${f%.${extBefore}}.${extAfter}"
done
```

```bash
for i in *.jpg; do convert $i ${i%jpg}png; done
```

# Defining a Bash Variable With or Without ‘export’
```bash
$ MYVAR=1729
$ export MYVAR=1729
```
The first definition creates a variable named MYVAR and assigns it the value 1729. This is a shell variable.<br>
The second definition with the export command is another way of defining a variable. It creates a variable named MYVAR, assigns it the value 1729, and marks it for export to all child processes created from that shell. This is an environment variable.<br>
[Defining a Bash Variable With or Without ‘export’](https://www.baeldung.com/linux/bash-variables-export)

# When to use () vs. {} in bash?
Parentheses() cause the commands to be run in a subshell.<br>
Braces{} cause the commands to be grouped together but not in a subshell.<br>
[When to use () vs. {} in bash?](https://askubuntu.com/questions/606378/when-to-use-vs-in-bash)<br>
[How to use double or single brackets, parentheses, curly braces](https://stackoverflow.com/questions/2188199/how-to-use-double-or-single-brackets-parentheses-curly-braces)