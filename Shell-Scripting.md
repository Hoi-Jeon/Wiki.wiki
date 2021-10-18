# Change the picture format
```bash
for i in *.jpg; do convert $i ${i%jpg}png; done
```
# Export?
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

# Manipulating Strings
## String Length
**${#string}<br>**
```bash
stringZ=abcABC123ABCabc
echo ${#stringZ}                 # 15
```
## Substring Extraction
**${string:position}<br>**
Extracts substring from $string at $position.<br>
**${string:position:length}<br>**
Extracts $length characters of substring from $string at $position.<br>
```bash
stringZ=abcABC123ABCabc
#       0123456789.....
#       0-based indexing.
echo ${stringZ:0}                            # abcABC123ABCabc
echo ${stringZ:1}                            # bcABC123ABCabc
echo ${stringZ:7:3}                          # 23A
```
## Delete string
**${string%substring}<br>**
Deletes shortest match of $substring from front of $string.<br>
**${string%%substring}<br>**
Deletes longest match of $substring from front of $string.<br>
```bash
# Rename all filenames in $PWD with "TXT" suffix to a "txt" suffix.
# For example, "file1.TXT" becomes "file1.txt" . . .
SUFF=TXT
suff=txt
for i in $(ls *.$SUFF)
do
  mv -f $i ${i%.$SUFF}.$suff
  #  Leave unchanged everything *except* the shortest pattern match
  #+ starting from the right-hand-side of the variable $i . . .
done ### This could be condensed into a "one-liner" if desired.
```
```bash
extBefore="JPG"
extAfter="PNG"

for f in *.${extBefore}; do
mv -- $f "${f%.${extBefore}}.${extAfter}"
done
```
## Substring Replacement
**${string/substring/replacement}<br>**
Replace first match of $substring with $replacement.<br>
**${string//substring/replacement}<br>**
Replace all matches of $substring with $replacement.<br>

```bash
stringZ=abcABC123ABCabc
echo ${stringZ/abc/xyz}       # xyzABC123ABCabc
                              # Replaces first match of 'abc' with 'xyz'.
echo ${stringZ//abc/xyz}      # xyzABC123ABCxyz
                              # Replaces all matches of 'abc' with # 'xyz'.
```
[Manipulating Strings](https://tldp.org/LDP/abs/html/string-manipulation.html)<br>

# Caret(^) in shell script
**Beginning of line ( ^ )<br>**
caret Symbol ^ matches the expression at the start of a line. 
```bash
$ grep "^Nov 10" messages.1
Nov 10 01:12:55 gs123 ntpd[2241]: time reset +0.177479 s
Nov 10 01:17:17 gs123 ntpd[2241]: synchronized to LOCAL(0), stratum 10
Nov 10 01:18:49 gs123 ntpd[2241]: synchronized to 15.1.13.13, stratum 3
```
**Exception in the character class<br>**
If you want to search for all the characters except those in the square bracket, then use ^ (Caret) symbol as the first character after open square bracket. The following example searches for a line which does not start with the vowel letter from dictionary word file in linux. Here, the brackets means the characters in the bracket will be found individually.
```bash
grep -i  "^[^aeiou]" /usr/share/dict/linux.words
```
[Regular Expressions in Grep Command](https://www.thegeekstuff.com/2011/01/regular-expressions-in-grep-command/)<br>
