# Why Raspberry Pi?
[Raspberry Pi](https://www.raspberrypi.com) single board computers are popular and inexpensive, and make an excellent platform for running ShootPoints-Web in the field.

# Which Models are Supported?
ShootPoints-Web has been used on Raspberry Pi 2 Model B computers on excavations in Iraq. Because of its good balance of small size, reasonable speed, low power consumption, full-sized USB port, and built-in Wi-Fi, I prefer deploying on the [Raspberry Pi 3 Model A+](https://www.raspberrypi.com/products/raspberry-pi-3-model-a-plus/), but it will run equally well on any currently-produced model.

# What Do These Instructions Do?
The procedure documented below will turn your Raspberry Pi into a headless data collector for use in the field. By following it you will install the latest version of Raspbian OS onto your device, configure it to create a Wi-Fi network called “shootpoints,” and set ShootPoints-Web to run at startup.

***

# Install Rasbian
1. Download and install the [Raspberry Pi Imager app](https://www.raspberrypi.com/software/).
1. Launch Raspberry Pi Imager, and choose the appropriate device.  
![Choose Device](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/4f3b3667-6255-43a7-afbd-ce427fd168e9)
1. Click the “Choose OS’ button and then “Raspberry Pi OS (other).”  
![Choose OS](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/aef4d7b2-abb7-49f6-94b4-44f66a8a23f5)
1. Select the appropriate *Lite* version of the Raspberry Pi OS. (For a Raspberry Pi 3 Model A+ this is “Raspberry Pi OS (Legacy, 64-bit) Lite.”)  
![Choose RPi OS Lite](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/53cecb75-284b-455a-a692-1640b241fa60)
1. Choose the storage medium (i.e., the microSD card that you will install in the Raspberry Pi).  
![Choose Storage Medium](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/730e2c2f-e884-44e8-9b4e-8093e87a9cd2)
1. You *will* use OS customisation, so click the “Edit Settings” button.  
![Edit OS customisation settings](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/996f3076-e54e-425a-a2ee-65e0551d2c99)
1. Under the OS Customisation “General” tab set the hostname, username, and password all to “shootpoints” and set your locale.  
![OS Customization Settings](https://github.com/user-attachments/assets/7ef206a6-3247-42ca-b7d2-44e0fc57b98f)
1. Under the OS Customisation “Services” tab enable SSH with password authentication.  
![Enable ssh](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/405cd2fe-0fea-4add-bdcc-1ff1c6313194)
1. Save the customizations and then write the image to the microSSD, accepting the fact that any existing data on the storage medium will be lost, and entering your password when prompted.

# Install ShootPoints-Web
1. (*optional*) Connect the Raspberry Pi to an external monitor with HDMI.
1. Connect the Raspberry Pi to your local network with ethernet and power it on. (Models without an ethernet port will need a USB to ethernet adapter.)
1. Wait a few minutes for the device to fully configure itself. If it’s connected to a monitor you can wait until the login prompt appears.
1. Use ssh to connect to the Raspberry Pi from another computer on the same network. (Window users may need to install [Putty](https://www.putty.org) first.)  
`ssh shootpoints@shootpoints.local`  
Note: depending on your network configuration, you may have to connect to the Raspberry Pi with its IP address instead of shootpoints.local.
1. Run the installation script.  
`curl -s https://raw.githubusercontent.com/Lugal-PCZ/shootpoints-web-rpi-installer/main/install-shootpoints-web.sh | bash`
1. Shut down the Raspberry Pi.  
`sudo shutdown -h now`

## Fix the WiFi Hotspot on Raspberry Pi 2
Raspberry Pi 2 devices don’t have built-in WiFi, so they need a USB WiFi adapter to set up the shootpoints hotspot. For some unknown reason, though, the instructions above leave it without a valid IP address on its wireless interface. So to fix this and enable the WiFi hotspot on these older devices, follow these steps:
1. Connect to the Rasbperry Pi with ssh, as above.
1. Type `sudo /etc/network/interfaces`.
1. Enter the following, then type ctrl-X and then y to exit nano and save your changes, and `sudo shutdown -h now` to shut down the device.
```
auto wlan0
iface wlan0 inet static
  address 192.168.111.1
  netmask 255.255.255.0
  gateway 192.168.111.1
  broadcast 192.168.111.255
  dns-nameservers 192.168.111.1
```

***

# Next Steps

## USB-to-Serial Adapter
Plug a USB-to-serial adapter into the Raspberry Pi to connect it to the total station’s serial cable. For my Topcon total station, I use [this USB to hirose cable](https://www.amazon.com/gp/product/B077PSML8J).

## Enclosure
[3D print an enclosure for your Raspberry Pi.](https://github.com/Lugal-PCZ/ShootPoints-Web/wiki/Raspberry-Pi-Enclosure)
