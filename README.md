# steamos-repair-device-custom
A customized version of the SteamOS repair/install script that let's you install and repair SteamOS to any storage media type and location

The SteamOS installer that ships with the installation media uses the script `repair_device.sh` to either re-image or
repair the SteamOS installation.

By default the `repair_device.sh` script requires the installation destination to be an NVME SSD. Specifically the
first NVME SSD device that Linux can enumerate, e.g. `/dev/nvme0n1`.

This is a modified version of the `repair_device.sh` script called `repair_device_custom.sh` that allows SteamOS
to be installed to any stroage device including non-NVME SSDs and external hard drives or USB media.

We can now do any of the following:
- Install SteamOS on a system with multiple NVME SSDs without wiping the first available NVME SSD
- Install SteamOS on any internal storage device
- Install SteamOS on any external storage device
- Create a portable SteamOS installation that you can use on multiple devices

Note that performance will vary depending on the storage media being used.

As we continue to use this tool and fix any issues encountered, I would like to extend the tool to also be able to repair
SteamOS installations that are part of a dual boot system.

# Installation

```bash
curl -fsSL -O https://github.com/NewMasterDai/steamos-repair-device-custom/releases/latest/download/repair_device_custom.sh
curl -fsSL -O https://github.com/NewMasterDai/steamos-repair-device-custom/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
chmod +x repair_device_custom.sh
./repair_device_custom.sh
```

[![Video Title](https://img.youtube.com/vi/gYEuHtcH2hk/0.jpg)](https://www.youtube.com/watch?v=gYEuHtcH2hk)
