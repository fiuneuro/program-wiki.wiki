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

# Set up SSH key for your laptop

This will allow you to SSH onto the HPC without having to type in your password. (Note: the following instructions are adapted from this resource).

First, generate authentication keys for your laptop. In your laptop terminal (i.e., not SSHed onto the HPC):

```
ssh-keygen -t rsa
```
Just hit Enter for the filename and password (so there is no password).

Now add your laptop's public key to the list of authorized keys on the HPC:

```
cat .ssh/id_rsa.pub | ssh [username]@hpclogin02.fiu.edu 'cat >> .ssh/authorized_keys'
```
Remember to replace [username] with your username!

Now you should be able to SSH onto the HPC without typing in your password.

## Create an alias for SSHing from your laptop

In your .bash_profile or .bashrc *on your laptop*, add the following:

```
alias hpc1="ssh [username]@hpclogin01.fiu.edu"
alias hpc2="ssh [username]@hpclogin02.fiu.edu"
```