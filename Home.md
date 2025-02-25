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

## Enabling NPU on Ubuntu  

The Ubuntu image for the Radxa Zero 3W and 3E does not include NPU acceleration by default.  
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

---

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

---

### Step 3: Apply the Changes  

Update U-Boot to apply the configuration:  
```bash
sudo u-boot-update
```

Reboot your system to activate the NPU:  
```bash
sudo reboot
```

---

This should enable the NPU on your Radxa Zero 3! 🚀