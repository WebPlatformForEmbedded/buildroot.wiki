# Welcome to the buildroot-wpe wiki!

## Building and deploying on Raspberry Pi (2/3)

[See here](Building-and-deploying-on-Raspberry-Pi-(2-3))

## FAQ

1. After boot the system has no accurate clock (time) value. 

    Solution: 

    * verify the system is connected to the (inter)network. The initial clock time depends on remote time servers.

            ping 8.8.8.8

    * verify the system time, and reboot (power cycle) the system if the time offset is too great.

            date

2. [Building-and-deploying-on-Raspberry-Pi-(2-3)](Building-and-deploying-on-Raspberry-Pi-(2-3))