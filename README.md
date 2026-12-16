# Linux Mint Unattended Installer

This project automates the installation and initial configuration of Linux Mint by building a customised, bootable installation ISO.

The project currently targets Linux Mint 22. Compatibility with later Linux Mint releases has not yet been established.

## What does it produce?

The project produces a bootable ISO image based on the standard Linux Mint installation media.

The ISO adds an unattended installation process and three installation profiles to the normal Linux Mint boot menu.

The resulting installation is configured automatically, including partitioning, locale, user creation, package sources and initial system configuration. Further configuration is performed after the first reboot.

## Installation profiles

The ISO provides three installation profiles. All three perform the same initial unattended installation; they differ in the additional configuration applied afterwards.

### Unattended Installer

Installs the minimal base system, including the common configuration steps. No additional Ansible playbook is run. The result is intended to be a minimal system accessible over SSH.

### Unattended Installer (VM base)

Performs the common installation steps, then runs the [vmware-host.yml](https://github.com/AntonioCarlini/ansible/blob/master/vmware-host.yml) Ansible playbook to configure the system as a VMware host.

### Unattended Installer (Workstation)

Performs the common installation steps, then runs the [work-station.yml](https://github.com/AntonioCarlini/ansible/blob/master/work-station.yml) Ansible playbook to configure the system as a workstation.

## Usage

Note: this is still a WIP so the instructions may be out of date!

This is how to build an unattended install based on [Linux Mint 22](https://www.linuxmint.com/edition.php?id=292) from scratch.

- Clone the repository and cd to the repository root.

        git clone https://github.com/AntonioCarlini/linux-mint-unattended-installer/ uai
        cd uai
     
     
- If necessary adjust any options in the [configuration file](https://github.com/AntonioCarlini/linux-mint-unattended-installer/blob/master/config.cfg)

- Invoke the [prepare script](https://github.com/AntonioCarlini/linux-mint-unattended-installer/blob/master/prepare-uai-area.sh):

        ./prepare-uai-area.sh

- Invoke the script to build the required ISO file. Note that it is currently necessary to `cd` to the `env` directory first:

        ./build-unattended-iso.sh

The result will be built as: `/tmp/mint-unattended.iso`.

## Notes

The initial menu contains a number of additional options in addition to those normally present in a Linux Mint ISO: 

- [Unattended Installer](#unattended-installer)
- [Unattended Installer (VM base)](#unattended-installer-vm-base)
- [Unattended Installer (Workstation)](#unattended-installer-workstation)

Each of these options is identical but passes a different value for the SYSTEM_CLASS environment variable through the command line. This value appears in the environment of the systemd process (pid 1) during the Live boot that installs the operating system on the HDD or SSD.

## Mandatory steps

The following steps are always carried out:

- Language is set to English.
- Country is set to UK.
- Keyboard is set to gb.
- The disk is partitioned for `/boot` `/` and `/home`.
- The `en_GB` locale is enabled and the `it_IT` and `jp_JP` locales are added as supported locales.
- The timezone is set to `Europe/Londo`n.
- An appropriate user is created.
- apt sources are prepared.
- apt is updated.
- openssh-server is installed.
- The post-reboot unattended-install service is configured in systemd.
- When the unattended-install service runs it installs the pre-requisites for ansible and then deletes itself.
