# KeenKit
### Multifunctional script that simplifies interaction with a router based on KeeneticOS

<img width="738" height="614" alt="image" src="https://github.com/user-attachments/assets/bab0c71c-386c-4124-a2f9-2e7a7d5b0d3a" />



# Installation
1. Connect to the router via `SSH` by installing [Entware](https://keen-prt.github.io/wiki/helpful/entware) to the router.

2. Install the script
```
opkg update && opkg install curl && curl -L -s "https://raw.githubusercontent.com/emre1393/keenkit_english/main/install.sh" > /tmp/install.sh && sh /tmp/install.sh
```
Run via:
`keenkit` or `/opt/keenkit.sh`

#  Command Descriptions
- ## **Update Firmware**
    - Searches for a .bin file on the internal/external storage and installs it to the Firmware partitions.
- ## **Backup Partitions**
    - Backs up selected partition(s) to the chosen storage.
- ## **Backup Entware**
    - Creates a full backup of the storage from which the script is run. It can be used as an installation backup for [new installations](https://keen-prt.github.io/wiki/helpful/entware).
    - https://bin.entware.net/aarch64-k3.10/installer/EN_aarch64-installer.tar.gz
    - https://bin.entware.net/mipssf-k3.4/installer/EN_mips-installer.tar.gz
    - https://bin.entware.net/mipselsf-k3.4/installer/EN_mipsel-installer.tar.gz
- ## **Replace Partition**
    - Replaces the system partition with a user-selected partition.
- ## **OTA Update**
    - Online firmware update/downgrade.
- ## **Replace Service Data**
    - Creates a new U-Config with modified service data and overwrites the current one.
