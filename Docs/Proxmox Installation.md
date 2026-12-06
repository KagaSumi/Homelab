# Devices
## 3x Dell Latitude 7330 
- I7 - 1265U (12 Cores)
- 16Gb DDR4 RAM
- 256GB SSD

# Installation
I have setup Proxmox on each of my Dell Latitude 7330 each named
- pve01 (10.0.0.51)
- pve02 (10.0.0.52)
- pve03 (10.0.0.53)

Once I installed Proxmox I disabled the enterprise repositories and added the no-subscription repository

Then I would enter the shell and perform
```sh
apt update && apt full-upgrade
```
## Display Service
After performing the upgrade I created a systemd service to send write a 0 on the screen panel brightness to turn off the screen on all my laptops

I created `disable-laptop-display.service` in `/etc/systemd/system/`
```Systemd
[Unit]
Description=Turn off laptop display after boot
After=multi-user.target

[Service]
Type=oneshot
User=root
ExecStart=/bin/bash -c 'sleep 10; echo 0 > /sys/class/backlight/intel_backlight/brightness'

[Install]
WantedBy=multi-user.target
```
then performed a 
`systemctl daemon-reload` then enable and start the service

Now when my Proxmox laptops boot their backlight for the laptop display will power off in 10 seconds allowing me to reduce the power consumption of my nodes


## Cluster
I then created a cluster on pve01 and had pve02 and pve03 join it now i am able to see all 3 devices on the the same dashboard