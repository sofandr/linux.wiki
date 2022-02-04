rem D:\qemu\qemu-system-i386.exe -m 8 -kernel bzImage ^
rem -initrd RESCUE.gz  -append "devfs=nomount ramdisk_size=2800 initrd=rescue.gz vga=normal root=/dev/ram0 rw" 

rem D:\qemu\qemu-system-i386.exe -m 16 -kernel bzImage ^
rem -initrd RESCUE.gz  -append "devfs=nomount ramdisk_size=4800 initrd=rescue.gz vga=normal root=/dev/ram0 rw" ^
rem -net nic,model=e1000,vlan=2 -net tap,ifname=tap-qemu,vlan=2

rem D:\qemu\qemu-system-i386.exe -m 12 -kernel bzImage -initrd RESCUE ^
rem -vga cirrus -append "vga=789 video=1024x768" ^
rem -net nic,model=e1000,vlan=2 -net tap,ifname=tap-qemu,vlan=2 
                                                           
rem -hda E:\MY.VIRTUAL\caldera_linux\c.vdi

rem C:\qemu\qemu-system-x86_64.exe -m 512 -kernel bzImage -initrd initramfs_busybox.cpio.gz
rem C:\qemu\qemu-system-x86_64.exe -m 512 -kernel bzImage -initrd initramfs.cpio.gz
rem C:\qemu\qemu-system-x86_64.exe  -m 512 -kernel bzImage -initrd initramfs.cpio.gz

rem C:\qemu\qemu-system-x86_64.exe -append "console=ttyS0 rw" -serial stdio -m 512 -kernel bzImage -initrd initramfs.cpio.gz
C:\qemu\qemu-system-x86_64.exe -m 512 -kernel bzImage -initrd initramfs.cpio.gz

rem ifname=tap-qemu
rem -net nic,model=e1000,vlan=0,mac=00:aa:00:60:00:01 -net tap,ifname=TAP
rem tap-qemu
rem "devfs=nomount init=/linuxrc vga=normal ramdisk_size=19000 root=/dev/ram0 rw"
rem -m 64 -kernel rip-56/boot/kernel -initrd rip-56/boot/kernelrescue.gz  
rem -hda rootfs.img -append "root=/dev/hda1 init=/bin/ash" 
rem append > console=ttyS0
rem -nographic




