## Messed up sizing for apps than run in a terminal

Apps that have given issues so far but feel free to add more:
* [Ranger](https://github.com/ranger/ranger)
* [Newsboat](https://github.com/newsboat/newsboat)

I have a hacky fix for these issues which can be found on amongst my dotfiles here https://github.com/justinesmithies/dotfiles \
Basically if you add the lines as featured below in a script it'll work and I just alias to my scripts for the correct names like ranger.\
\
### My ranger-fix script

```
#!/bin/bash
COLUMNS=
LINES=
(kitty --class ranger -e ranger $@ & ) > /dev/null 2>&1
```
### Note:
Remember to `chmod +x` your script.

Add something like below to your .bashrc

`alias ranger='ranger-fix'`

Hopefully you should now be good to go.
