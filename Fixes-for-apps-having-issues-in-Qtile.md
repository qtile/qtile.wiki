## Messed up sizing for apps than run in a terminal

When launching terminal apps through keybindings, the dimensions of the output window aren't determined correctly. I'll use Ranger as an example but it's the same for all my terminal apps (Newsboat, Neomutt etc.)

### Current behaviour:

![](https://user-images.githubusercontent.com/59050442/106346832-6100dc80-62d3-11eb-898b-42a19c3e20ea.png)

### Expected behaviour:

![](https://user-images.githubusercontent.com/59050442/106346811-344cc500-62d3-11eb-97fc-2f83df63725f.png)

### Apps that have given issues so far but feel free to add more:
* [Ranger](https://github.com/ranger/ranger)
* [Newsboat](https://github.com/newsboat/newsboat)
* [Music on Console](http://moc.daper.net/)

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
