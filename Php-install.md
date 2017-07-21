Install php:  
https://askubuntu.com/questions/756181/installing-php-5-6-on-xenial-16-04

install apache2:  
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04

configure virtual hosts:  
https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-16-04  
or  
https://www.digitalocean.com/community/tutorials/apache-ubuntu-14-04-lts-ru

configure custom dir for VH:  
https://askubuntu.com/questions/617190/how-to-setup-apache2-virtualhosts-on-your-home-directory-on-ubuntu-14-04  
to allow override using `.thaccess` https://stackoverflow.com/questions/4111682/why-doesnt-htaccess-have-any-effect  

remove VH:  
```
sudo a2dissite sitename
sudo /etc/init.d/apache2 reload
sudo rm /etc/apache2/sites-available/sitename
```