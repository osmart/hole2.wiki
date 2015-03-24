# The actual builds
* GPhL hole dir smartsci/hole
* Use 3 hosts at GPhL:

OS | OS details| hostname
---|---------|---
 Linux 64 |CentOS release 5.11 (Final) x86_64| buildhost7
 Linux 32 |CentOS release 5.11 (Final) i686|  buildhost4
 OSX | buildhost2
```
cat /etc/redhat-release
CentOS release 5.11 (Final)
uname -ms
Linux x86_64
```
* to build
```
bash
cd smartsci/hole2
source  source.nfp 
cd src
make clean
make 
cd ..
./tarball.sh
source  source.amgen
cd src
make clean
make 
cd ..
./tarball.sh
```
* on fuji01vm collect the GPhL tarballs in `~/backup/hole/releases`
```
cd 
scp hypatia:/home/osmart/smartsci/hole2/hole2-Amgen-2.2.004-Linux-i686.tar.gz .
scp hypatia:/home/osmart/smartsci/hole2/hole2-Amgen-2.2.004-Linux-x86_64.tar.gz .
scp hypatia:/home/osmart/smartsci/hole2/hole2-NotForProfit-2.2.004-Linux-i686.tar.gz .
scp hypatia:/home/osmart/smartsci/hole2/hole2-NotForProfit-2.2.004-Linux-x86_64.tar.gz .
scp hypatia:/home/osmart/smartsci/hole2/hole2-NotForProfit-2.2.004-Darwin-i386.tar.gz .
```
* copy nfp to DropBox by
```
 mkdir ~/Dropbox/hole2-NotForProfit/2.2.004
 cp -a  hole2-NotForProfit* ~/Dropbox/hole2-NotForProfit/2.2.004
```
* copy Amgen to DropBox by
```
mkdir ~/Dropbox/SmartSci-Page-for-Amgen/HOLE/2.2.004
cp -a hole2-Amgen-2.2.004* ~/Dropbox/SmartSci-Page-for-Amgen/HOLE/2.2.004
```

* DropBox directory is https://www.dropbox.com/sh/rl5n4h7easbebi7/AADt6RV01cdQ81cVO21nvCkUa?dl=0
* use tinyurl to shorten to http://tinyurl.com/smartsci-hole not that much use
* 64bit https://www.dropbox.com/s/jukpwlohhi20r17/hole2-NotForProfit-2.2.004-Linux-x86_64.tar.gz?dl=0
* Instead use google analytics

version     | short code          | Analytic
------------|---------------------|-----------------------------------------------
linux 64 bit| http://goo.gl/lGS8mC|http://goo.gl/#analytics/goo.gl/lGS8mC/all_time
linux 32 bit|http://goo.gl/gTMx3d| http://goo.gl/#analytics/goo.gl/gTMx3d/all_time
OSX         |http://goo.gl/B1cfsb|http://goo.gl/#analytics/goo.gl/B1cfsb/all_time