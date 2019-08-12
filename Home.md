# Bitbucket Features

## Cloning Project into Local storage 

1. Open the repository
1. Click <Clone>
1. Open Terminal
  > mkdir newRepo 

  > git clone https://sulp@bitbucket.org/nellerconnect/rad-internship.git

_Note: Repository will be saved in the local Computer storage. Here in my computer, it will be saved under_
 _Sulav Poudel._

## Git Repository Replication to Github

There are is two ways to do this:
* Via Bitbucket functions 
* Via Shell Command line

### Bitbucket functions 
* In Bitbucket on the top menu, click Repositories and then Import Repository
* Under Old repository, Select source as a Git
* Copy/Clone Github repository URL link from Github. This can be found in the right-hand column highlighted with green colour
* Add the URL you copied in step 3 to the URL field in Bitbucket
* The fields under New repository will be automatically filled in, including the Name. If you want to change the name and add a description, you can do so here. Here we changed the name into Neller Connect as an Owner and Respoitory name as a rah-paintracker-prototype-auth-mock.
* Click the import repository.

### Using shell command line in local Machine 
* Get ssh link of repository <https://sulp@bitbucket.org/nellerconnect/rah-paintracker.git> from bitbucket repository 
* Open Terminal
> git clone --mirror https://sulp@bitbucket.org/nellerconnect/rah-paintracker.git (_This command line will save repository in the same name as in bitbucket_)
> cd rah-paintracker.git
> git remote add --mirror=fetch backup-rah-paintracker <URL of the backup-rah-paintracker respository from Github >
> git fetch origin
> git push backup-rah-paintracker --all

### References 
1.Creating a github repo manually
https://www.opentechguides.com/how-to/article/git/177/git-sync-repos.html

1.Creating from Shell script
https://gist.github.com/derick-montague/534572db76b30d9d9fd97c10b7aaf61d





