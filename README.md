# From PopOS to Fedora KDE on an HP Victus with an RTX 5060 — A Chaotic but Worthwhile Journey

## Hardware

- **Laptop:** HP Victus 15-fa2xxx (2025)
- **CPU:** 13th Gen Intel(R) Core(TM) i7-13620H (16) @ 4.90 GHz
- **GPU:** NVIDIA GeForce RTX 5060 Max-Q (8GB) + Intel Raptor Lake-P UHD Graphics (hybrid)
- **WiFi:** Realtek RTL8852BE (PCIe 802.11ax)
- **OS:** Fedora 43 KDE Spin

-----

## Why I Left PopOS

PopOS was a perfectly reasonable place to start exploring Linux. I knew going in that setting up NVIDIA drivers — especially for newer hardware like the RTX 5060 — would be a hassle on any distro, and PopOS’s relatively hand-held Ubuntu base made it a safe landing pad while I got my bearings with Linux in general. And to its credit, it served its purpose for a little over two months.

But at some point, it started feeling like a shoe I’d outgrown. The customization story was frustrating and I found myself fighting over fonts, a splash screen I couldn’t touch, and a cosmic DE that felt suffocating rather than freeing. I’d also started genuinely caring about Linux beyond “how do I get this thing that worked on Windows to work here too”, which is a shift I largely credit to an unexpected conversation with someone who got visibly excited seeing my PopOS screen in class. That kind of contagious curiosity is hard to manufacture.

I wasn’t ready to go straight to Arch on my main machine — I still had uni work and needed stability — so Fedora felt like the right compromise. It’s more involved than PopOS or Mint without going off the deep end. And given that I’ve been identifying red teaming as my direction within cybersecurity, landing on a distro with that kind of reputation felt fitting even if the timing was unplanned.

The timing, for the record, was a surprise 3-week spring break courtesy of regional instability. Make of that what you will.

-----

## The Install Itself

Straightforward. Download the Fedora 43 KDE spin ISO, flash it with Fedora Media Writer, boot from USB, install. The live environment alone was enough to make me immediately regret every month I spent on PopOS — the KDE animations, the battery percentage casually visible in the corner, the fact that I could see hidden files without a terminal incantation. The install completed faster and more quietly than any OS install I’d done before.

And then I rebooted.

-----

## Black Screen: The NVIDIA Problem

First real boot into the installed system: nothing. Black screen. The keyboard backlight was still on, so the system was clearly running — just not displaying anything. I tried `Ctrl+Alt+F2` to drop into a TTY, which had saved me from similar situations on PopOS. Nothing. Tried again. Tried `Ctrl+Alt+F1`. Tried pressing the power button once. Eventually I was just smashing keys hoping something would happen.

What actually worked was getting into the GRUB boot menu and editing the kernel parameters to add `nomodeset` at the end of the linux line. This disables the GPU’s kernel mode setting, which lets the system boot with basic display output instead of handing control to a driver that isn’t installed yet.

With `nomodeset` active the display was stretched and clearly running in a basic mode, but I could see the desktop. Progress.

### Installing the NVIDIA Drivers

The RTX 5060 requires the open kernel modules — the fully proprietary driver does not support it. On Fedora this means going through RPM Fusion.

```bash
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install akmod-nvidia xorg-x11-drv-nvidia-cuda
```

My WiFi was extremely unstable at this point (more on that shortly), so I ended up using aggressive retry flags to catch download windows:

```bash
sudo dnf --setopt=timeout=30 --setopt=retries=999 install akmod-nvidia xorg-x11-drv-nvidia-cuda
```

After installation, build and install the kernel module:

```bash
sudo akmods --force
sudo dracut --force
```

Then enable NVIDIA DRM modesetting:

```bash
sudo grubby --update-kernel=ALL --args="nvidia-drm.modeset=1"
```

Enable NVIDIA power management services:

```bash
sudo dnf install xorg-x11-drv-nvidia-power
sudo systemctl enable nvidia-hibernate nvidia-resume nvidia-suspend
```

Reboot without `nomodeset` this time.

-----

## The WiFi Problem (The Main Saga)

After the NVIDIA driver install and reboot, I went to connect to WiFi to run system updates. The networks showed up in the list. But there was no option to actually join any of them. Clicking a network name did nothing. Right-clicking only offered to delete it.

Running `nmcli dev status` showed the WiFi interface as `UP` but `DORMANT` — connected but not passing traffic. `ip link show` confirmed the WiFi card (`wlo1`) was there but not functioning properly. DNS was completely broken even when the interface appeared connected.

After ruling out the obvious causes, I ran:

```bash
lspci | grep -i wireless
```

Which identified the card as a **Realtek RTL8852BE**. The kernel has a driver for this card in theory, but after checking the module directories:

```bash
ls /lib/modules/6.18.13-200.fc43.x86_64/kernel/drivers/net/wireless/realtek/rtw88/
ls /lib/modules/6.18.13-200.fc43.x86_64/kernel/drivers/net/wireless/realtek/rtw89/
```

Both directories were completely empty. The driver directories existed but contained no actual `.ko` module files. Running `rpm -qa | grep kernel` revealed the issue: **`kernel-modules` was not installed for the running kernel version** (6.18), only `kernel-modules-core`. These are two different packages and the distinction is easy to miss.

### The Offline Fix

With no WiFi and no ethernet, I downloaded the missing package on a separate machine and transferred it via USB:

```bash
# On another machine:
wget https://dl.fedoraproject.org/pub/fedora/linux/updates/43/Everything/x86_64/Packages/k/kernel-modules-6.18.13-200.fc43.x86_64.rpm

# On the Fedora machine after mounting the USB:
sudo rpm -ivh /mnt/usb/kernel-modules-6.18.13-200.fc43.x86_64.rpm
```

The package installed and automatically ran `dracut` to rebuild the initramfs. After a reboot:

```bash
sudo modprobe rtw89
nmcli dev status
```

The WiFi interface appeared. Note: `rtw88_8852be` does **not** work despite the card being an 8852BE — use `rtw89` instead. To make this persistent across reboots:

```bash
echo "rtw89" | sudo tee /etc/modules-load.d/rtw89.conf
```

-----

## Intel iGPU and Display Issues

The Victus uses hybrid graphics — the Intel Raptor Lake iGPU handles the display output and the RTX 5060 handles rendering for demanding tasks. After WiFi was sorted and system updates ran, the Intel driver still wasn’t properly set up. Symptoms included:

- Brightness slider showing 100% when the screen was visibly dim
- `glxinfo` reporting `llvmpipe` (software rendering) instead of hardware
- Display only showing 60Hz instead of the panel’s 144Hz

Fix:

```bash
sudo dnf install intel-media-driver
```

After a reboot, brightness controls worked correctly, `glxinfo` reported the Intel GPU, and `xrandr` showed 144Hz as an available and selectable refresh rate.

-----

## Notes on the RTX 5060 Specifically

- The card is fully recognized by `nvidia-smi` and the kernel module loads correctly
- It does **not** drive the built-in display (that’s the Intel iGPU’s job in this hybrid setup)
- It will handle GPU-accelerated tasks and games via hybrid graphics automatically
- The `Disp.A: Off` in `nvidia-smi` output is normal and expected
- Driver version 580.126.18 was used — ensure you’re on the open kernel module branch, not proprietary

-----

## Summary of Key Fixes

|Problem                   |Fix                                                                     |
|--------------------------|------------------------------------------------------------------------|
|Black screen on boot      |Add `nomodeset` to kernel params, install `akmod-nvidia` via RPM Fusion |
|WiFi not connecting       |Install `kernel-modules` for running kernel version, load `rtw89` module|
|Brightness not working    |Install `intel-media-driver`                                            |
|Display stuck at 60Hz     |Same — `intel-media-driver` fixes iGPU initialization                   |
|`glxinfo` showing llvmpipe|Same — Intel driver needed for display rendering                        |

-----

## Final Thoughts

None of this was particularly fast or smooth, but every problem had a logical cause and a real fix. The NVIDIA situation is well-documented for older cards but sparse for the 50 series specifically. The WiFi issue — `kernel-modules` being absent from a fresh install — is the kind of thing that could genuinely stump someone for days because the directories exist and look right, there’s just nothing in them.

Hopefully this saves someone the USB relay race.
