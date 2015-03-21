_originally written in zim - transferred here 21st March 2015_

# HOLE
Created Thursday 02 October 2014

Previous work
-------------

* Did some work earlier.  On Sun 10 Aug Got working build in

[/home/osmart/backup/hole/2014_aug_unpack/hole2/src/](../../../backup/hole/2014_aug_unpack/hole2/src)

* this started from src tar ball:

 [/home/osmart/backup/hole/hole2.2_002_src.tar.gz](../../../backup/hole/hole2.2_002_src.tar.gz)  869K Jul 25  2005 (internally last modified Jan 12 2005)
[/home/osmart/backup/hole/hole2.2_002_linux.tar.gz](../../../backup/hole/hole2.2_002_linux.tar.gz) 3.8M Jan 12  2005 


github setup
------------

* see page [learning:git](../learning/git.markdown) for birkbeck starting with git

create new private repository with a README.db and a fortran type .git:
<https://github.com/osmart/hole2>

* Need to clone this 

**mkdir ~/backup/hole/git**
**cd ~/backup/hole/git**
``osmart@fuji01vm:~/backup/hole/git$  ``**git clone <https://github.com/osmart/hole2>**
Cloning into 'hole2'...
Username for '<https://github.com>': osmart
        
Password for '<https://osmart@github.com>': 
remote: Counting objects: 4, done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (4/4), done.
osmart@fuji01vm:~/backup/hole/git$ cd hole2
osmart@fuji01vm:~/backup/hole/git/hole2$ git log
commit 2651a176b9097117e5942121b8ba29b883c08caf
Author: osmart <[osmart@smartsci.uk](mailto:osmart@smartsci.uk)>
Date:   Thu Oct 2 09:23:50 2014 +0100
    Initial commit
        
what to put in git?
-------------------

* want to archive previous work
* Have found a CVS repository in

[/home/osmart/backup/hole/holeweb/maxtor/oss_laptop_2006_07_10/hole_backup_2005_01_13.tgz](../../../backup/hole/holeweb/maxtor/oss_laptop_2006_07_10/hole_backup_2005_01_13.tgz) 

* automatic cvs to git looks a pain. But lets see what is in the CVS

osmart@fuji01vm:~/backup/hole$ **tar xvf /home/osmart/backup/hole/holeweb/maxtor/oss_laptop_2006_07_10/hole_backup_2005_01_13.tgz HOLE_cvs**
osmart@fuji01vm:~/backup/hole$ **mkdir fromcvs**
osmart@fuji01vm:~/backup/hole$ **cd fromcvs/**
osmart@fuji01vm:~/backup/hole/fromcvs$ **cvs -d /home/osmart/backup/hole/HOLE_cvs/ checkout hole2**
*cvs checkout: Updating hole2*
*cvs checkout: Updating hole2/examples*
*U hole2/examples/000_README.txt*

* get cvs2cl.pl to get a summary of the cvs work done.

osmart@fuji01vm:~/backup/hole/fromcvs$ cd hole2
osmart@fuji01vm:~/backup/hole/fromcvs/hole2$ scp hypatia:~/bin/cvs2cl.pl .
cvs2cl.pl                                                                                         100%   90KB  89.7KB/s   00:01    
osmart@fuji01vm:~/backup/hole/fromcvs/hole2$ ./cvs2cl.pl 

* produces: [CVSChangeLog](201410 HOLE resurrection CVSChangeLog)  
* conclusion not worth any effort preserving.
* Q: what it the most recent source file change:
        * CVS:

osmart@fuji01vm:**~/backup/hole/fromcvs/hole2$ ls -lhat src | head | grep 2005**
-rw-rw-r-- 1 osmart osmart  28K Jan 12  2005 machine_dep.g77
-rw-rw-r-- 1 osmart osmart  27K Jan 12  2005 hole.f
-rw-rw-r-- 1 osmart osmart 4.2K Jan 12  2005 Makefile
-rw-rw-r-- 1 osmart osmart 3.4K Jan 12  2005 makver.f

* from 2014_aug_unpack

osmart@fuji01vm:~/backup/hole/fromcvs/hole2$ **ls -lhat ~/backup/hole/2014_aug_unpack/hole2/src/ | grep 2005 | head**
drwxrwxr-x 2 osmart osmart 4.0K Jan 12  2005 CVS
-rw-rw-r-- 1 osmart osmart  28K Jan 12  2005 machine_dep.g77
-rw-rw-r-- 1 osmart osmart  27K Jan 12  2005 hole.f
drwxrwxr-x 3 osmart osmart 4.0K Jan 12  2005 2dmap_with_gnuplot

* conclusion put in git from CVS directory.


archive repository
------------------

* on reflection do not create old directory for tar balls instead lets have a private archive repository and put tar balls in there

**cd ~/backup/hole/git**
``osmart@fuji01vm:~/backup/hole/git$  ``**git clone <https://github.com/osmart/archive>**

* mkdir hole then add significant files to it.
* uploading tgz files simply does not work. better to unpack and then upload this content
* do this to archive the CVS directory in git:

<https://github.com/osmart/archive/tree/master/hole/hole_backup_2005_01_13/HOLE_cvs>

* clone from github then checkout from the git downloaded CVS to check it works and to create human readable git

git clone <https://github.com/osmart/archive.git>
cd  hole/archive
cvs -d  /home/osmart/backup/hole/git/archive/hole/hole_backup_2005_01_13/HOLE_cvs/ checkout hole2
find hole2 -name CVS | xargs rm -r
cd hole2
git add --all
hole2 repository
----------------

* repeat cvs checkout on hole2: 

**cd ~/backup/hole/git/hole2**
**cvs -d /home/osmart/backup/hole/HOLE_cvs/ checkout hole2**
**find hole2 -name CVS | xargs rm -r**
mv hole2/* .
**rmdir hole2**

* now git commit it all.

**git add --all**
**git push origin master --progress**

Copy over Aug 10 work and Commit:

* turns out two files modified the **Makefile** and **marver.f**
* clean up build, deal with warnings on compilation. All documented in github

<https://github.com/osmart/hole2/commits/master/src>

* works on buildhost2 (darwin)
* make sure that ``-static`` is used for build.


documentation
-------------
*Sunday 05 October 2014*

* old documentation is a mess loads of out of date stuff 10 years ago
* include it in distribution but as ``doc/old/index.html``
* start from the archived version:

osmart@fuji01vm:~/backup/hole/git/hole2$ mkdir doc
osmart@fuji01vm:~/backup/hole/git/hole2$ cd doc
osmart@fuji01vm:~/backup/hole/git/hole2/doc$ cp -a ../../archive/hole/web/doc .
osmart@fuji01vm:~/backup/hole/git/hole2/doc$ mv doc old

*Monday 06 October 2014*

* start asciidoc documentation 


switch git to use ssh
---------------------
*Tuesday 07 October 2014*

* follow <https://help.github.com/articles/changing-a-remote-s-url/>

git remote -v
origin  <https://github.com/osmart/hole2> (fetch)
origin  <https://github.com/osmart/hole2> (push)

* so issue command

osmart@fuji01vm:~/backup/hole/git/hole2$ **git remote set-url origin [git@github.com:osmart/hole2.git](mailto:git@github.com:osmart/hole2.git)**
        

actual build
------------


* do at global phasing:

~/smartsci/hole2/

* first pull repository

git pull origin master

**OSX** 

* after speaking to Peter do no build on buildhost2 but use perutz 

osmart@perutz:~% sw_vers
ProductName:    Mac OS X
ProductVersion: 10.6.8
BuildVersion:   10K549

* This is "Snow Leopard"
* problem gfortran not install. So build on buildhost2
* have to edit out -static from Makefile
* do the tar on hypatia!

**linux32**

* use buildhost4
* uname  i386  CentOS release 5.10 (Final)

**cd smartsci/hole2/src/**
**vi Makefile take out # OSX -static**
**make**
**cd ..**
**./tarball.sh**
**mv hole2.2.x.x.tar.gz hole2.2.003.linux32.tar.gz**

**linux64**

* use ewald x86_64  CentOS release 5.10  


after this have:
ls -lh ~/smartsci/hole2/*.gz
-rw-r--r-- 1 osmart gphl 6.2M Oct  7 11:12 /home/osmart/smartsci/hole2/hole2.2.003.linux32.tar.gz
-rw-r--r-- 1 osmart gphl 6.8M Oct  7 11:17 /home/osmart/smartsci/hole2/hole2.2.003.linux64.tar.gz
-rw-r--r-- 1 osmart gphl 3.2M Oct  7 11:06 /home/osmart/smartsci/hole2/hole2.2.003.OSX.tar.gz


**s3 bucket upload**

* want these files to be available from <http://s3.smartsci.uk/hole2>
* also would be nice to have the documentation
* aws command line tool would be best 

<http://docs.aws.amazon.com/cli/latest/userguide/installing.html>

* but lets try a manual upload
* first download to home

osmart@fuji01vm:~$ cd ~/backup/hole/003
osmart@fuji01vm:~/backup/hole/003$ scp hypatia:'smartsci/hole2/*.gz' .
osmart@fuji01vm:~/backup/hole/003$ ls -lh
total 17M
-rw-r--r-- 1 osmart osmart 6.2M Oct  7 11:29  
-rw-r--r-- 1 osmart osmart 6.8M Oct  7 11:29 hole2.2.003.linux64.tar.gz
-rw-r--r-- 1 osmart osmart 3.2M Oct  7 11:30 hole2.2.003.OSX.tar.gz

* then manually upload in the web browser
* url [http://s3.smartsci.uk/hole2/](http://s3.smartsci.uk/hole2/hole2.2.003.linux32.tar.gz)

[hole2.2.003.linux32.tar.gz](http://s3.smartsci.uk/hole2/hole2.2.003.linux32.tar.gz)  


* problem - tar ball had names that did not start in hole2, correct, rebuild, reupload


Release with www.SmartSci.uk
----------------------------

* 2.003 released on 07 October 2014. Realize I should have git tag'ed do it now (15 October).
* follow <http://git-scm.com/book/en/Git-Basics-Tagging>

cd [~/backup/hole/git/hole2](../../../backup/hole/git/hole2)
git tag -a v2.003 -m 'Release 2.003 on 07 Oct 2014'

* turned out that there was a change to the tarball.sh script that had not got to local repo remove tag with

git tag -d v2.003
*Deleted tag 'v2.003' (was ada8297)*
git pull origin master

* to push tag to github

git push **origin v2.003**
        
Revisions
---------
Wednesday 15 October 2014

* Oliver Clarke feedback 

 *Also, I ran into a maximum atom limit (ATMAX>50000) for one of my structures - is this hard coded or is it a variable one can change?*

* simply increase ATMAX. At 50 000 ps reports:

        ps au
        USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
        osmart    7496  0.0  0.0  17940   264 pts/2    T    10:18   0:00 ../exe/hole


* VSZ is virtual size in kilobytes so approx 18M increase to 1 000 000 
* build OSX on buildhost4 and linux64 on ewald. Upload to aws and email Oliver Clarke 

A new "pre-release" build is available for you at:
for OSX 
<http://s3.smartsci.uk/hole2/hole2.2.004pre.OSX.tar.gz>
for linux64 
<http://s3.smartsci.uk/hole2/hole2.2.004pre.linux64.tar.gz>


* tag github with this release

git tag -a v2.004pre -m 'Release 2.004pre to Oliver Clarke on 15 Oct 2014'
git push origin v2.004pre
