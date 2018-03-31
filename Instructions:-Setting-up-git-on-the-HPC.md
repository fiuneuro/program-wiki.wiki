# Setting up git on the HPC

Note: This is under development. These steps do not work perfectly for everyone, and we want to adjust the instructions so that they're right. If you follow the instructions and need to tweak anything, please do.

### 1. Sign up for a [GitHub](https://github.com/) account
- If you want to be able to create and use free private repositories, you can [request an education discount](https://education.github.com/discount_requests/new) either for your personal account or for your lab's organizational account.

### 2. [Set up](https://help.github.com/articles/set-up-git/) Git on HPC
Perform steps 2-4 in **Setting up Git**.

### 3. Set up your ssh [key](https://help.github.com/articles/generating-ssh-keys/)!
- Remember to make your passkey easy to remember (you will be typing it a lot)
- Follow steps 1 & 2 in 'github:help'.

```bash
cat ~/.ssh/id_dsa.pub
```

or

```bash
cat ~/.ssh/id_rsa.pub
```

 - Copy the key to your GitHub account settings --> SSH Keys --> add SSH key

### 4. Modify your ~/.ssh/config file using nano
 1. Test if SSH over the HTTPS port is possible. Run this SSH command:

```bash
ssh -T -p 443 git@ssh.github.com
```

You should see:

> Hi [username]! You've successfully authenticated, but GitHub does not provide shell access.

- Enable SSH connections over HTTPS

```bash
nano ~/.ssh/config
```

Add the following lines:  
> Host github.com  
> Hostname ssh.github.com  
> Port 443

### 5. Now you should be able to use git on the HPC.

# Git Tutorials
Here are some great GIT tutorials:  
- [NYUCCL](http://nyuccl.org/pages/gittutorial/)  
- [FPerez](http://nbviewer.ipython.org/github/fperez/reprosw/blob/master/Version%20Control.ipynb)
- [Codecademy](https://www.codecademy.com/learn) (interactive)