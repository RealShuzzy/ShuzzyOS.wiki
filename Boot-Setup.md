# Bootsetup

- Bootloader - [Systemd-boot](https://wiki.archlinux.org/title/Systemd-boot)
- Loadingscreen - [Plymouth](https://wiki.archlinux.org/title/Plymouth)
- Display Manager - [Ly](https://wiki.archlinux.org/title/Ly)

## Bootloader

**ShuzzyOS** uses [Systemd-boot](https://wiki.archlinux.org/title/Systemd-boot) as its Bootloader.  
>✅ Its **super fast** and **lightweight**, and since its hidden, we dont need a fancy GUI Bootloader  

- When selected in your UEFI, the System boots directly into Systemd-boot 
- Systemd-boot is silenced, meaning its hidden and auto selects ShuzzyOS  
- If you wish to select other boot options, press `space` during your Motherboard-Manufacturers-Bootscreen to show the Bootloader 
### Boot options
>By default the Bootloader has 3 Boot options
- ShuzzyOS (Default, silent boot)
- ShuzzyOS Fallback (Debug mode, normal Archlinux boot) 
- Reboot Into Firmware Interface (Boot into your UEFI)

If you wish to add a boot option, make a new entry in `/boot/loader/entries/example.conf` and call it whatever you want

[Systemd-boot Man Page](https://man.archlinux.org/man/systemd-boot.7.en)

[Man Page](https://man.archlinux.org/man/loader.conf.5#OPTIONS)
> the config is located in `/boot/loader/loader.conf`  

Edit the existing boot entry  
Add a new boot entry (for eg. Windows dual Boot)  

## Loading screen
Plymouth

## Display Manager
Ly(maybe)


