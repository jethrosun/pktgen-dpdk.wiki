pktgen 3.6.6 only works with XXXXX

https://fast.dpdk.org/rel/dpdk-18.11.11.tar.xz


```bash
$ grep -i huge /boot/config-2.6.35-24-generic
CONFIG_HUGETLBFS=y
CONFIG_HUGETLB_PAGE=y
$ grep -i huge /proc/meminfo
HugePages_Total:
HugePages_Free:
HugePages_Rsvd:
HugePages_Surp:
Hugepagesize:
  128
  128
   0
   0
2048 kB

 $ sudo vi /etc/sysctl.conf
Add to the bottom of the file:
vm.nr_hugepages=256

$ sudo vi /etc/fstab
Add to the bottom of the file:
huge /mnt/huge hugetlbfs defaults 0 0
$ sudo mkdir /mnt/huge
$ sudo chmod 777 /mnt/huge

$ export RTE_SDK="/home/jethros/dev/netbricks/3rdparty/dpdk"
$ export RTE_SDK="/home/jethros/dev/others/dpdk-stable-18.11.11"
$ export RTE_TARGET=x86_64-native-linuxapp-gcc

$ cd $RTE_SDK
$ make install T=x86_64-native-linuxapp-gcc

$ cd ~/dev/pktgen-dpdk
$ make
```