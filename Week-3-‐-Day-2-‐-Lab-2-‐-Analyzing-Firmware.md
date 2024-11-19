# Task 1

Open a terminal using the provided shortcut and navigate to Desktop/Firmware_Forensics. The, use Binwalk to identify the image type of openwrt-18.06.1-armvirt-32-zIm.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%201.png)

# Task 2

Utilize binwalk's -E flag to check the entropy of openwrt-18.06.1-armvirt-32-zIm. Then, for comparison, repeat this step for /bin/ls.

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%202.png)

# Task 3

Use strings to extract strings from openwrt-18.06.1-armvirt-32-zIm. Then, for comparison, repeat this step for /bin/ls.

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%203.png)

# Task 4

Utilize binwalk's -Me flags to extract files from openwrt-18.06.1-armvirt-32-zIm. Then, list the content of _openwrt-18.06.1-armvirt-32-zIm.extracted/_3D5C.extracted/.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%204.png)

# Task 5

Emulate the arm_image file using the following command:
```
qemu-system-arm -M virt-2.9 -kernel arm_image -no-reboot -nographic -device virtio-net-pci -netdev user,id=net1,hostfwd=tcp::8080-:80 -device virtio-net-pci,netdev=net1 -append "root=/dev/vda"
```

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%205.png)

# Task 6

In the emulated shell, validate the absence of the root user's password by reading the content of /etc/shadow.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%206.png)

# Task 7

Open Firefox using the provided shortcut and navigate to localhost:8080.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%207.png)

# Task 8

In the emulated shell, disable the firewall using /etc/init.d/firewall stop. Reload localhost:8080 to be presented with OpenWrt's land page, and press the login button.

![Task 8](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%208.png)

# Task 9

Set a new password for the root user by navigating to Go to password configuration. Be sure to set identical values for both the Password and Confirmation fields under Router Password. Scroll down, click Save & Apply, and validate the modification of the root user's password in the emulated shell under /etc/shadow.

![Task 9](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Analyzing%20Firmware/Task%209.png)