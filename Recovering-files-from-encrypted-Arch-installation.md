# 

You may brick your Arch system, either by accident or possibly due to other reasons. Don't panic! You most likely will fix your system or at the very least recover your precious files while you [troubleshoot](https://wiki.archlinux.org/title/General_troubleshooting) what went happened. If you haven't already backed up your data, this will (unfortunately) be a good learning experience to maintain good data storage practices in the future. If you have encrypted your LVM volumes with LUKS (what I've done), the following commands will decrypt your drive and let you recover your files.

1. Create a [bootable Linux USB stick](https://wiki.archlinux.org/title/Install_Arch_Linux_on_a_removable_medium). (I chose Xubuntu because that is what I used before switching to Arch).  

2. Boot into the live USB and open a terminal.

3. Install the necessary packages..  
  `$ sudo apt-get update`  
  `$ sudo apt-get install lvm2 cryptsetup`

4. Load module.  
  `$ sudo modprobe dm-crypt`

5. List drives to find where Arch is installed. Mine is labelled `/dev/nvme0n1p3` but yours may be different.  
  `$ sudo fdisk -l`

6. Open the LUKS container for your drive. You will be prompted for the encryption password!  
  `$ sudo cryptsetup luksOpen /dev/nvme0n1p3 myvolume`

7. Confirm the volume group and logical volume names.  
  `$ sudo vgscan`  
  `$ sudo lvs`

8. Make a directories to mount the logical volumes. I am mounting my home and root partitions.  
  `$ sudo mkdir /mnt/HOME`
  `$ sudo mkdir /mnt/ROOT`

9. Mount your logical volumes. They are named `/dev/<volume_group_name>/<logical_volume_name>`.  
  `$ sudo mount /dev/volgroup0/lv_home /mnt/HOME`  
  `$ sudo mount /dev/volgroup0/lv_root /mnt/ROOT`

10. Access your files and transfer to another USB.

11. If you get a permission denied error, give yourself the permission to open the folder/file. `xubuntu` is the default owner name on an Xubuntu live USB.   
  `$ sudo chown -R "xubuntu" /mnt/HOME/`
  `$ sudo chown -R "xubuntu" /mnt/ROOT/`

12. Unmount the logical volumes.  
  `$ sudo umount /mnt/HOME`  
  `$ sudo umount /mnt/ROOT`

13. Close the LUKS container.  
  `$ sudo cryptsetup close myvolume`


# References

* https://askubuntu.com/questions/653408/mounting-encrypted-luks-partition-from-live-cd
* https://unix.stackexchange.com/questions/445652/how-to-mount-and-de-encrypt-a-luks-encrypted-partition-to-recover-files

