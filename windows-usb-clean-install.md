# Windows 10/11 Clean USB Installation Checklist

A step-by-step guide for performing a clean Windows installation from a USB flash drive.

## Before You Start

- Back up important user files (Desktop, Documents, Downloads, browser bookmarks, and any local app data).
- Confirm the Windows edition and activation status (digital license tied to motherboard/Microsoft account, or product key).
- Prepare an **8 GB or larger** USB flash drive (all existing data on it will be erased).
- Keep the laptop plugged into power during the entire installation.

## 1. Create Bootable USB Media

1. Download the official Windows 10 or Windows 11 **Media Creation Tool** (or official ISO + Rufus) from Microsoft.
2. Select the target USB drive and let the tool finish writing the installer files.
3. Safely eject the USB drive before unplugging.

## 2. Boot from USB

1. Insert the USB drive into the target PC and restart.
2. Press the manufacturer boot menu key repeatedly during startup (common keys: `F12` Dell/Lenovo, `F9` HP, `F8` ASUS, `F11` MSI).
3. Choose the **UEFI** entry for your USB drive.
4. If the USB does not appear, enter BIOS/UEFI (`F2` or `Delete`), verify USB Boot is enabled, and check boot order.

## 3. Install Windows

1. Select language, time/currency format, and keyboard layout.
2. Click **Install now**, then choose **Custom: Install Windows only (advanced)**.
3. For a clean wipe of the target OS drive, select the existing OS partitions on the **correct disk** and delete them carefully until it shows as **Unallocated Space**.
4. Double-check you are NOT deleting a secondary data drive.
5. Select the Unallocated Space and click **Next**. Windows will create the required partitions automatically and reboot once or twice.

## 4. Post-Installation Checklist

- Complete out-of-box setup (region, user account, privacy options).
- Connect to the internet and run **Windows Update** repeatedly until no updates remain (including optional driver updates if needed).
- Open **Device Manager** and verify there are no yellow exclamation marks on chipset, Wi-Fi, audio, or graphics drivers.
- Install required company/user software (browser, Microsoft Office, antivirus/endpoint tools, PDF reader, printers).
- Verify system clock, time zone, display scaling, and user account type (Standard vs. Administrator).
