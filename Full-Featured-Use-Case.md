## Introduction
Suppose you have a Role Play Server. You have a team of staff members you trust. You want to provide them with OP permission, but do not want them to carry the OP permissions all the time,. They shoud only have OP when they need it. So you want to setup a system where they can claim OP on their own.

## Create LuckPerms group
Call the LuckPerms editor with `lp editor` and create the following groups:

    Name: alveran
    permisson: luckperms.autoop

and

    Name: serveradmins
    permissions: alveran.priest
                 alveran.acolyte

Then add your staff admins to the "serveradmins" group. Then "alveran" group stays empty.

## Create Worldguard region
Goto you minecraft server as OP and collect the Worldedit wand with `//wand`. Mark a region (left moueclick for the 1st corner, right mouseclick for the 2nd corner). Then use `/rg create alveran` to create a new region called "alveran" in Worldguard.

## Prepare the Alveran automatism
Select a pressure plate and place it inside the region. This plate will later be used as a trigger for the alveran blessing request.

## Style up the region
Now we add some featues to the region. Normal players should not enter the region and get an appropriate deny message. Allowed are only memers of the serveradmins group, and they should get a welcome message. Enter the following commands at the server console:

    rg addmember alveran -w world g:serveradmins
    rg flag alveran -w world entry -g nonmembers deny

An example for greeting and deny in German are:

    rg flag alveran -w world greeting &7Eine geheimnisvolle Stimme flüstert:\n&5Trete vor und empfange die Weihe zum OP.
    rg flag alveran -w world entry-deny-message Du bist nicht würdig, Alveran zu betreten!

**Hint**: If you test the region settings and can enter the region without beeing member of the group, check if you are OP. OPs are alway granted region entry.

## Enable Luckperms Auto-op
LuckPerms has a feature called "autoop". If enabled, any user with the permission "luckperms.autoop" will automatically be granted server operator status. So the first step is to remove existing classic OPs from the server. Check the file `ops.json` in the main directory, and remove all OPs listed there with `deop` command. (Note: According to the LuckPerms documentaion the last step is not needed, but we've seen some strange side effects if users are left there).

Goto then LuckPerms configuration file `plugins/LuckPerms/config.yml` and change the following settings:

    enable-ops: false
    auto-op: true
    temporary-add-behaviour: replace

## Configure Alveran
Now it's time to configure Alveran. Edit the Alveran config at `plugins/Alveran/config.yml` and change the following values:

    enableSanctuary: true
    player-can-execute-command: false

## Restart Minecraft Server
For the configuration changes to take effect, you need to reboot the server. After all configuration is done, do this now.







