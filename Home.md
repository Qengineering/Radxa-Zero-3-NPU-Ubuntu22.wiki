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
To enable the NPU, you need to download the appropriate overlay and modify the boot configuration.  

### Step 1: Download the NPU Overlay
Since the Armbian OS lacks additional overlays, you must first download the NPU overlay.<br>
You can find the link to [download the rk3568-npu-enable.dtbo](https://github.com/Qengineering/Radxa-Zero-3-NPU-Ubuntu22) here.

### Step 2: Add the NPU Overlay  

Next, create a directory for user overlays:  
```bash
sudo mkdir /boot/overlay-user
```

Move the NPU overlay file to the newly created directory:  
```bash
sudo mv ~/Downloads/rk3568-npu-enable.dtbo /boot/overlay-user
```
### Step 3: Modify the Boot Configuration  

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

### Step 4: Apply the Changes  

Reboot your system to activate the NPU:  
```bash
sudo reboot
```
### Step 5: Verify NPU Activation  

After rebooting, check if the NPU is recognized by running:  

![Screenshot from 2025-02-24 18-32-50](https://github.com/user-attachments/assets/1aa9b3ed-6180-40d3-b531-a3ec47c3c4b0)

---
Here's the improved version of your **Radxa Debian OS** section with clearer instructions and formatting:  

---

## Enabling the NPU on Radxa Debian OS  

The Radxa Debian OS does not enable NPU acceleration by default.  
To activate the NPU, you need to use the `rsetup` tool to modify the overlay tree.  

---

### Step 1: Open `rsetup`  

Launch the `rsetup` utility with:  
```bash
sudo rsetup
```

---

### Step 2: Enable the NPU  

Navigate through the menu and select the **NPU** option:  

![NPU Selection](https://github.com/user-attachments/assets/67b5b889-3531-4af5-9ca7-1d345040388c)  
<br>  
![NPU Enable Confirmation](https://github.com/user-attachments/assets/064c1db4-b2c1-4912-a839-de6c2615c65d)  

---

### Step 3: Reboot the System  

After enabling the NPU overlay, reboot the system for the changes to take effect:  

![Reboot Prompt](https://github.com/user-attachments/assets/92466bde-f6bc-40ca-9af6-aa2615b6b031)  

```bash
sudo reboot
```

---

### Step 4: Verify NPU Activation  

After rebooting, check if the NPU is recognized:  

![NPU Status Check](https://github.com/user-attachments/assets/9c8d5680-6f12-495c-a284-7f575e9dc0ee)  

You may also want to inspect the `/boot/extlinux/extlinux.conf` file to confirm that `rsetup` has correctly applied the overlay:  

![extlinux.conf Verification](https://github.com/user-attachments/assets/58349203-2c20-4ea2-b465-90f4c5a515a4)  

---

### Troubleshooting: NPU Not in the List?  

If the NPU option is missing from `rsetup`, you may need to perform a **full system update**:  

![System Update](https://github.com/user-attachments/assets/3ddde23b-57be-48d0-a5a6-c21b9fd53ea4)  

After updating, try running `rsetup` again and check if the NPU option is available.  
