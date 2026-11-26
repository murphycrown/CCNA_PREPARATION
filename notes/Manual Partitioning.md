- Use `lsblk` to see the disk tree
![[lsblk.png]]

- After locating the disk name.Use `sudo parted /dev/sda print free` to see the exact disk model, size and the unallocated space.

![[parted_print_free.png]]

- Output shows that we have 4990 MB unallocated disk space.
## Using Fdisk

- In order to safely expand disk space.Use `fdisk`
- `Fdisk`edits the partition table entries, not the actual data blocks.If you delete a partition entry and recreate it starting at the exact same starting sector, your data stays safe while allowing you to claim the new ending sector.

- Type `sudo fdisk /dev/sda`

- Type `p`to print the partition table:
 ![[fdisk_p.png]]

- Write down the start sector of the partition you want to edit.In our case, partition is /dev/sda2 and the start sector is 4096.

- Type `d` and select your partition number to delete the metadata of the particular partition.In our case, it is 2.

![[fdisk_d.png]]

- Type `n` to create new partition and select the same partition number.
- Enter the exact same start sector that you wrote down.
- For the last sector, press enter to go with default or specify it by yourself.By default, it grabs the maximum space available.

![[fdisk_n.png]]

- Type `w` to write changes to the disk.
- Sometimes kernel doesn't immediately notice the partition change.Use `sudo partprobe /dev/sda` command to force the kernel to read the partition table again

## Filesystem size

- Use `df -Th` command to see the filesystem size
![[df -TH.png]]

Notice that, output is different from `lsblk` , because `lsblk` shows the partition size while the `df` shows the filesystem inside that parition. It shows the previous value fro /dev/sda2, because we only extend the parition size not the filesystem inside of it.

- Use ` sudo e2fsck -f /dev/sda2` to make sure that there is no data corruption.
- Use `sudo resize2fs /dev/sda2` command to make the filesystem to fill up the remaining space.
![[resize2fs.png]]

## Creating a partition

- Use `sudo fdisk /dev/sda` command.
- Type `n` and specify the number for the partition.
- Type `w` after specifying the start and end sectors correctly.
- Use`sudo mkfs.[ext4/optional] /dev/sda3`.
- Create a folder using `mkdir mnt` command.
- Use `sudo mount /dev/sda3 mnt ` command to mount the partition.
- Use `df -Th` command to verify 
## Resizing Partition
- **Resize Filesystem First and then the partition itself**
- Unmount the partition using: `sudo umount /dev/sda3`
- Check the filesystem:`sudo e2fsck -f /dev/sda3`
- Resize the filesystem: `sudo resize2fs /dev/sda3 500MB`
- Shrink the partition:`sudo parted /dev/sda`
- Use `unit GB` for better view
- Use `print` to see the partition table
- Type `resizepart [partition_number] [new_ending_point/25GB]`
- Type `quit`


## Creating /home directory in separate partition

- Use `sudo resync -aHAXv /home/elliot mnt` to safely move the existing files from the user's home directory to the new partition.
- Use `sudo blkid` command to grap the UUID in case the partition name changes
![[blkid.png]]

- Use `sudo nano /etc/fstab` command to specify the mount point
`UUID=YOUR-UUID /home/elliot ext4 defaults 0 2` 
- 2 indicates the partition is going to be checked after root.

- Backup your `/home`  directory just in case:`mv /home/elliot /home/elliot.bak`
- Create a mount point `mkdir /home/elliot`
- Use `sudo mount -a` to mount all filesystem defined in `/etc/fstab`


## Disk Encryption

- Use `sudo cryptsetup luksFormat /dev/sda3 `

![[cryptsetup_Luksformat.png]]

- To use the partition you must open it, which decrypts it and maps it to a virtual block device
	- `sudo cryptsetup open /dev/sda3 secure_home`
- After you correctly enter the passphrase, you will see the secure_home in `lsblk` output.
- Now, you should create a filesystem inside the encrypted container to be able use it
	- `sudo mkfs.ext4 secure_home`
- Now, you can mount the `/dev/mapper/secure_home` and use it, but let's close the container to configure auto-unlocking at boot.
	- `sudo cryptsetup close secure_home`
### Configuring auto-unlocking at boot

- Use `blkid` command to get the UUID for /dev/sda3
- Edit the `/etc/crypttab`
- Add the following lines:`secure_home UUID=044723c1-4b65-49ed-83c4-6baf04abf85c none luks
`
- Edit the `/etc/fstab`
- Change the previous line to this:
	- `/dev/mapper/secure_home  /home/elliot ext4 defaults 0 2
`
- Type `sudo systemctl daemon-reload` to test your setup

## Moving Partitions

### First option (Safest)

Initial partition table:

![[Initial_partition_table.png]]

You can backup the files inside the partition and delete it to change its start and end sectors.After you created a partition you can restore your files from backup folder using `rsync` command.

Here is the partition after applying the operations to /dev/sda4

![[result_partition.png]]

### Second Option (Raw block shifting)

- Even though, there are some CLI tools such as `dd`, it is recommended to use GParted for moving partitions.Because CLI tools, such as `dd` doesn't have some many features.On other hand with its builtin libraries GParted is considered as the safest way of moving partitions.