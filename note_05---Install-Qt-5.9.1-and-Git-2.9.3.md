# Install Qt 5.9.1 and Git 2.9.3
## Problems
Qt 5.9.1 require a gcc compilator with support options c++14 and g++11. Ubuntu 16.01 has gcc 5.4 and Qt 5.9.1 works. But CentOS 7 has only gcc v4.8.5 and Qt 5.9.1 doesn't work.

QtCreater require a modern version Git. 

## Install Devtoolset-6

Devtoolset-6 package has gcc v6.2.1;

https://www.softwarecollections.org/en/scls/rhscl/devtoolset-6/

Two steps:
* $ sudo yum install centos-release-scl
* $ sudo yum install devtoolset-6

## Install Git v2.9.3

https://www.softwarecollections.org/en/scls/rhscl/rh-git29/

$ sudo yum install rh-git29

## Change /etc/profile.d/xilinx-opencl.sh

Full version:

<code>
    export LM_LICENSE_FILE=/opt/Xilinx/xilinx.lic

    source /opt/rh/rh-git29/enable

    source /opt/rh/devtoolset-6/enable 

    source /opt/Xilinx/ku3_dsa_2017.1-xpr/xbinst/setup.sh

</code>

## Configure Qt

Please check that Qt uses gcc and System GDB from **/opt/rh/devtoolset-6/root/usr/bin**

(Tools/Options/Build&Run/Kits - Desktop Qt 5.9.1 GCC 64bit)

