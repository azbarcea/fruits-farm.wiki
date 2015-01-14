#Installing foreman on Centos 7
<pre>
#install the puppet repository

rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rp

#Install the epel repository for complementaries packages

yum -y install epel-release http://yum.theforeman.org/releases/1.7/el7/x86_64/foreman-release.rpm

#Download the installer

yum -y install foreman-installer

#Install foreman

foreman-installer

#Install and configure the module puppet ntp on foreman
#download the module from puppetlabs.com
login to foreman from the command line
cd /etc/puppet/modules and download the module
wget https://forgeapi.puppetlabs.com/v3/files/puppetlabs-ntp-3.3.0.tar.gz
#And then install the module
puppet module install puppetlabs-ntp
Verify that the module has been installed
puppet module list
#Configure the ntp module into foreman 
Login to foreman from the web interface and go to configure/puppet classes/ then click on ntp /smart class parameter/slect servers
Click on servers and specify the ntp server that you want to use
check the box override and the hit submit
  
#Apply the class NTp to foreman 
go to Hosts/ all Hosts the select the foreman server and the click edit /puppet class /and select ntp
and hit submit to apply the module to the server.
   
#Adding a compute resource

#you need to install the appropriate package :
yum -y install foreman-compute.noarch foreman-libvirt.noarch foreman-ovirt.noarch foreman-vmware.noarch 

#Adding a libvirt compute node
 login onto the foreman server
 su - foreman -s /bin/bash
 #generate a  ssh key with no passphrase
 ssh-keygen  
 # copy publickey to libvirt host 
  ssh-copy-id root@<livirt_host>
	 
login to foreman from the web interface 
Go to infrastructure menu / compute ressources / new compute ressource
Name < name of your compute ressource>
Provider : libvirt
URl : qemu+ssh://root@<name of your libvirt host>/system
Display type : SPICE
Deselect the console password
And then test the connection with your libvirt server
</pre>