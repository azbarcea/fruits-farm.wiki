<pre>

login to spacewalk using  the web interface as admin
go to the menu channel ==> manage software channel ==> create a new channel
Sample : How to create a channel for centos 7.0 64 bits ?
   Channel Name : Centos7.0-x86_64
   Channel label : centos7-x86_64 (always lower case )
   Parent channel : (should be blank)
   Architecture : x86_64
   Yum Repository Checksum Type: sha1
   GPG key URL: http://mirror.centos.org/centos/7/os/x86_64  ==> location of the gpg keys
   GPG key ID: F4A80EB5 (last two blocs of the fingerprint)
   GPG key Fingerprint: 6341 AB27 53D7 8A78 A7C2  7BB1 24C6 A8A7 F4A8 0EB5

To obtain the GPG key fingerprint, login to one of the machine that has Centos 7 as os. and run the following 
command : gpg -quiet --with-fingerprint RPM-GPG-KEY-CentOS-7
The GPG key ID 
Ex :    
[root@mango rpm-gpg]# gpg -quiet --with-fingerprint RPM-GPG-KEY-CentOS-7
pub  4096R/F4A80EB5 2014-06-23 CentOS-7 Key (CentOS 7 Official Signing Key) <security@centos.org>
      Key fingerprint = 6341 AB27 53D7 8A78 A7C2  7BB1 24C6 A8A7 F4A8 0EB5
[root@mango rpm-gpg]#

</pre>