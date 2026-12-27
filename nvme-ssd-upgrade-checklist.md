# NVMe M.2 SSD Installation & Setup Checklist

A simple checklist for adding or replacing an NVMe M.2 SSD in a desktop PC or compatible laptop.

## Before You Open the Case

- Confirm the motherboard/laptop supports **M.2 NVMe (PCIe)** in the slot you plan to use (and check form factor length, usually `2280`).
- Back up data if replacing an existing boot drive.
- Prepare a small Phillips screwdriver and the **M.2 standoff and screw** (check motherboard box if it is a new slot).

## 1. Safety & Preparation

1. Shut down Windows completely (do not use Sleep or Hibernate).
2. Unplug the power cable (on laptops, disconnect the battery connector if accessible before touching components).
3. Press and hold the power button for 5 to 10 seconds to discharge residual power.
4. Ground yourself by touching an unpainted metal surface to reduce static (ESD) risk.

## 2. Physical Installation

1. Locate the M.2 slot (remove the heatsink cover if present, and peel the protective plastic film off any thermal pad before reinstalling).
2. Align the notch on the NVMe SSD with the key in the M.2 slot.
3. Insert the drive gently at about a 20 to 30 degree angle until fully seated.
4. Press the far end down flat against the standoff and tighten the screw lightly (do not overtighten).
5. Reinstall any heatsink/cover and reconnect power.

## 3. Verify in BIOS/UEFI

1. Power on and enter BIOS/UEFI (`F2` or `Delete`).
2. Confirm the new NVMe SSD appears in the storage/NVMe device list.
3. If installing Windows fresh on this drive, set your USB installer as the boot target.

## 4. Initialize a Secondary Drive in Windows

If the new drive is for extra storage (it will not show up in File Explorer until formatted):

1. Press `Win + X` and open **Disk Management**.
2. When prompted to initialize the new disk, choose **GPT** (standard for modern Windows PCs) and click **OK**.
3. Right-click the **Unallocated** space on the new disk and select **New Simple Volume**.
4. Follow the wizard using **NTFS**, assign a drive letter, and give it a clear label.
5. Confirm the new drive appears and is writable in File Explorer.
