**English** | [中文](../../zh/10-power-on-setup/README.md)
> Translation status: ✅ synced with zh

# 10 Power-On & Device Setup

> Difficulty: ⭐ Beginner
> Estimated time: 30 minutes
> What you'll learn: Unboxing, correct power-on, first login, connecting to Spark with NVIDIA Sync
> Prerequisites: None — start here
> 🌐 Official English source: https://docs.nvidia.com/dgx/dgx-spark/first-boot.html

> 🚧 This chapter is still being written. Structure and key points are set; command details to be added.

## Scenario

Why this step is the starting point — the very first thing to do after receiving the device is to power it on correctly and enable remote access. Everything that follows is built on this foundation.


## Step-by-Step

### Step 1: Unboxing

![](assets/02-pack01.jpg)

![](assets/03-pack02.jpg)

The lower layer of the box is the accessories compartment, containing the power adapter, power cable, and a quick-start guide.

### Step 2: Connect Peripherals

Spark supports two ways to initialize:
- Monitor + keyboard/mouse, set up directly
- A laptop connected to Spark's built-in Wi-Fi hotspot (the SSID and password are printed on the cover of the quick-start guide), configured through a browser

Connecting a monitor directly is recommended — it's friendlier for beginners.

Prepare in advance:
- Monitor, HDMI interface
- Keyboard and mouse, USB interface
- A USB-C dock/hub
- Ethernet cable, optional, if connecting to the network over wired

![](assets/01-RearPanel.png)

`⚠️ Note` The leftmost USB port is the power input port. The USB-C dock can be plugged into any of the other three USB ports.

### Step 3: First Power-On
(TODO: `# On the DGX Spark` — boot flow, indicator-light meanings, ✅ expected output, ⚠️ if it errors → [91 Hardware/Power](../90-faq/91-hardware-power.md))

Spark powers on automatically once connected to power.
Once the boot screen appears, follow the on-screen prompts to complete setup in order:
- 1. Language and timezone selection
- 2. Keyboard layout selection (local setup only)
- 3. Terms and conditions
- 4. User account creation
- 5. Information sharing settings (optional)
- 6. Wi-Fi network selection (if an Ethernet cable providing internet access is already plugged in, this step is skipped automatically.)
- 7. Wi-Fi password
- 8. Join the Wi-Fi network (the system will connect to your Wi-Fi network and turn off the access point)
- 9. Software download and installation
  - After connecting to the network, the system automatically downloads and installs the complete software image. This may take some time, and the system may reboot multiple times to complete the process.
  - If you are setting up from another computer over the network, you will not be able to access the device during this period. Even if the interface shows the device restarting, the process may continue for tens of minutes to finish setup.
- 10. Installation complete (after installation finishes, the device reboots automatically and is then ready to use.)


### Step 4: Set Up Remote Login

Spark has an SSH server enabled by default — you can SSH in directly using the username and password you set up.

`Tip 👉` Assign Spark a fixed/static network IP to make it convenient to use as an AI server later.

To enable remote desktop, follow these steps:
- Enable automatic desktop login
  - Open system settings and go to the "Users" option.
  - Click the "Unlock" button and enter the current user password.
  - Turn on the "Automatic Login" option.
- Enable remote desktop
  - Open system settings, go to the "System" option, and select "Remote Desktop".
  - Check "Desktop Sharing" and "Remote Control", and set a username and password.
  - You can then connect to Spark's desktop via Windows "Remote Desktop Connection".
  - `⚠️ Note` Because the keyring is not unlocked at system startup, the sharing password set here changes automatically after each reboot. Follow the steps below to resolve this.
- Create a new passwordless keyring
  - Open a terminal and run `seahorse` to open the "Passwords and Keys" application.
  - Create a new keyring, and make sure not to set a password.
  - Set the new keyring as the default keyring, then reboot the system.
  - After reboot, re-enter the password in the desktop sharing settings.
  - Open the "Passwords and Keys" application and set the login keyring back as the default.

### Step 5: Install and Connect with NVIDIA Sync

Download NVIDIA Sync from the following link:

https://build.nvidia.com/spark/connect-to-your-spark/sync

Follow the guide on the page to install and set up the Sync software and connect to Spark.


## Next Step
→ [20 Software Install](../20-software-install/README.md)

## Troubleshooting Table

| Symptom | Cause | Solution |
|---|---|---|
| (TODO) | | |

For more issues see [90 FAQ](../90-faq/README.md).
