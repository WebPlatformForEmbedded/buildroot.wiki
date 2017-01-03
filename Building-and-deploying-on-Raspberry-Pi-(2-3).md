# Checkout
Make sure the following packages are installed:  

    sudo apt-get install build-essential git subversion cvs unzip whois ncurses-dev bc mercurial pmount  

Make sure you have access to all required repositories:
- buildroot-wpe
- web bridge
- cppsdk
- lib provision
- Netflix (if needed, we will use Netflix in this case)

Generate a public / private key pair, and copy the contents of the public key into GitHub. In your account menu (top right) select **Settings** and the SSH and GPG keys. Click on **New SSH key**, and paste the public key there. Click **Add SSH key**.  

Checkout the main repository:  

    git clone git://github.com/metrological/buildroot-wpe.git

# Build

Enter the repository directory, and show the configurations:  

    cd buildroot-wpe
    ls configs

Select a configuration to build:  

    make raspberrypi2_wpe_nf_yt_ml_defconfig

If needed, you can change the buildroot configuration:  

    make menuconfig

Build the code:  

    make

# Deploy

After the build finished successfully, the following files are present in output/images:  

- bcm2709-rpi-2-b.dtb
- bcm2710-rpi-3-b.dtb
- kernel-marked
- rootfs.cpio
- rpi-firmware
- zImage

Insert the SD card. Find out which device the SD card is attached to (let's call this /dev/sdx).

# Partitioning

Create partitions on the SD card:

    rene@ubuntu:~/workspace/buildroot-wpe$ sudo fdisk /dev/sdx
    
    Welcome to fdisk (util-linux 2.27.1).
    Changes will remain in memory only, until you decide to write them.
    Be careful before using the write command.
    
Display current partition table:

    Command (m for help): p
    Disk /dev/sdx: 7.4 GiB, 7948206080 bytes, 15523840 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x1c313c97

    Device     Boot  Start      End  Sectors  Size Id Type
    ------------------------------------------------------

Delete any existing partitions:

    Command (m for help): d
    Selected partition 1
    Partition 1 has been deleted.

Create new partitions:

   Command (m for help): n
    Partition type
       p   primary (0 primary, 0 extended, 4 free)
       e   extended (container for logical partitions)
    Select (default p): p
    Partition number (1-4, default 1): 
    First sector (2048-15523839, default 2048): 
    Last sector, +sectors or +size{K,M,G,T,P} (2048-15523839, default 15523839): +150M

    Created a new partition 1 of type 'Linux' and of size 150 MiB.

    Command (m for help): t
    Selected partition 1
    Partition type (type L to list all types): b
    Changed type of partition 'Linux' to 'W95 FAT32'.
    
    Command (m for help): n
    Partition type
       p   primary (1 primary, 0 extended, 3 free)
       e   extended (container for logical partitions)
    Select (default p): 
    
    Using default response p.
    Partition number (2-4, default 2): 
    First sector (309248-15523839, default 309248): 
    Last sector, +sectors or +size{K,M,G,T,P} (309248-15523839, default 15523839): 
    
    Created a new partition 2 of type 'Linux' and of size 7.3 GiB.

Write the partition table:
    
    Command (m for help): w
    The partition table has been altered.
    Calling ioctl() to re-read partition table.
    Syncing disks.

Verify the partitions:

    sudo fdisk /dev/sdx
    
    Welcome to fdisk (util-linux 2.27.1).
    Changes will remain in memory only, until you decide to write them.
    Be careful before using the write command.
    
    
    Command (m for help): p
    Disk /dev/sdd: 7.4 GiB, 7948206080 bytes, 15523840 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x1c313c97
    
    Device     Boot  Start      End  Sectors  Size Id Type
    /dev/sdd1         2048   309247   307200  150M  b W95 FAT32
    /dev/sdd2       309248 15523839 15214592  7.3G 83 Linux
    
    Command (m for help): q   

# Creating filesystems

Mount the root partition and create a filesystem:

    sudo mkfs.vfat -F 32 -n boot /dev/sdx1
    sudo mkfs.ext4 -L rootfs /dev/sdx2
    sudo pmount /dev/sdx1
    sudo cp *.dtb /media/sdx1
    sudo cp -r rpi-firmware/* /media/sdx1
    sudo cp -r kernel-marked/* /media/sdx1
    sudo pumount /dev/sdx1
    sync

# Starting

Now remove the SD card, insert it into the Raspberry Pi. Attach at least network, HDMI and power.
The HDMI screen should show the Metrological logo, with the IP address received through DHCP.

You can now use a browser to navigate to this address, and see the plugin overview.

You can also log in using ssh (root/root).
