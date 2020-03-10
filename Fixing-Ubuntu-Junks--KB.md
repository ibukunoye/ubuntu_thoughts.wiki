====================================================================================================
==Fix to upgrade Ubuntu 16.04 to 18.04 on cloud platforms

Edit /etc/default/grub and alter it to exclude UUIDs from the root device. ie.

Find and uncomment the following line. R the # from the beginning of the line:
 # GRUB_DISABLE_LINUX_UUID=true like this:

# Uncomment if you don't want GRUB to pass "root=UUID=xxx" parameter to Linux
GRUB_DISABLE_LINUX_UUID=true

Save and exit

You then need to run update-grub to affect these changes by entering:

sudo update-grub
The root device in use on RS is like /dev/xvda1

=Upgrade KB

Ubuntu 16.04
sudo sed -i 's/yakkety/bionic/g' /etc/apt/sources.list

Ubuntu 17.04
sudo sed -i 's/zesty/bionic/g' /etc/apt/sources.list

Disable third-party repositories (PPAs) with the command below.
sudo sed -i 's/^/#/' /etc/apt/sources.list.d/*.list

After that, update software sources and upgrade software to the latest version available in the Ubuntu 18.04 repository. This step is called minimal upgrade.

sudo apt update

sudo apt upgrade

Once minimal upgrade is finished, run the following command to begin full upgrade.

sudo apt dist-upgrade
====================================================================================================