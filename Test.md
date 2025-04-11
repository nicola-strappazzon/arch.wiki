To test this repository, use VirtualBox.

Create and start VM:

```bash
VBoxManage createvm --name ArchLinux --ostype="ArchLinux_64" --register --basefolder=/home/nicola/VirtualBox\ VMs/
VBoxManage modifyvm ArchLinux --ioapic on
VBoxManage modifyvm ArchLinux --memory 1024 --vram 128
VBoxManage modifyvm ArchLinux --nic1 nat
VBoxManage modifyvm ArchLinux --chipset ich9
VBoxManage modifyvm ArchLinux --firmware efi
VBoxManage createhd --filename=/home/nicola/VirtualBox\ VMs/ArchLinux/ArchLinux.vdi --size 1000000 --format VDI
VBoxManage storagectl ArchLinux --name "NVMe Controller" --add pcie --controller NVMe --portcount 1 --bootable on
VBoxManage storageattach ArchLinux --storagectl "NVMe Controller" --device 0 --port 0 --type hdd --medium=/home/nicola/VirtualBox\ VMs/ArchLinux/ArchLinux.vdi
VBoxManage storagectl ArchLinux --name "IDE Controller" --add ide --controller PIIX4
VBoxManage storageattach ArchLinux --storagectl "IDE Controller" --port=1 --device=0 --type=dvddrive --medium=/home/nicola/Downloads/archlinux-2025.02.01-x86_64.iso
VBoxManage startvm ArchLinux --type gui
```

Delete VM:

```bash
VBoxManage storagectl ArchLinux --name "NVMe Controller" --remove
VBoxManage closemedium disk "/home/nicola/VirtualBox VMs/ArchLinux/ArchLinux.vdi" --delete
VBoxManage unregistervm ArchLinux --delete
```
