# Portable-Kali-Linux-system-USB-
a setup—most commonly on a USB flash drive or SD card—that lets you run Kali Linux directly on a computer without permanently installing it on the internal hard drive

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

Compare the SHA256 hash sum of the downloaded ISO with that provided on the Kali site (see official guidance). If they are not the same, the download is faulty. Redownload accordingly.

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

Use the disk number of your USB (found using ‘list disk’) and select it according to its size. The ‘clean’ command deletes everything on the selected disk, so it is essential that you select the correct disk number.

However, diskpart does not allow FAT32 formatting of disks larger than 32Gb. So on a 128Gb USB, the format command will not work. Instead, enter ‘create partition primary size=32000’. The remaining space remains unpartitioned but this is acceptable as Rufus re images the USB in the next section.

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

Imaging deletes everything on the selected device. Hence, ensure that you are targeting the correct device, by confirming both the name and capacity of your USB.

Whilst DD mode is not officially supported for all Kali images, it is favoured as it is compatible with more computers. Although Rufus does have a persistence function, Kali do not officially support this. Therefore, we manually construct the persistent partition later.

---

# 4. Starting Kali Linux

Do not remove your USB. Then restart your computer.

Whilst the screen is blank, repeatedly press the relevant BIOS key for your computer brand.

Within the BIOS settings, disable Secure Boot and save.

Open the boot menu and select your USB.

Select the first Live Kali option.

* [Computer boot menu selecting the USB]

* [Kali boot menu with Live options]

Should your USB not show in the boot menu, check the boot sequence within the BIOS.

---

# 5. Identifying the USB

In Kali, open a terminal and type in:

```bash
lsblk
```

* [Terminal output showing the USB device]

Identify your USB according to both its capacity and model. It may be labelled /dev/sdb, with constituent partitions /dev/sdb1 and /dev/sdb2.

Going forwards, wherever you see /dev/sdX it should be replaced by the actual device name. This may be /dev/sdb, /dev/sdc etc. However, it is likely not to be /dev/sda as this is typically your computer’s disk. Again, it is crucial that you identify the right device so that you do not erroneously delete data from the incorrect drive.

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

