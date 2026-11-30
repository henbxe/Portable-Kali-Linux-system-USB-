# Portable-Kali-Linux-system-USB-
run Kali Linux directly on a computer without permanently installing it on the internal hard drive

installation below

# Resources required

- USB (of at least 8GB capacity, I used 128GB) – SanDisk was my choice.
- Computer with access to the internet and running Windows.
- Kali Linux Live ISO – [https://www.kali.org/get-kali/](https://www.kali.org/get-kali/)
- Rufus – [https://rufus.ie/](https://rufus.ie/)

---

# 1. Downloading Kali and Rufus

Download the Kali Live ISO from their website. Also download Rufus. Then connect your USB.

* [Kali website with Live ISO ticked]

Check the SHA256 hash of your downloaded ISO against the one on the official Kali website. If they don't match, the file is corrupted, so download it again.
---

# 2. Deleting previous partitions

Previous partitions can cause issues so it is best practice to remove them prior to imaging.

Launch the Command Prompt as administrator. Then enter:

```bash
diskpart
```

Type in:

```bash
list disk

select disk X

list partition

clean

create partition primary

format fs=fat32 quick

active

assign

exit
```

Use `list disk` to find your USB drive. Check its size and select the correct disk number.

**Be careful:** The `clean` command deletes all data on the selected disk, so make sure you choose the USB and not your computer's main drive.

DiskPart cannot format a USB larger than 32 GB as FAT32. For a 128 GB USB, use this command instead:

`create partition primary size=32000`

This creates a 32 GB partition. The remaining space will stay unused for now, which is fine because Rufus will prepare the USB again in the next step.

---

# 3. Imaging the USB

Start Rufus.

Select your USB under ‘Device’.

Select your Kali ISO under ‘Boot selection’.

Leave ‘Partition scheme’ and ‘Target system’ as they are.

Then click START.

When prompted, select ‘DD Image’.

Allow the process to complete.

* [Rufus with the USB and Kali ISO selected]

* [Rufus message box allowing ISO/ DD Image mode to be selected]

Writing the Kali image will erase everything on the selected USB drive. Make sure you select the correct device by checking its name and storage size.

Although DD mode is not officially supported for every Kali image, it works with more computers.

Rufus has a built-in persistence feature, but Kali does not officially support it. Therefore, we will create the persistence partition manually in a later step.

---

# 4. Starting Kali Linux

Do not remove your USB. Then restart your computer.

Whilst the screen is blank, repeatedly press the relevant BIOS key for your computer brand.

Within the BIOS settings, disable Secure Boot and save.

Open the boot menu and select your USB.

Select the first Live Kali option.

* [Computer boot menu selecting the USB]

* [Kali boot menu with Live options]

if your USB not shown in the boot menu, check the boot sequence within the BIOS.

---

# 5. Identifying the USB

In Kali, open a terminal and type in:

```bash
lsblk
```

* [Terminal output showing the USB device]

Identify your USB according to both its capacity and model. It may be labelled /dev/sdb, with constituent partitions /dev/sdb1 and /dev/sdb2.

Whenever you see `/dev/sdX`, replace it with the actual name of your USB drive, such as `/dev/sdb` or `/dev/sdc`.

It is usually not `/dev/sda`, because that is often your computer's main drive.

**Important:** Always double-check the device name before running any commands to avoid accidentally deleting data from the wrong drive.
---

# 6. Constructing a persistent partition

Access the partition table of your USB:

```bash
sudo fdisk /dev/sdX
```

In succession, enter:

| Input | Function |
|---|---|
| n | Create new partition |
| p | Create primary partition |
| [Enter] | Confirm default partition number |
| [Enter] | Confirm default starting sector |
| [Enter] | Utilise all remaining disk space |
| w | Implement changes |

* [fdisk interface with new partition creation]

Your new partition should be labelled /dev/sdX3. Verify that this is indeed on your USB by again entering ‘lsblk’.

---

# 7. File system formatting

Format the newly created partition using the ext4 file system. Note that it must be labelled ‘persistence’ as Kali searches for a partition with this label at boot.

```bash
sudo mkfs.ext4 -L persistence /dev/sdX3
```

* [Terminal output displaying successful completion of mkfs.ext4]

Again, verify that you are formatting the correct partition.

---

# 8. Inserting persistence configuration

```bash
# Establish and attach mount point

sudo mkdir -p /mnt/my_usb

sudo mount /dev/sdX3 /mnt/my_usb

# Compose configuration file

echo "/ union" | sudo tee /mnt/my_usb/persistence.conf

# Confirm configuration file (Expected output: / union)

cat /mnt/my_usb/persistence.conf

# Detach mount point

sudo umount /mnt/my_usb
```

* [Terminal display of persistence.conf file showing '/ union']

---

# 9. Persistent boot

Reboot:

```bash
sudo reboot
```

Unlike step 4, now select the ‘Live USB Persistence’ option from the Kali boot menu. This must be selected each time. Other boot choices will launch Kali but without persistence.

* [Kali boot menu selecting Live USB Persistence]

---

# 10. Verification

Boot using the ‘Live USB Persistence’ option.

Create a test file:

```bash
echo "Persistence works!" > ~/persistence-test.txt
```

Reboot and once again boot using ‘Live USB Persistence’.

Open the file:

```bash
cat ~/persistence-test.txt
```

* [Terminal output demonstrating continued existence of test file post-reboot]

Provided that ‘Persistence works!’ is displayed, all is good to go.

---

# Common issues and solutions

| Issue | Solution |
|---|---|
| USB fails to boot | Investigate BIOS boot sequence and Secure Boot status. |
| No USB persistence option present in boot menu | Ensure that the partition has been labelled ‘persistence’, and that there is a file called persistence.conf. |
| Data is lost on reboot | You have booted using a standard Live option. Hence select ‘Live USB Persistence’. |
| Windows offers to format USB | Decline. As Windows cannot recognise Linux partitions, it assumes that your USB is empty. |
| Incorrect ISO hash sum | Redownload the ISO from the official site. |
Windows offers to format USB	Decline. As Windows cannot recognise Linux partitions, it assumes that your USB is empty.
Incorrect ISO hash sum	Redownload the ISO from the official site.

