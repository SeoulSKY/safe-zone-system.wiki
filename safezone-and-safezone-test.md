## Login:

1. connect to tuxworld: ``ssh <NSID>@tuxworld.usask.ca``
2. connect to VM: ``ssh team@safezone`` or ``ssh team@safezone-test``. 
   * password = cmpt371

***

## Environment Installation Steps:

_You must be logged in as jdm489 to use the sudo command._

1. Postgres:
```
sudo apt-get update
```
```
sudo apt install postgresql postgresql-contrib
```

*Resource used: [how to install Postgres on ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart)

2. SMTP Server:

*install postfix: 
```
sudo apt-get install mailutils
```
*open main.cf config file: 
```
sudo nano /etc/postfix/main.cf
```
*_   change inet_interfaces from all to loopback-only or localhost _
*restart postfix: 
```
sudo service postfix restart
```
*open aliases file:
```
sudo nano /etc/aliases
```
*add ``root: <email address>`` in a new line
*run service to apply changes: 
```
sudo newaliases
```
*restart postfix: 
```
sudo service postfix restart
```
*Test smtp server: 
```
echo "This is the body of the email" | mail -s "This is the subject line" root
```

*Resource used: [how to configure an smtp server on ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-as-a-send-only-smtp-server-on-ubuntu-14-04)

   