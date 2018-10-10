lspci |grep RAID判断物理机器型号,

开启 /etc/default/smartmontools中 start_smartd=yes,smartd_opts="--interval=1800"

含有RAID卡:

    HP,smartd不做定时任务配置

    DELL,对smartctl --scan-open结果解析,并且添加smartd定时检测任务开机添加到smartd.conf文件中

    对其他含有RAID卡的服务器暂时定义为unknown

不含RAID卡:

    直接对/dev/sdX配置定时检测任务 添加smartd定时检测任务开机添加到smartd.conf文件中
