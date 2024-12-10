**Prepare KALI USB**

```bash
dd if=kali-linux-2020.3-live-amd64.iso of=/dev/sda1 bs=4M

end=7GiB
read start _ < <(du -bcm kali-linux-2020.3-live-amd64.iso | tail -1); echo $start
sudo parted /dev/sda mkpart primary ${start}MiB $end

#take out and insert again

sudo su
mkfs.ext3 -L persistence /dev/sda3
e2label /dev/sda3 persistence

mkdir -p /mnt/my_usb
mount /dev/sda3 /mnt/my_usb
echo "/ union" > /mnt/my_usb/persistence.conf
umount /dev/sda3
```