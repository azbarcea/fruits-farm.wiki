<h1> ===Installing KVM on centos 7 ====== </h1>
<br>
Step 1 : verify that the machine can support Virtualization
        egrep '(vmx|svm)' /proc/cpuinfo
step 2: Install the following package
        login as root and then run : 
        yum install kvm libvirt python-virtinst qemu-kvm
step 3: Start libvirt daemon and enable it at boot time as:
        systemctl start libvirtd
        syetemctl enabled libvirtd
step 4: verify that KVM is working 

[root@banana ~]# virsh -c qemu:///system list
 Id    Name                           State
----------------------------------------------------

</br>