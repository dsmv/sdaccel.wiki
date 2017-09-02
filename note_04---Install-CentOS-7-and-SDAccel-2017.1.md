# note_04  -  Install CentOS 7 and SDAccel 2017.1
## Goals
SDAccel can work on several OS. I tryed its and get some experience:

* CentOS 6.7 - don't work modern Qt 5.9.1
* Ubuntu 16.01 - don't work SDAccel in debug mode
* CentOS 7	- very well work

## Install CentOS

* Guide: https://www.tecmint.com/centos-7-3-installation-guide/
* select "Development and Creative workstaion", default mode is "minimal". If you keep default settint then you get only terminal mode without all futuare.
* select only English language. 

## Configure Ethernet

Xilinx licence tools require that Ethernet devices will be named "eth0", "eth1", etc. But default CentOS names Ethernet devices as "enp6s0", etc. With such names license tools don't work.

Resolve problem: https://wiki.centos.org/FAQ/CentOS7

Three steps
* /boot/grub2/grub.cfg - add string:  "net.ifnames=0 biosdevname=0" to kernel arguments (**linux16 /vmlinuz-3.10.0-514.26.2 ...**)
* /etc/sysconfig/network-scripts - change **ifcfg-enp6s0** to **ifcfg-eth0**
* edit two lines in  **ifcfg-eth0**: NAME=eth0 and DEVICE=eth0

Also you can set ONBOOT=yes and ethernet will be connected after CentOS started.

## Configue NTFS

If you want to get access to NTFS device that you must install ntfs driver:

https://www.howtoforge.com/tutorial/mount-ntfs-centos/

Two steps:
* yum install epel-release
* yum install ntfs-3g

## Install SDAccel

* install SDAccel as recommended in UG1238:

https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug1238-sdx-rnil.pdf

* add Xilinx license file in /opt/Xilinx/
* add file xilinx-opencl.sh in /etc/profile.d

<code>
    export LM_LICENSE_FILE=/opt/Xilinx/xilinx.lic

    source /opt/Xilinx/ku3_dsa_2017.1-xpr/xbinst/setup.sh

</code>

* install board ADM-PCIe_KU3 as recommended in UG1023:

https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug1023-sdaccel-user-guide.pdf

<code>
    $ cd /opt/Xilinx

    $sudo mkdir ku3_dsa_2017.1-xpr

    $ sudo xbinst -f xilinx:adm-pcie-ku3:2ddr:4.0-xpr -d ku3_dsa_2017.1-xpr
</code>

## Configure Desktop icons

* add file **run_sdx.sh** in /opt/Xilinx
* add file **run_docnav.sh** in /opt/Xilinx
* add file **SDx.desktop** in ~/Desktop
* add file **docnav.desktop** in ~/Desktop
 
The files are placed here: https://github.com/dsmv/sdaccel/tree/develop/useful

### run_sdx.sh

<code>

source  /opt/Xilinx/SDx/2017.1/settings64.sh

/opt/Xilinx/SDx/2017.1/bin/sdx

</code>

### run_docnav.sh

<code>

source  /opt/Xilinx/SDx/2017.1/settings64.sh

/opt/Xilinx/DocNav/docnav

</code>

### SDx.desktop

<code>

#!/usr/bin/env xdg-open

[Desktop Entry]

Name=SDx

Comment=Xilinx Sdx

Exec= /opt/Xilinx/run_sdx.sh

Terminal=false

Type=Application

Name[en_US]=SDx

</code>

### docnav.desktop

<code>

#!/usr/bin/env xdg-open

[Desktop Entry]

Name=DocNav

Comment=Xilinx Sdx

Exec= /opt/Xilinx/run_sdx.sh

Terminal=false

Type=Application

Name[en_US]=DocNav

</code>


## Create work directory and clone git repositories

I recommend to use /xprj directory as main directory for work.

<code>
    $ sudo groupadd dsp

    $ sudo usermod -a -G dsp <your login>       

    $ sudo mkdir /xprj

    $ sudo chgrp dsp /xprj

</code>

Clone Xilinx examples:

<code>
    $cd /xprj
    
    $git clone https://github.com/Xilinx/SDAccel_Examples.git
</code>

Clone my examples:

<code>
    $cd /xprj

    $git clone https://github.com/dsmv/sdaccel.git
</code>
 
