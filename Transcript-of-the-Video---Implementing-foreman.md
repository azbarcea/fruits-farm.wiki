<pre>
The purpose of this presentation is to show how to use foreman to provision machine. 
The first part of this presentation consists of presenting foreman, what foreman can do and the second part will follow with a small demo on configuring foreman and provisioning machine using foreman
</pre>

<pre>
Foreman is a complete life-cycle management tool for physical and virtual servers. Foreman is essentially use for provisioning, configuration management and monitoring.
</pre>

<pre>
Let’s start with the meaning of “complete lifecycle management tool”. A complete lifecycle of a machine consists of the following steps:
** The installation of an operating system.
** The installation and configuration of further software packages as well as the configuration of users,groups,network and storage.
** Updating machines (what we commonly called patches), and Managing server configuration  and finally the monitoring over the entire lifespan.
</pre>

What type of issue the Lifecycle management tool is trying to solve

The life management should be able to provision and manage effeciently a machine throughout the network indepently from his location, it should be able
also to deploy new application automatically and remotely. With the integration of the management tool, switching application from one computer 
to an other becomes more easy than before. A failed system can be redeploy easily and fast. This feature si often available from the dashboard with button 
so called "rebuild the machine" and so on.

Main features of the management

The key feature of the lifecycle management tool is to be able to automate all the kickstart process, from generating the kickstart configuration file 
to the full installation of the machine. Some common configuration files can be kept centralized, so that they can easily be applied to machines in different 
environment. If after installation of new module or new patch and thing doesn't work well, it should be able to rollback easily.
lifecycle management help also deploy the same set of softawres to diferent machines easily.

What foreman can do ?

Discover, provision and upgrade your entire bare-metal infrastructure. To discover a machine foreman just need to know the mac address of the machine. If
The machine is connected to the network, foreman should be able to install and confgure the machine throughout the network.

Foreman can also deploy an manage instance on private cloud like amazone ami and openstack. 
Foreman allow you to manage machines in bulk based on common caracteristics, environment and so on.. regardless of the location
Foreman can collect facts from machine running puppet agent and report it on the dashboard, it will tell you what had changed on your system, what packages
or classes have been applied and so on. In other word foreman will report what going on on your system. Foreman also collects a bunch statistics on your entire
environment and give you an overview of it on the dashboard like the total number of machines in error state, hosts out of sync an so on

Foreman architecture
What you are seeing is a kind of overview of foreman architecture.  A Foreman installation contains a central foreman instance that is responsible for providing the Web based GUI, 
node configurations, initial host configuration files, etc. In order to fully support unattended installation, you need to configure the smart proxy. 
The smart proxy allows foreman to manage remote services like DNS, DHCP, TFTP and the puppet master. Configuring smart proxy to manage the DNS will automatically add DNS entry 
for the new host automatically, managing DHCP through smart proxy is very usefull, the smart proxy is capable of checking which IPs have laready been used and automatically the
first available IP adress and so on. foreman can easily deploy on hypervisor like vmware, ovirt, libvirt and also on the cloud. To keep track of all machines, foreman 
store everything in database (Postgresql). Foreman collects facts and statistics from different machines running puppet agents and them in form of report on the dashborard,

 

And the smart proxy is generally installed with foreman at the same time, the only thing you need to do is to configure it.
 










</pre>