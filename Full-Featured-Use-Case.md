## Introduction
Suppose you have a Role Play Server. You have a team of staff members you trust. You want to provide them with OP permission, but do not want them to carry the OP permissions all the time,. They shoud only have OP when they need it. So you want to setup a system where they can claim OP on their own.

## Enable Luckperms Auto-op
LuckPerms has a feature called "autoop". If enabled, any user with the permission "luckperms.autoop" will automatically be granted server operator status. So the first step is to remove existing classic OPs from the server. Check the file `ops.jyon` in the main directory, and remove all OPs listed there with `deop` command.

Thenh goto then LuckPerms configuration file plugins/LuckPerms/config.yml and chang ethe following settings:
enable-ops: false
auto-op: true
temporary-add-behaviour: replace

## Create LuckPerms group




When this feature is enabled, the classic OP is disabled and OP is bound to a specific permission. So everyone having this permission is OP, others not. 


