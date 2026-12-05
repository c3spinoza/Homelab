# Carlos' Homelab

An overview of my home server and NAS.

## Hardware

| Component | Details | Qty | Price |
|-----------|---------|:---:|------:|
| Motherboard | Supermicro X11SSV-Q | 1 | $62.29 |
| CPU | Intel Core i7-7700 | 1 | Salvaged |
| Memory | 16GB DDR4 SODIMM @ 2133MHz | 1 | Salvaged |
| Power Supply | 300W 80+ Gold | 1 | Salvaged |
| Boot/Containers | 256GB NVMe SSD | 1 | Salvaged |
| Storage | 1TB WD Blue HDD (RWD10EARZ; Recertified)| 2 | $87.08 |
| CPU Cooler | OEM Dell Stock Cooler | 1 | Salvaged |
| Wi-Fi | Fenvi AX1800 USB 3.0 Wi-Fi dongle | 1 | $12.15 |

Most of the components were salvaged from discarded PCs that my University was throwing away. The Wi-Fi adapter and motherboard were purchased separately.

I specifically chose these two drives since they are CMR hard drives, making them ideal for raid configurations. SMR drives can slow down significantly during rebuilds.

## Software

- **OS:** Debian 13
- **Management:** Cockpit
- **Remote access:** Tailscale

## Networking

The server currently connects to the internet over Wi-Fi only. The motherboard has Ethernet, but the university has disabled wired ports across the dorms. PCIe Wi-Fi cards were not compatible with this board, so a USB Wi-Fi adapter is used instead.

The server is on a university network, so Tailscale is used to keep it private and inaccessible to other users on the network.

## Accessories

Not part of the PC, but associated with the build:

- Amazon Basics replacement power cord, 3-prong, 18 AWG, 125V, 10 ft ($6.99)
- SATA III cable, 0.5m, 4-pack ($6.19, AliExpress)
