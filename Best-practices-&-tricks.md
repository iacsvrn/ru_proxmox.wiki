# Общие сведения
***
### Windows 2008:
https://pve.proxmox.com/wiki/Windows_2008_guest_best_practices#Install_additional_VirtIO_drivers
### Windows 10:
https://pve.proxmox.com/wiki/Windows_10_guest_best_practices
### Windows 2012:
https://pve.proxmox.com/wiki/Windows_2012_guest_best_practices
***
# Особенности работы буферной памяти
Могут наблюдаться проблемы при одновременном использовании [KSM](https://pve.proxmox.com/wiki/Dynamic_Memory_Management) и swap. В лучшем случае swap будет наполняться при наличии свободной оперативной памяти, что приводит к замедленной работе гипервизора и ВМ. В худшем случае произойдет полная остановка I/O всех ВМ.  

Ссылка для желающих правильно затюнить KSM https://dlford.io/memory-tuning-proxmox-zfs/
***
# Ускоренный перезапуск гипервизора
https://t.me/ru_proxmox/38987

https://forum.proxmox.com/threads/tip-fast-reboots-with-kexec.35624/