Environments serve as a substitute for Singularity when precision and reliability are not important (e.g., for testing code).

## Setting up environments for your lab

First and foremost, let's talk about how this will be structured.

Environments themselves consist of two things:
1. A shell script that loads specific versions of required modules housed on the HPC _and_ activates a project-specific miniconda environment.
    - You decide which versions of which libraries you want to load. E.g., do I want Freesurfer 6.1 or 5.7?
2. A miniconda environment (stored in a folder) that contains specific versions of Python libraries.
    - You write a script to _generate_ this environment, in which you decide which Python version you want, which Python libraries you want, and which versions of those libraries you want.

In addition to the environment itself, you will use a file (`.projects`) that associates running each project-specific shell script with an alias. For example, take the following:

```bash
function athena_env()
{
source /home/data/nbc/athena/athena/bash_environment
}
```
This links the alias `athena_env ` with activating the environment set up for the ATHENA project.
The `.projects` file can be centralized (i.e., stored in the lab's directory in `/data`), while each member of the lab will need to source that file automatically by calling it in their individual `.bashrc` files.

### 1. Modify .bashrc to source nbclab-env .projects file and show environment name
Each lab member's .bashrc file is located in their home directory (i.e., `~/.bashrc`).

Add the following to your .bashrc file.
```bash
source /home/data/nbc/nbclab-env/.projects

prompt1="\[\e[1;39m\]\u@\h:\W\$\[\e[0m\]"
PROMPT_COMMAND='PS1="\[\e[1;37m\e[44m\]${project_name}\[\e[0;0m\]${prompt1} "'
```

You can use the example bashrc file in this repository to help you modify your own .bashrc file.

### 2. Download and add MKL license to your home folder
Nipype and other essential Python modules (e.g. numpy, scipy, scikit-learn) use Continuum Analytics' MKL optimization, which is proprietary and costs money. Fortunately, Continuum provides free academic researchers. Following is the process for obtaining a license and properly adding it to your home directory so you can use MKL-optimized modules.

1. Go to [this website](https://www.continuum.io/anaconda-academic-subscriptions-available) and sign up for an account. Then follow the instructions to download and organize a license.
2. The only note we want to make here is that, if you're using Safari, the license may download as an HTML document instead of a text document. Simply removing the .html extension will not fix this.
  - At the moment, the best way we know of to deal with this is to just download the license using a different web browser (Firefox works).

## Examples

### 1. Set your project environment to the base Python 3 environment:

```bash
py3_env
```

You should see your prompt say "[PY3]".

### 2. Create a new environment

1. Create environment folder in project folder (e.g., /home/data/nbc/Sutherland_ACE/code/**envs**/).
2. Copy example bash_environment from nbclab-env folder to project environment folder.
3. Edit bash_environment with project-specific settings (specify versions of FSL, AFNI, SPM, etc.). Make sure it source activates the right miniconda environment (which you'll set up in the next step).
4. Copy example generate_miniconda_env.sh to project environment folder.
5. Edit generate_miniconda_env.sh with project-specific settings (specify which Python modules you'll need and which version of each). Also make sure paths point to project environment folder.
6. Run generate_miniconda_env.sh.
7. You should now have Python and bash environments for your project! Now just add the necessary info to the nbclab-env repository so everyone can use them (via .projects).

### 3. Add an environment to nbclab-env

- To add an environment to the nbclab-env repository, make a separate environment shell script in the .env (called example_environment in the example) in the nbclab-env repository folder. Then edit the .projects file to add a function:

```bash
function example_env()
{
source /home/data/nbc/nbclab-env/example_environment
}
```

- Commit and push the file up to your repository

```bash
cd /place/of/nbclab-env/repo
git add example_environment
git add .projects
git commit -m "added my project's environment"
git push origin master
```

- Test and send a pull request to NBCLab/nbclab-env for someone else to review and merge your changes.