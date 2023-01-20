
# Compute cluster access

## TALC Account

For the purpose of this workshop we will be working on the Teaching and learning computer cluster (TALC) at UofC.We will be logging into **talc.ucalgary.ca** with your Ucalgary credentials (the ones you use for your email)


##  How to access the cluster

To access the cluster, we will need to use an ssh client like terminal or putty.

### For Windows:

Install [PuTTY](https://www.putty.org/)

### For Mac:
You can either use already installed Terminal or download [iTerm2](https://iterm2.com/)

## Login:

Open the ssh client that you have installed and type:
 `ssh USERNAME@talc.ucalgary.ca`

Once prompted enter the password. The USERNAME and password are the ones you use 

## Working on TALC and SLURM commands

The TALC login node may be used for such tasks as editing files, compiling programs and running short tests while developing programs. CPU intensive workloads on the login node should be restricted to under 15 minutes as per [the cluster guidelines](https://rcs.ucalgary.ca/General_Cluster_Guidelines_and_Policies). For interactive workloads exceeding 15 minutes, use the [salloc command](https://rcs.ucalgary.ca/Running_jobs#Interactive_jobs) to allocate an interactive session on a compute node.


Following are some of the use commands while working on the cluster

The cluster uses SLURM, a software used to manage resources and allocating cluster resources when a job is submitted.To run a job, first you have to tell SLURM the requirements so that it can best allocate resources for all users over the entire cluster. 

### squeue
This command is used to check the jobs that are running on the cluster. To check your jobs you can use the following command

``` 
squeue -u USERNAME
```

### sbatch

sbatch command is used to submit jobs on the cluster. In our case, we will submit shell scripts with sbatch.

```
sbatch SCRIPT

```
### scancel
To cancel a submitted job, use scancel. Scancel requires a jobid to cancel a job or can take a USERNAME to cancel all the jobs submitted by a user. 

```
scancel JOBID
```

```
scancel USERNAME
```

### salloc

The default salloc allocation is 1 CPU and 1 GB of memory. Adjust this by specifying -n CPU# and --mem Megabytes. You may request up to 5 hours of CPU time for interactive jobs. For the purposes of this workshop, we will request a little bit more memory.


`salloc --time 5:00:00 --partition cpu16 --mem 32GB `



# File transfer software

For us to be able to transfer files to and from the compute cluster, we will need a file transfer client software. If you don't have one installed, our recommendation is to download [FileZilla](https://filezilla-project.org/download.php?show_all=1). Choose the appropriate file for your computer. We will show you during the workshop how to connect it to talc.ucalgary.ca 



# Basic Unix commands

We expect you to know that following basic unix commands. If you do not, please do the first three tutorials from this [link](http://www.ee.surrey.ac.uk/Teaching/Unix/)


Command | Meaning | Example
-- | -- | --
pwd | display the path of the current directory  <br> display the path of a named directory | _pwd_   or     _pwd ._  <br> _pwd directory_
hostname | check the hostname | _hostname_
whoami | check the user | _whoami_
ls | list files and directories | _ls_   or     _ls directory_
ls -a | list all files and directories | _ls -a_   or     _ls -a directory_
mkdir | make a directory | _mkdir   directory_
touch | make a file | _touch   file_
cd | directory change to a named directory <br>  directory change to home directory  <br> directory change to parent directory | _cd directory_  <br>  <i>cd ~<i>   <br> _cd .._
cp | copy file1 and call it file2 | <i>cp file1   file2<i>
mv | move or rename file1 to file2 | <i>mv file1   file2<i>
rm | remove a file | <i>rm file<i>
rmdir | remove a directory | <i>rmdir directory<i>
cat | display a file  <br> concatenate file1 and file2 to file3 | <i>cat file<i>  <br> <i>cat file1   file2 > file3<i>
less | display a file a page at a time | <i>less file<i>
head | display the first few lines of a file | <i>head file<i>
tail | display the last few lines of a file | <i>tail file<i>
grep | search a file for keywords | <i>grep 'keyword'   file<i>
wc | count number of lines/words/characters in a file | <i>wc file<i>
sort | sort data | <i>sort file<i>
command | redirect standard output to a file  <br> append standard output to a file  <br> redirect standard input from a file  <br> pipe the output of command1 to the input of command2 <br>  to know more about a command usage and  input type | <i>command `>` file<i>  <br> <i>command `>>` file<i>  <br> <i>command `<` file<i>   <br> _command1_ `\|` _command2_   <br>  <i>command --help<i>
ssh| connect to host as a user| <i>ssh user@host<i>
wget|download a file from a domain| <i>wget path<i>


<!--EndFragment-->
</body>

</html>
