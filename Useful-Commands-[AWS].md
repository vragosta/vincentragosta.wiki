### Connecting to your AWS EC2 Server.
```
ssh -i [key.pem] ec2-user@[server-public-DNS]
```

### Copying directory to your AWS EC2 Server
```
scp -i [key.pem] -r [directory] ec2-user@[server-public-DNS]:~/
scp -i [key.pem] -r [directory] ec2-user@[server-public-DNS]:~/var/www/html
```

### Give necessary permissions to wp-content folder (after changing `wp-content` folders)
```
sudo chgrp -R www /var/www

sudo chown -R apache:apache /var/www/html

sudo chmod 2775 /var/www
find /var/www -type d -exec sudo chmod 2775 {} \;
find /var/www -type f -exec sudo chmod 0664 {} \;
sudo service httpd restart
```

### Installing GD library
```
sudo yum install php70-gd
```