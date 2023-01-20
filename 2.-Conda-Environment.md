<img src="https://conda.io/projects/conda/en/latest/_images/conda_logo.svg" width="200" height="150">

# What is Conda?

* **Conda** is a package and environment manager. It helps you take care of your different packages by handling installing, updating and removing them. The Conda package and environment manager is included in all versions of [Anaconda](https://www.anaconda.com/), and [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

* **Anaconda** - a software used to install and manage Python and other programming languages (such as R). It includes:

> * Over [250 packages](https://docs.anaconda.com/anaconda/packages/pkg-docs/) automatically installed with Anaconda.
> * Over 7,500 additional open-source packages (including R) can be individually installed from the [Anaconda Repository](https://repo.anaconda.com/) with the `conda install` command.
> * Thousands of other packages are available from [Anaconda.org](https://anaconda.org/).
> * [Anaconda Navigator](https://docs.anaconda.com/navigator/) - a desktop graphical user interface (GUI) included in Anaconda® Distribution that allows you to launch applications and manage conda packages, environments, and channels without using command line interface (CLI) commands

* **Miniconda** - a free minimal installer for conda. It is a small version of Anaconda that includes only conda, Python, the packages they depend on, and a small number of other useful packages.

<img src="https://linuxnetmag.com/wp-content/uploads/2020/11/MinicondavsAnaconda.jpg" width="800" height="500">
Source: LinuxnetMag

***

# **Miniconda Instalattion Steps**

 To install it follow the steps below:

1. **Login into your SSH session**

```bash
ssh username@talc.ucalgary.ca
```

2. **Check if you are in your home directory:**

```bash
cd
```

3. **Let's create a "software" directory where we can install all software we need:**

```bash     
mkdir software
```
```bash     
cd software
```

4. **Download the latest Miniconda distribution file:**

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
5. **Execute the installer:**

```bash
bash Miniconda3-latest-Linux-x86_64.sh
```

Follow the instructions, when asked where to install add: `/home/username/software/miniconda3` as the directory to be created. Agree to the license, and to the offer to initialize Conda automatically.

-------------------------------------------------------------
**NOTE**: If you'd prefer that Conda's base environment not be activated on startup, 
set the auto_activate_base parameter to false: 

```bash
conda config --set auto_activate_base false
```

***

# **Creating Environments**

### What is a **conda** environment?  

A **conda** environment is a directory that contains a specific collection of conda packages that you have installed.
Changes made in one environment won't affect other environments, for example, updating a version of a package.

### Why is it important?

* Suppose you were working on a project and created a program/pipeline to analyze a dataset that once worked beautifully. But after a couple of months, you tried to run it, and it is not working anymore. Perhaps you updated one of the packages used in your code and it is no longer compatible with the other parts of your program. Creating an environment for each project is a possible solution to this type of problem, it will contain only the packages that are completely compatible with your application.

* Suppose you are collaborating with someone else, and you want to make sure that your application will work on your collaborator's computer, and vice versa, so you can share your environment by giving him/her a copy of your _environment.yaml_ file.



### Creating a environment from terminal or an Anaconda Prompt

1. **Let's start by checking our current environments:**

```bash
conda info --envs
```
  You will probably see only your "base" environment. As mentioned before, Conda allows you to create separate environments containing files, packages, and their dependencies that will not interact with other environments. When you begin using conda, you already have a default environment named **base**, that includes a Python installation and some core system libraries and dependencies of Conda ( you can check it by typing `conda list`). It is a “best practice” to avoid installing additional packages into your base environment.



2. **Creating a new environment**

```bash
conda create --name myenv
```
 
 On "myenv" add the desired name for your environment. We can use "test_env".

```bash
conda create --name test_env
```

  Conda will ask if you want to proceed, type "y". This creates the "test_env" environment in /envs/. Now you 
can see the new environment:

```bash
conda info --envs
```

   The * shows your current environment.

3. **Activating your new environment**

 To start working in the newly created environment, we first need to activate it:

```bash
conda activate test_env
```

as expected no packages will be installed in this environment. You can check it:

```bash
conda list
```

4. **Deactivating an environment**

   To return to your base environment:

```bash
conda deactivate
```

5. **Deleting entire environments**

  In case you don't need to keep an environment, return to the base environment and run the following command:

```bash
conda remove --name test_env --all
```

  Now you can check with `conda info --envs` that "test_env" is no longer there. 



### Creating an environment from an environment.yml file

 The ".yml" file will have all information necessary to create your project environment, such as the chosen name and packages to be installed.  Let’s take a look at an example environment.yml file format to give you an idea of how to write yours:

```python
name: machine-learning-env

dependencies:
  - python
  - matplotlib
  - pandas
  - pip
  - scikit-learn
```
To create an environment from a file, run the following command:

```bash
conda env create -f environment.yml
```

---------------------------------------
**NOTE**:  Conda default environment files are called "environment.yml". As such if you use the `conda env create`
sub-command without passing the `--file` option, then conda will expect to find a file called environment.yml
in the current working directory and will throw an error if a file with that name can not be found.

--------------

# **Installing Packages**

1.  **Before installing a package you can search for its availability. Let's check for python versions:**

```bash
conda search python
```
 We can also list the dependencies that a specific package requires to run, for python as an example:

```bash
conda search python --info
```

2. **To install the default version of python type:**

```bash
conda install python
```
--------
NOTE: If you need a specific version of python or other packages just add the version to its name:
```bash
conda install python=3.9.0
```
-------

3. **Removing a package**
  
   We can remove the previous python package by:

```bash
conda remove python
```

4. **Update a package**:

 For the previously installed python:

```bash
conda update python
```

# **Export your environment into a ".yml" file**

   After configuring all packages in your project environment, you can export it to a file.  

```bash
conda env export --name test_env --file test_env.yml
```

-------------------------------------------------------------------------------------
 More information about Conda commands, packages and environments can be found here:
[Conda Manual](https://conda.io/projects/conda/en/latest/index.html)

 To install Conda on your local computer, follow the instructions here: [Local Conda Installation](https://docs.conda.io/projects/continuumio-conda/en/latest/user-guide/install/index.html#installing-conda-on-a-system-that-has-other-python-installations-or-packages) 

------------------------------------------------------------------------------------
