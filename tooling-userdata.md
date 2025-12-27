#!/bin/bash

exec > /var/log/tooling.log 2>&1

# Create directory and mount EFS
mkdir -p /var/www/
sudo mount -t efs -o tls,accesspoint=fsap-0959937723766fece fs-01db9201ff82862d8:/ /var/www/


# Install and start Apache
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd

# Install PHP and necessary extensions
sudo yum module reset php -y
sudo yum module enable php:remi-7.4 -y
sudo yum install -y php php-common php-mbstring php-opcache php-intl php-xml php-gd php-curl php-mysqlnd php-fpm php-json
sudo systemctl start php-fpm
sudo systemctl enable php-fpm

# Clone the tooling repository
git clone https://github.com/Dreyshantel/tooling.git

mkdir -p /var/www/html/
cp -R tooling/html/* /var/www/html/

# Setup MySQL database
cd /tooling
mysql -h devcloud-database.c3w0g802qw96.eu-north-1.rds.amazonaws.com -u adminuser -p toolingdb < tooling-db.sql


cd /var/www/html/
touch healthstatus

# Update database connection in PHP functions file
sed -i "s/$db = mysqli_connect('mysql.tooling.svc.cluster.local', 'admin', 'admin', 'tooling');/$db = mysqli_connect('devcloud-database.c3w0g802qw96.eu-north-1.rds.amazonaws.com', 'adminuser', '$Devops123!', 'testdb');/g" functions.php


# Fix SELinux permissions
chcon -t httpd_sys_rw_content_t /var/www/html/ -R

# Disable Apache welcome page and restart Apache
sudo mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/welcome.conf_backup
sudo systemctl restart httpd

