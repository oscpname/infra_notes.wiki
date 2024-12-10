**Making ISO files**

```bash
#create ISO file from any folder
mkisofs -o testiso.iso ~/iso-files

#mount disk
#create folder
mkdir ~/iso-mount
#mount disk there
sudo mount -o loop testiso.iso ~/iso-mount
#unmount
sudo umount ~/iso-mount
```