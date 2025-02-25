# How to Enable the NPU on the Radxa Zero 3  

Most operating systems for the Radxa Zero 3W or 3E do not have the NPU enabled by default.  
This guide explains how to enable the NPU by adding an overlay to the device tree.  

We cover the three most popular operating systems.  

### Prerequisites  
Before you begin, ensure that your board has at least **2 GB of RAM**, as this is the minimum requirement for the NPU to function properly.  

You can check your available memory with:  
```bash
free -m
```

---

## Ubuntu 22.04 / 24.04  

[Joshua Riek's](https://github.com/Joshua-Riek/ubuntu-rockchip) Ubuntu image for the Radxa Zero 3W and 3E does not include NPU acceleration by default.  
To enable the NPU, you need to install the appropriate overlay and modify the boot configuration.  

### Step 1: Locate the Kernel Device Tree Overlays  

Navigate to the overlay directory:  
```bash
cd /lib/firmware/$(uname -r)/device-tree/rockchip/overlay
```

Look for the NPU-related overlay files:  
```bash
ls | grep npu
```

You should see files similar to these:  
```
rk3568-npu-disable.dtbo  
rk3568-npu-enable.dtbo  
```

> Note: The **RK3568 NPU overlay** is used because the RK3566 NPU in the Radxa Zero 3 is identical to the RK3568 NPU.  

If you cannot find these files, search your system with:  
```bash
sudo find / -name 'rk3568-npu*'
```
We need the `rk3568-npu-enable.dtbo` file.

### Step 2: Modify the Boot Configuration  

Now that we know the location of the overlay, let's add it to the boot configuration.  

Edit the **u-boot** configuration file:  
```bash
cd /etc/default
sudo nano u-boot
```

Uncomment or add the following lines (make sure **U_BOOT_UPDATE** is set to `"true"`):  
```bash
U_BOOT_UPDATE="true"
U_BOOT_FDT_OVERLAYS="rk3568-npu-enable.dtbo"
U_BOOT_FDT_OVERLAYS_DIR="/lib/firmware/$(uname -r)/device-tree/rockchip/overlay"
```
![Screenshot from 2025-02-23 18-13-55](https://github.com/user-attachments/assets/d4cf40f1-6f4b-4d18-aaea-c4ac4a4316a2)

### Step 3: Apply the Changes  

Update U-Boot to apply the configuration:  
```bash
sudo u-boot-update
```

Reboot your system to activate the NPU:  
```bash
sudo reboot
```

![Screenshot from 2025-02-23 18-12-18](https://github.com/user-attachments/assets/c7e3e134-36cb-4429-98ec-7243be42445f)

### Troubleshooting: NPU Not Working?  

If your NPU isn't working, check the following:  

1. Open the `extlinux.conf` file:  
   ```bash
   sudo nano /boot/extlinux/extlinux.conf
   ```
2. Look for the following line, which should have been added by the `u-boot` tool:  

![Screenshot from 2025-02-23 18-09-49](https://github.com/user-attachments/assets/d5dbebcd-0e06-48cc-85b6-fce6891f681b)

In rare cases, the `u-boot` tool might fail to update this file automatically.<br>
If that happens, add it manually, ensuring the correct folder path and filename.<br>
It should resolve the issue.  

---
## Armbian  

Like Ubuntu, the Armbian image for the Radxa Zero 3W and 3E enables NPU acceleration neither.  
To enable the NPU, you need to install the appropriate overlay and modify the boot configuration.  

### Step 1: Add the NPU Overlay  

First, create a directory for user overlays:  
```bash
sudo mkdir /boot/overlay-user
```

Move the NPU overlay file to the newly created directory:  
```bash
sudo mv ~/Downloads/rk3568-npu-enable.dtbo /boot/overlay-user
```
### Step 2: Modify the Boot Configuration  

Edit the **armbianEnv.txt** file:  
```bash
sudo nano /boot/armbianEnv.txt
```
Look for a line that starts with user_overlays=. If it doesn't exist, add it to the file.<br>
Add the name of your overlay (without the .dtbo extension) to the user_overlays line.<br>
If there are already other overlays listed, separate them with spaces. For example:<br>
```bash
user_overlays=rk3568-npu-enable
```
![Screenshot from 2025-02-24 18-33-12](https://github.com/user-attachments/assets/90271afd-e659-4f69-8a25-6a7c76d2fb52)

Save and exit by pressing `<Ctrl>+<X>`, then `<Y>`, and `<Enter>`.  

### Step 3: Apply the Changes  

Reboot your system to activate the NPU:  
```bash
sudo reboot
```
### Step 4: Verify NPU Activation  

After rebooting, check if the NPU is recognized by running:  

![Screenshot from 2025-02-24 18-32-50](https://github.com/user-attachments/assets/1aa9b3ed-6180-40d3-b531-a3ec47c3c4b0)

---
