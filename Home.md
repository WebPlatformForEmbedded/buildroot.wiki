# Welcome to the buildroot-wpe wiki!

## FAQ

1. After boot the system has no accurate clock (time) value. 

    Solution: 

    * verify the system is connected to the (inter)network. The initial clock time depends on remote time servers.

            ping 8.8.8.8

    * verify the system time, and reboot (power cycle) the system if the time offset is too great.

            date

2. [Building-and-deploying-on-Raspberry-Pi-(2-3)](Building-and-deploying-on-Raspberry-Pi-(2-3))

   Section explains how to build software and how to deploy it to a Raspberry Pi 2 or 3.

3. [Execution architecture](Execution architecture)

   Section explains which processes are running and how they interact at an overall level.

