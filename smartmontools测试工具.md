无raid卡或者有raid卡但是磁盘做了NO-RAID:
这两种情况可以直接使用smartctl -a /dev/sdX
做了raid阵列的磁盘必须添加 -d megaraid,N(megaraid是dell常用的阵列卡芯片,不同厂商名称不一样)