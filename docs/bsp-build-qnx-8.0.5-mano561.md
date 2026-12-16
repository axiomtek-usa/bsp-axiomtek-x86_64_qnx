[**Back to MANO561 Project**](../README.md)



# MANO561

* [Set Up the Build Environment](#set-up-the-build-environment)
* [Download the Project](#download-the-project)
* [Build Commands](#build-commands)
* [Boot from a USB Flash Drive](#boot-from-a-usb-flash-drive)
    - [Disk Image](#disk-image)
    - [Use the `balenaEtcher` Tool](#use-the-balenaetcher-tool)
* [Boot from a SATA Drive](#boot-from-a-sata-drive)


## Set Up the Build Environment


<div align="right">

[**Back to Top**](#mano561)

</div>
 


Source the QNX SDP environment script before building the BSP:

```console
$ source ~/qnx805/qnxsdp-env.sh
QNX_HOST=$HOME/qnx805/host/linux/x86_64
QNX_TARGET=$HOME/qnx805/target/qnx
MAKEFLAGS=-I$HOME/qnx805/target/qnx/usr/include
```

<div align="right">

[**Back to Top**](#mano561)

</div>
 

## Download the Project


<div align="right">

[**Back to Top**](#mano561)

</div>



Clone the repository and use Git sparse checkout to retrieve only the MANO561 BSP source:

```text
$ cd ~
$ git clone --branch mano561 --single-branch git@github.com:axiomtek-usa/bsp-axiomtek-x86_64_qnx.git MANO561 
```

The MANO561 BSP source files will be available at:

```text
~/MANO561/
```

<div align="right">

[**Back to Top**](#mano561)

</div>



## Build Commands



<div align="right">

[**Back to Top**](#mano561)

</div>


Change to the MANO561 BSP directory and build the project:

```console
$ cd ~/MANO561/
$ make clean
$ make
```


<div align="right">

[**Back to Top**](#mano561)

</div>

 

## Boot from a USB Flash Drive



<div align="right">

[**Back to Top**](#mano561)

</div>


### Disk Image

<div align="right">

[**Back to Top**](#mano561)

</div>


The build generates the following disk image:

| Name | Graphics | Legacy BIOS Boot | UEFI Boot |
| :------: | :------: | :---------------: | :-------: |
| `disk_mano561-805.img` | **Yes** | **No** | **Yes** |



<div align="right">

[**Back to Top**](#mano561)

</div>
 
 
### Use the `balenaEtcher` Tool

<div align="right">

[**Back to Top**](#mano561)

</div>


Download and install the [`balenaEtcher`](https://etcher.balena.io/) tool.

Use `balenaEtcher` to write the QNX disk image to a USB flash drive.

![balenaEtcher-burner](./pics/balenaEtcher-burner.png)


<div align="right">

[**Back to Top**](#mano561)

</div>
 

## Boot from a SATA Drive



<div align="right">

[**Back to Top**](#mano561)

</div>


After booting the MANO561 from the USB flash drive, use the `dd` command to copy the disk image from the USB device to the SATA drive:

```console
# dd if=/dev/umass0 of=/dev/sata0 count=1642496
1642496+0 records in
1642496+0 records out
840957952 bytes (802 M) copied, 27.491 s, 29 M/s
```
After the copy operation completes:

1. Power off the system.
2. Remove the USB flash drive.
3. Power on the MANO561.
4. The system should boot from the SATA drive.

> **Note:**
 
The image size is based on:
```text
512 bytes × 1,642,496 = 802 MiB
```


<div align="right">

[**Back to Top**](#mano561)

</div>


[**Back to MANO561 Project**](../README.md)


