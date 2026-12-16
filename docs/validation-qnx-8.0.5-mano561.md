[**Back to MANO561 Project**](../README.md)
---


# Test Guide

This guide describes the basic functional tests, stress test items, and real-time latency tests performed 
on the Axiomtek MANO561 platform running QNX SDP 8.0.5.

* [Basic Function Test Items](#basic-function-test-items)
    - [Storage](#storage)
    - [Display](#display)
    - [Ethernet](#ethernet)
    - [USB](#usb)
    - [COM](#com) 
    - [SMBus](#smbus)
    - [Digital I/O Connector](#digital-io-connector)
    - [Watchdog](#watchdog)
    - [Hardware Monitor](#hardware-monitor)
    - [PCI-Express x16 Slot (CN20)](#pci-express-x16-slot-cn20)
    - [PCI-Express Mini Card Connector (CN21)](#pci-express-mini-card-connector-cn21)
    - [M.2 Key E Socket (CN22)](#m2-key-e-socket-cn22)
    - [M.2 Key B Socket (SCN1)](#m2-key-b-socket-scn1)
    - [SPI Header (CN24)](#spi-header-cn24)
    - [Audio Jack (CN14)](#audio-jack-cn14)
    - [Audio Header (CN52)](#audio-header-cn52)


* [Stress Test Items](#stress-test-items)
    - [CPU Stress Test](#cpu-stress-test)
    - [Memory Stress Test](#memory-stress-test)
    - [COMx Stress Test](#comx-stress-test)
    - [USB Stress Test](#usb-stress-test)
    - [SATA Stress Test](#sata-stress-test)
    - [Ethernet Stress Test](#ethernet-stress-test)
    - [Thermal Stress Test](#thermal-stress-test)

* [Real-time Latency Test](#real-time-latency-test)
    - [Idle](#idle)
    - [Under USB Drive Stress Test](#under-usb-drive-stress-test)
    - [Under Memory Stress Test](#under-memory-stress-test)
    - [Under Ethernet Stress Test](#under-ethernet-stress-test)
    - [Under CPU Stress Test](#under-cpu-stress-test)

> **NOTE**:

**Test platform:** MANO561 A2-RC with Intel Core 12th-G processor, and PCH=H610E.




# Basic Function Test Items



## Storage


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### SATA



<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_sata_cn7_cn13_1](./pics/mano561_sata_cn7_cn13_1.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_sata_cn7_cn13_2](./pics/mano561_sata_cn7_cn13_2.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>




## Display



<div align="right">

[**Back to Top**](#test-guide)

</div>


| **Display Interface** | **Connector** Name | **Result** |
| :---------------: | :---------------:| :----: |
| **HDMI-1**             |CN6|  OK     |
| **HDMI-2**              |CN6|  OK     |
| **eDP**            | CN50 |  Not verified  |
| **VGA**            | CN5 | Not verified  |
| **LVDS**            |CN29, CN55 | Not verified  |


### HDMI

Start the QNX graphics system by running the following script:


```console
# /scripts/start-graphics.sh
```

![display-graphics](./pics/display-graphics.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


### eDP


![mano561_eDP_cn50_1](./pics/mano561_eDP_cn50_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_eDP_cn50_2](./pics/mano561_eDP_cn50_2.png)


> **NOTE**:

Need find a display panel with the eDP interface to verify. 


<div align="right">

[**Back to Top**](#test-guide)

</div>


### VGA

![mano561_cn5_vga_demo_1](./pics/mano561_cn5_vga_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_cn5_vga_demo_2](./pics/mano561_cn5_vga_demo_2.png)


> **NOTE**:

Need find a VGA cable (590000064100) to verify. 


<div align="right">

[**Back to Top**](#test-guide)

</div>


### LVDS

![mano561_lvds_demo_1](./pics/mano561_lvds_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_lvds_demo_2](./pics/mano561_lvds_demo_2.png)


> **NOTE**:

Need find a display panel with the LVDS interface to verify. 


<div align="right">

[**Back to Top**](#test-guide)

</div>



## Ethernet



<div align="right">

[**Back to Top**](#test-guide)

</div>


| **Ethernet Port** | **Ethernet Controller** | **Result** |
| :---------------: | :---------------: | :----: |
| **CN9**             | Intel® i219-V controller  | OK  |
| **CN12**              | Intel® i226-V controller  | OK|



The MANO561 provides two Ethernet ports: **LAN0, LAN1**.


![mano561_ethernet_demo_1](./pics/mano561_ethernet_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_ethernet_demo_2](./pics/mano561_ethernet_demo_2.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>




### LAN0



![mano561_cn9_ifconfig_demoo](./pics/mano561_cn9_ifconfig_demo.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_cn9_ping_demo](./pics/mano561_cn9_ping_demo.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


### LAN1


![mano561_cn12_ifconfig_demo](./pics/mano561_cn12_ifconfig_demo.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_cn12_ping_demo](./pics/mano561_cn12_ping_demo.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>




## USB


<div align="right">

[**Back to Top**](#test-guide)

</div>


### USB 2.0


![mano561_usb20_demo_1](./pics/mano561_usb20_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_usb20_demo_2](./pics/mano561_usb20_demo_2.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>




### USB 3.2



![mano561_usb32_demo_1](./pics/mano561_usb32_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_usb32_demo_2](./pics/mano561_usb32_demo_2.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



## COM


<div align="right">

[**Back to Top**](#test-guide)

</div>


||Connector Name|Tx|Rx|Used as Console|
| :---: | :---: | :---: | :---: | :---: |
|COM1|CN1|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|
|COM2|CN17|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|
|COM3|CN3|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|
|COM4|CN4|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|$`\color{green}\text{OK}`$|


![mano561_comx_demo_1](./pics/mano561_comx_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_comx_demo_2](./pics/mano561_comx_demo_2.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_com1_console](./pics/mano561_com1_console.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_com2_console](./pics/mano561_com2_console.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_com3_console](./pics/mano561_com3_console.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_com4_console](./pics/mano561_com4_console.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



## SMBus



<div align="right">

[**Back to Top**](#test-guide)

</div>


Check the `/dev` directory to verify that `smb0` is detected: 

![mano561_smbus_demo](./pics/mano561_smbus_demo.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



## Digital I/O Connector


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_dio_cn26_1](./pics/mano561_dio_cn26_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_dio_cn26_2](./pics/mano561_dio_cn26_2.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



A shared library has been developed to support the DI/DO configuration.


Two test applications are provided:

- `mano561_dio_input_test`
- `mano561_dio_output_test`


<div align="right">

[**Back to Top**](#test-guide)

</div>




### Input Test  

<div align="right">

[**Back to Top**](#test-guide)

</div>


#### No DI Pins Grounded

![mano561_dio_input_test_no_pins_grounded](./pics/mano561_dio_input_test_no_pins_grounded.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>

#### Pin 3 Grounded

Connect Pin 3 to Pin 10 (Pin 3 grounded):


![mano561_dio_input_test_pin3_grounded](./pics/mano561_dio_input_test_pin3_grounded.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


#### Pin 5 Grounded

Connect Pin 5 to Pin 10 (Pin 5 grounded):


![mano561_dio_input_test_pin5_grounded](./pics/mano561_dio_input_test_pin5_grounded.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


#### Pin 7 Grounded

Connect Pin 7 to Pin 10 (Pin 7 grounded):


![mano561_dio_input_test_pin7_grounded](./pics/mano561_dio_input_test_pin7_grounded.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### Pin 9 Grounded

Connect Pin 9 to Pin 10 (Pin 9 grounded):


![mano561_dio_input_test_pin9_grounded](./pics/mano561_dio_input_test_pin9_grounded.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



### Output Test


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_dio_output_test_sample_results](./pics/mano561_dio_output_test_sample_results.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


Use a multimeter to verify the output voltages at P2, P4, P6, and P8.




## Watchdog




<div align="right">

[**Back to Top**](#test-guide)

</div>



The `WDTRST#` signal is provided by the `F81966` Super I/O controller.

A shared library, `libmano561_wdt.so`, has been developed to support the watchdog function.

The following images show an example of using this library:



![mano561_watchdog_test_demo_1](./pics/mano561_watchdog_test_demo_1.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_watchdog_test_demo_2](./pics/mano561_watchdog_test_demo_2.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



## Hardware Monitor


<div align="right">

[**Back to Top**](#test-guide)

</div>




A shared library, `libmano561_hw_mon.so`, has been developed to provide hardware monitoring functionality.

The following images show an example of using this library:


![mano561_hw_monitor_demo_1](./pics/mano561_hw_monitor_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_hw_monitor_demo_2](./pics/mano561_hw_monitor_demo_2.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


## PCI-Express x16 Slot (CN20)


![mano561_pcie16_cn20_1](./pics/mano561_pcie16_cn20_1.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_pcie16_cn20_2](./pics/mano561_pcie16_cn20_2.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_pcie16_cn20_3](./pics/mano561_pcie16_cn20_3.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


After installing the test card module (**Quadro P620**), use `pci-tool -v` to verify that the device is detected.

```text
#
# pci-tool -v

Partition: pci

Managing Server ID: 1, pid: 20489, running
B000:D00:F00 @ idx 0
        vid/did: 8086/4660
                Intel Corporation, 12th Gen Core Processor Host Bridge/DRAM Registers
        class/subclass/reg: 06/00/00
                Host-to-PCI Bridge Device

B000:D01:F00 @ idx 1
        vid/did: 8086/460d
                Intel Corporation, 12th Gen Core Processor PCI Express x16 Controller #1
        class/subclass/reg: 06/04/00
                PCI-to-PCI Bridge Device

B000:D10:F00 @ idx 2
        vid/did: 8086/467d
                Intel Corporation, Platform Monitoring Technology
        class/subclass/reg: 11/80/00
                Other DA/DSP Controller

B000:D20:F00 @ idx 3
        vid/did: 8086/7ae0
                Intel Corporation, Alder Lake-S PCH USB 3.2 Gen 2x2 XHCI Controller
        class/subclass/reg: 0c/03/30
                USB Serial Bus Controller (Intel eXtensible HCI)

.
.
.
B001:D00:F00 @ idx 15 in slot 1 of chassis 0
        vid/did: 10de/1cb6
                NVIDIA Corporation, GP107GL [Quadro P620]
        class/subclass/reg: 03/00/00
                PC Compatible VGA Display Controller

B001:D00:F01 @ idx 16 in slot 1 of chassis 0
        vid/did: 10de/0fb9
                NVIDIA Corporation, GP107GL High Definition Audio Controller
        class/subclass/reg: 04/03/00
                Mixed Mode Multi-media Device
.
.
.

B002:D00:F00 @ idx 17 in slot 10 of chassis 0
        vid/did: 8086/15f3
                Intel Corporation, Ethernet Controller I225-V
        class/subclass/reg: 02/00/00
                Ethernet Network Controller


#

```


<div align="right">

[**Back to Top**](#test-guide)

</div>



## PCI-Express Mini Card Connector (CN21)



<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_pcie_mincard_demo_1](./pics/mano561_pcie_mincard_demo_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_pcie_mincard_demo_2](./pics/mano561_pcie_mincard_demo_2.png)


![mano561_pcie_mincard_demo_3](./pics/mano561_pcie_mincard_demo_3.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


After installing the test card module (**WPEQ-261ACNI(BT)**), use `pci-tool -v` to verify that the device is detected.

```text
#
# pci-tool -v

Partition: pci

Managing Server ID: 1, pid: 20489, running
B000:D00:F00 @ idx 0
        vid/did: 8086/4660
                Intel Corporation, 12th Gen Core Processor Host Bridge/DRAM Registers
        class/subclass/reg: 06/00/00
                Host-to-PCI Bridge Device

B000:D02:F00 @ idx 1
        vid/did: 8086/4680
                Intel Corporation, Alder Lake-S GT1 [UHD Graphics 770]
        class/subclass/reg: 03/00/00
                PC Compatible VGA Display Controller

B000:D10:F00 @ idx 2
        vid/did: 8086/467d
                Intel Corporation, Platform Monitoring Technology
        class/subclass/reg: 11/80/00
                Other DA/DSP Controller

B000:D20:F00 @ idx 3
        vid/did: 8086/7ae0
                Intel Corporation, Alder Lake-S PCH USB 3.2 Gen 2x2 XHCI Controller
        class/subclass/reg: 0c/03/30
                USB Serial Bus Controller (Intel eXtensible HCI)
.
.
.

BB001:D00:F00 @ idx 16 in slot 9 of chassis 0
        vid/did: 168c/003e
                Qualcomm Atheros, QCA6174 802.11ac Wireless Network Adapter
        class/subclass/reg: 02/80/00
                Other Network Controller
.
.
.

B002:D00:F00 @ idx 17 in slot 10 of chassis 0
        vid/did: 8086/15f3
                Intel Corporation, Ethernet Controller I225-V
        class/subclass/reg: 02/00/00
                Ethernet Network Controller
#
```



<div align="right">

[**Back to Top**](#test-guide)

</div>



## M.2 Key E Socket (CN22)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_m2_keyE_cn22_1](./pics/mano561_m2_keyE_cn22_1.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_m2_keyE_cn22_2](./pics/mano561_m2_keyE_cn22_2.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_m2_keyE_cn22_3](./pics/mano561_m2_keyE_cn22_3.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



After inserting the test card (**RTL8822CE**), use `pci-tool -v` to verify that the device is detected.

```text
#
# pci-tool -v

Partition: pci

Managing Server ID: 1, pid: 20489, running
B000:D00:F00 @ idx 0
        vid/did: 8086/4660
                Intel Corporation, 12th Gen Core Processor Host Bridge/DRAM Registers
        class/subclass/reg: 06/00/00
                Host-to-PCI Bridge Device

B000:D02:F00 @ idx 1
        vid/did: 8086/4680
                Intel Corporation, Alder Lake-S GT1 [UHD Graphics 770]
        class/subclass/reg: 03/00/00
                PC Compatible VGA Display Controller

B000:D10:F00 @ idx 2
        vid/did: 8086/467d
                Intel Corporation, Platform Monitoring Technology
        class/subclass/reg: 11/80/00
                Other DA/DSP Controller

B000:D20:F00 @ idx 3
        vid/did: 8086/7ae0
                Intel Corporation, Alder Lake-S PCH USB 3.2 Gen 2x2 XHCI Controller
        class/subclass/reg: 0c/03/30
                USB Serial Bus Controller (Intel eXtensible HCI)
.
.
.

B001:D00:F00 @ idx 16 in slot 8 of chassis 0
        vid/did: 10ec/c822
                Realtek Semiconductor Co., Ltd., RTL8822CE 802.11ac PCIe Wireless Network Adapter
        class/subclass/reg: 02/80/00
                Other Network Controller
.
.
.

B002:D00:F00 @ idx 17 in slot 10 of chassis 0
        vid/did: 8086/15f3
                Intel Corporation, Ethernet Controller I225-V
        class/subclass/reg: 02/00/00
                Ethernet Network Controller


#
```



<div align="right">

[**Back to Top**](#test-guide)

</div>




## M.2 Key B Socket (SCN1)



<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_scn1_m2_keyB_1](./pics/mano561_scn1_m2_keyB_1.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_scn1_m2_keyB_2](./pics/mano561_scn1_m2_keyB_2.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_scn1_m2_keyB_3](./pics/mano561_scn1_m2_keyB_3.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


After installing the M.2 storage module via SATA , check using `ls /dev` to verify that the device is detected.


![mano561_scn1_m2_keyB_4](./pics/mano561_scn1_m2_keyB_4.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



## SPI Header (CN24)


![mano561_spi_cn24_1](./pics/mano561_spi_cn24_1.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_spi_cn24_2](./pics/mano561_spi_cn24_2.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


> **NOTE**:

QNX 8 does NOT provide SPI driver for `x86_64` platform.


## Audio Jack (CN14)



![mano561_audio_cn14_1](./pics/mano561_audio_cn14_1.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_audio_cn14_2](./pics/mano561_audio_cn14_2.png)




<div align="right">

[**Back to Top**](#test-guide)

</div>


> **NOTE**:

QNX 8 does NOT provide audio support for `x86_64` platform.



## Audio Header (CN52)




![mano561_audio_header_cn52_1](./pics/mano561_audio_header_cn52_1.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_audio_header_cn52_2](./pics/mano561_audio_header_cn52_2.png)




<div align="right">

[**Back to Top**](#test-guide)

</div>


> **NOTE**:

QNX 8 does NOT provide audio support for `x86_64` platform.



# Stress Test Items


<div align="right">

[**Back to Top**](#test-guide)

</div>


## CPU Stress Test



![mano561_cpu_info_demo](./pics/mano561_cpu_info_demo.png)




<div align="right">

[**Back to Top**](#test-guide)

</div>



| **Test Cases**| **CPU Workers** | **Duration** |
|:---|:---:|:---:|
| **Initial Test** | 1 | 5 minutes |
| **Partial Load Test** | Half the logical CPUs | 30 minutes |
| **Full Load Test** | All logical CPUs | 1 hour |
| **Endurance Test** | All logical CPUs | 8–24 hours |



<div align="right">

[**Back to Top**](#test-guide)

</div>




#### Initial Test



![mano561_cpu_stress_test_1_processor_5_min_results](./pics/mano561_cpu_stress_test_1_processor_5_min_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### Partial Load Test


![mano561_cpu_stress_test_12_processors_30_min_results](./pics/mano561_cpu_stress_test_12_processors_30_min_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### Full Load Test



![mano561_cpu_stress_test_24_processors_1_hours_results](./pics/mano561_cpu_stress_test_24_processors_1_hours_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### Endurance Test


![mano561_cpu_stress_test_24_processors_12_hours_results](./pics/mano561_cpu_stress_test_24_processors_12_hours_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



## Memory Stress Test



<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_mem_info_demo](./pics/mano561_mem_info_demo.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


#### Allocate 1024 MiB and test for 5 minutes


![mano561_mem_1024M_5_Min_results](./pics/mano561_mem_1024M_5_Min_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


#### Allocate 1024 MiB and test for 30 minutes

![mano561_mem_1024M_30_Min_results](./pics/mano561_mem_1024M_30_Min_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### Allocate 2048 MiB and test for 30 minutes


![mano561_mem_2048M_30_Min_results](./pics/mano561_mem_2048M_30_Min_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


#### Allocate 2048 MiB and test for 1 hour


![mano561_mem_2048M_1_h_results](./pics/mano561_mem_2048M_1_h_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>




#### Allocate 2048 MiB and test for 12 hours


![mano561_mem_2048M_12_h_results](./pics/mano561_mem_2048M_12_h_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


> **NOTE:**
>
> - **Requested memory:** Amount of RAM requested for the test buffer.
> - **Elapsed time:** Actual measured duration.
> - **Completed passes:** Number of complete write/read verification cycles.
> - **Total data processed:** Total bytes written and read, counted together.
> - **Write throughput:** Average write speed during the write phases.
> - **Read throughput:** Average read speed during the verification phases.
> - **Data mismatches:** Number of values that differed from the expected pattern.
> - **Test status:** Pass if at least one full pass completed without detected errors.



<div align="right">

[**Back to Top**](#test-guide)

</div>


## COMx Stress Test




| **Baudrate** | **COM1** | **COM2** | **COM3** | **COM4** |
| :---: | :---: | :---: | :---: | :---: |
| **2400** | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ |
| **4800** | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ |
| **9600** | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ |
| **19200** | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ |
| **38400** | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ |
| **57600** | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ |
| **115200** | $`\color{green}\text{Pass}`$ | $`\color{green}\text{Pass}`$ | $`\color{red}\text{Fail}`$ | $`\color{red}\text{Fail}`$ |
| **230400** | $`\color{red}\text{Fail}`$  | $`\color{red}\text{Fail}`$  | $`\color{red}\text{Fail}`$  | $`\color{red}\text{Fail}`$  |



One script, `ser_loop.sh`, has been created to automate the testing:

```text
#!/bin/sh
# usage: ser_loop.sh <port> [seconds]
# e.g.   ser_loop.sh /dev/ser2
#        ser_loop.sh /dev/ser2 60

if [ $# -lt 1 ]; then
    echo "usage: $0 <port> [seconds]"
    exit 1
fi

PORT=$1
TIME=${2:-300}
RATES="2400 9600 19200 38400 57600 115200 230400"
LOG=/tmp/ser_stress_$(basename $PORT).log

if [ ! -c "$PORT" ]; then
    echo "error: $PORT is not a serial device"
    exit 1
fi

: > $LOG
for b in $RATES; do
    stty -icanon -echo -isig -iexten -icrnl -opost \
         -isflow -osflow -ihflow -ohflow < $PORT

    echo "=== $PORT @ $b baud ===" | tee -a $LOG
    /stress_test/ser_stress -b $b -t $TIME -s 1024 $PORT=$PORT 2>&1 | tee -a $LOG
    sleep 2
done

echo "--- summary ($LOG) ---"
grep -E "===|RESULT|PASS|FAIL" $LOG

```



<div align="right">

[**Back to Top**](#test-guide)

</div>


### COM1 (/dev/ser1)


Loop testing conditions:

```text
1. RS232 mode: Pin 2 & 3, Pin 7 & 8 are connected together. 
2. Use the SSH window to do the test:
	$ slay devc-ser8250
	$ devc-ser8250 -e -b115200 3f8,4 2f8,3 3e8,7 2e8,6 &   
```


```text
$ ser_loop /dev/ser1 1800
```

![mano561_com_stress_ser1_results](./pics/mano561_com_stress_ser1_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


### COM2 (/dev/ser2)


Loop testing conditions:

```text
1. Pin 3 & 5, Pin 4 & 6 are connected together. 
2. Use the SSH window to do the test:
	$ slay devc-ser8250
	$ devc-ser8250 -e -b115200 3f8,4 2f8,3 3e8,7 2e8,6 &   
```


```text
$ ser_loop /dev/ser2 1800
```

![mano561_com_stress_ser2_results](./pics/mano561_com_stress_ser2_results.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



### COM3 (/dev/ser3)


Loop testing conditions:

```text
1. Pin 3 & 5, Pin 4 & 6 are connected together. 
2. Use the SSH window to do the test:
	$ slay devc-ser8250
	$ devc-ser8250 -e -b115200 3f8,4 2f8,3 3e8,7 2e8,6 &   
```


```text
$ ser_loop /dev/ser3 1800
```

![mano561_com_stress_ser3_results](./pics/mano561_com_stress_ser3_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


### COM4 (/dev/ser4)

Loop testing conditions:

```text
1. Pin 3 & 5, Pin 4 & 6 are connected together. 
2. Use the SSH window to do the test:
	$ slay devc-ser8250
	$ devc-ser8250 -e -b115200 3f8,4 2f8,3 3e8,7 2e8,6 &   
```


```text
$ ser_loop /dev/ser4 1800
```

![mano561_com_stress_ser4_results](./pics/mano561_com_stress_ser4_results.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



## USB Stress Test



<div align="right">

[**Back to Top**](#test-guide)

</div>


### USB 2.0

#### USB 2.0 Drive Writing Test


![mano561_usb20_flash_drive_write_test_using_zero](./pics/mano561_usb20_flash_drive_write_test_using_zero.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_usb20_flash_drive_write_test_using_urandom](./pics/mano561_usb20_flash_drive_write_test_using_urandom.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### USB 2.0 Drive Reading Test



![mano561_usb20_flash_drive_reading_test_using_zero](./pics/mano561_usb20_flash_drive_reading_test_using_zero.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_usb20_flash_drive_reading_test_using_urandom](./pics/mano561_usb20_flash_drive_reading_test_using_urandom.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


#### USB 2.0 Drive Data Integrity Check



![mano561_usb20_flash_drive_data_integrity_verification](./pics/mano561_usb20_flash_drive_data_integrity_verification.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


### USB 3.x

#### USB 3.x Drive Writing Test


![mano561_usb3x_flash_drive_write_test_using_zero](./pics/mano561_usb3x_flash_drive_write_test_using_zero.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_usb3x_flash_drive_write_test_using_urandom](./pics/mano561_usb3x_flash_drive_write_test_using_urandom.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### USB 3.x Drive Reading Test



![mano561_usb3x_flash_drive_reading_test_using_zero](./pics/mano561_usb3x_flash_drive_reading_test_using_zero.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_usb3x_flash_drive_reading_test_using_urandom](./pics/mano561_usb3x_flash_drive_reading_test_using_urandom.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>


#### USB 3.x Drive Data Integrity Check



![mano561_usb20_flash_drive_data_integrity_verification](./pics/mano561_usb20_flash_drive_data_integrity_verification.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



## SATA Stress Test




<div align="right">

[**Back to Top**](#test-guide)

</div>



#### SATA Drive Writing Test


![mano561_sata_drive_write_test_using_zero](./pics/mano561_sata_drive_write_test_using_zero.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_sata_drive_write_test_using_urandom](./pics/mano561_sata_drive_write_test_using_urandom.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



#### SATA Drive Reading Test



![mano561_sata_drive_reading_test_with_zero](./pics/mano561_sata_drive_reading_test_with_zero.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_sata_drive_reading_test_with_urandom](./pics/mano561_sata_drive_reading_test_with_urandom.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


#### SATA Drive Data Integrity Check



![mano561_sata_drive_data_integrity_verification](./pics/mano561_sata_drive_data_integrity_verification.png)



<div align="right">

[**Back to Top**](#test-guide)

</div>



## Ethernet Stress Test



<div align="right">

[**Back to Top**](#test-guide)

</div>


Use `iperf3` to test network throughput. In this example, the `MANO561` operates as the client and a Linux test machine operates as the server.


#### LAN0


![mano561_cn9_throughput_test_on_server_side](./pics/mano561_cn9_throughput_test_on_server_side.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_cn9_throughput_test_on_client_side](./pics/mano561_cn9_throughput_test_on_client_side.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


#### LAN1


![mano561_cn12_throughput_test_on_server_side](./pics/mano561_cn12_throughput_test_on_server_side.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_cn12_throughput_test_on_client_side](./pics/mano561_cn12_throughput_test_on_client_side.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>




## Thermal Stress Test



<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_thermal_stress_test_demo](./pics/mano561_thermal_stress_test_demo.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



```text

# ./thermal_stress -n 24 -d 72000 -i 1 -o thermal_stress_test_20h24u.csv

```

Analyze the data in `thermal_stress_test_20h24u.csv` using Microsoft Excel: 


![mano561_thermal_stress_test_cpu_results](./pics/mano561_thermal_stress_test_cpu_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


![mano561_thermal_stress_test_mos_results](./pics/mano561_thermal_stress_test_mos_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



![mano561_thermal_stress_test_system_results](./pics/mano561_thermal_stress_test_system_results.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


# Real-time Latency Test



<div align="right">

[**Back to Top**](#test-guide)

</div>


## Idle


![mano561_latency_test_idle](./pics/mano561_latency_test_idle.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


## Under USB Drive Stress Test



![mano561_latency_test_under_usb_flashdrive_stress_test](./pics/mano561_latency_test_under_usb_flashdrive_stress_test.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



## Under Memory Stress Test



![mano561_latency_test_under_memory_stress_test](./pics/mano561_latency_test_under_memory_stress_test.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>




## Under Ethernet Stress Test



![mano561_latency_test_under_ethernet_stress_test](./pics/mano561_latency_test_under_ethernet_stress_test.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>


## Under CPU Stress Test 



![mano561_latency_test_under_cpu_stress_test](./pics/mano561_latency_test_under_cpu_stress_test.png)


<div align="right">

[**Back to Top**](#test-guide)

</div>



[**Back to MANO561 Project**](../README.md)

---