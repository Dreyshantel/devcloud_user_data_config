#!/bin/bash
exec > /var/log/bastion.log 2>&1

yum update -y
yum install -y git tmux ansible mysql

