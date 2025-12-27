#!/bin/bash
exec > /var/log/nginx.log 2>&1

yum update -y
yum install -y nginx git
systemctl enable nginx
systemctl start nginx

cd /opt
git clone https://github.com/Dreyshantel/devcloud_user_data_config.git

cp /opt/devcloud_user_data_config/reverse.conf /etc/nginx/nginx.conf

nginx -t && systemctl restart nginx

