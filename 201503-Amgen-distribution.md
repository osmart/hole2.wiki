_Saturday 21st March 2015_
* Have a purchase order $500 from Amgen for HOLE 
* Need a way to distribute an Amgen specific build.
* Want a password protected web download 
* Good idea to be able have a secure way for customers to upload stuff and to be able to report results to them.

## dropbox pro
* Looking around think dropbox pro may be able to do what is needed.
* https://www.dropbox.com/upgrade pro is £7.99 per month or £79 per year.
* offers 
  * *Set passwords for shared links Add an additional layer of security to your shared links. Only people with the password can access them.*
  * *Manage permissions for shared folders: Choose whether collaborators can edit files in shared folders or just view them.*
  * *Higher sharing limits: More people can download your shared links with 10x the sharing bandwidth.*
  * *1Tb space*
* first try out normal dropbox - the sharing looks OK but clients would have to sign up to drop box?

----------------

* Create a new dropbox account first name "SmartSci" 2nd name "UK" username "osmart@smartsci.uk"
  other details in securesafe
* upgrade to dropbox pro for £7.99 first month.
* take tour follow https://www.dropbox.com/install?os=lnx
```
cd ~ && wget -O - "https://www.dropbox.com/download?plat=lnx.x86_64" | tar xzf -
~/.dropbox-dist/dropboxd
```
* Sign in and then `~/Dropbox` is your the dropbox folder
* Download their `dropbox.py` and then can run by
```
 cd
 ./dropbox.py start
``` 

* Amgen folder is `SmartSci-Page-for-Amgen` with directory HOLE
* sharing url https://www.dropbox.com/sh/eujt7hugcgybgjn/AAB_AZWE4XNroITKMn4p3ZMba?dl=0
* set sharing password record on securesafe.
* want a better url.
* can we redirect on www.smartsci.uk.
* In wordpress try  "Installing Plugin: Quick Page/Post Redirect Plugin 5.0.6"
* then http://www.smartsci.uk/amgen redirects to the long url, and is password protected.
* but still shows in search results - get rid of it.
* ~~instead use tinyurl:
  http://tinyurl.com/smartsci-amgen~~
* Problem is that dropbox does not monitor downloads. So instead use google analytics:
 http://goo.gl/QygvLr monitor http://goo.gl/#analytics/goo.gl/QygvLr/all_time
 