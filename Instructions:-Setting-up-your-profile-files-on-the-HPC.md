Here are some good standards for personalizing your .bashrc and .bash_profile files on the HPC.

## `.bashrc`: Colorize and format your `ls`
```bash
alias ls='ls --color -h --group-directories-first'
LS_COLORS='fi=93:di=37;1:ln=31;1:*.m=95:*.py=34:*.sh=92'; export LS_COLORS
```

## `.bashrc`: Change your default file permissions
You want to make sure your lab will be able to read and edit files you create in shared folders.

```bash
umask u=rwx,g=rwx,o=r
```

## `.bashrc`: Give yourself automatic access to environments
Source your lab's centralized projects file:
```bash
source /home/data/nbc/nbclab-env/.projects
```

And add a prefix to denote which environment is loaded:
```bash
prompt1="\[\e[1;39m\]\u@\h:\W\$\[\e[0m\]"
PROMPT_COMMAND='PS1="\[\e[1;33m\]${project_name}\[\e[0;0m\]${prompt1} "'
```