# Stock Firmware Edgerouter X or X-SFP Install

Difficulty Level: Easy

Time Required: Give yourself plenty of time to read this document and follow the steps. (10-30 minutes) depending on download times.

These instructions work for both the X and X-SFP versions running the version 2.x firmware.

## Download All Needed Files

- Download the reduced size initramfs-factory version 21.02 image. Choose the X or X-SFP based on your router model.
  https://github.com/cyounkins/edgerouter-factory/

- Download the latest **sysupgrade** firmware (not the factory image) on openwrt Edgerouter wiki (ERX or ERX-SFP according to your router model)  
  https://openwrt.org/toh/ubiquiti/edgerouter_x_er-x_ka#supported_versions

- Download the migration scripts (they are the same for both the ERX and ERX-SFP)
  https://github.com/darkxst/erx-migration

## Install Openwrt v21.02

Migrating to Openwrt requires a two step approach. First, you need to install version 21.02. Secondly you will upgrade to the latest version.

1 - Copy and install the reduced size factory image to the `/tmp` directory on the router. (choose the erx or erx-sfp based on your router model)

connect to port `eth0`
give your system IP 192.168.1.2

```sh
scp openwrt-ramips-mt7621-ubnt_edgerouter-x-sfp-initramfs-factory.tar ubnt@192.168.1.1:/tmp/
```

stock password is `ubnt`

Run the following command

Login to ssh

```sh
ssh ubnt@192.168.1.1
```

```sh
add system image /tmp/openwrt-ramips-mt7621-ubnt_edgerouter-x-sfp-initramfs-factory.tar
```

Should see this output

```
Checking upgrade image...Done
Preparing to upgrade...Done
Copying upgrade image.../usr/bin/ubnt-upgrade: line 509: [: too many arguments
Done
Removing old image...Done
Checking upgrade image...Done
Copying config data...Done
Finishing upgrade...Done
Upgrade completed
```

This happens very quickly. You are now on version 21.02 (minimal image)

Reboot your router by issuing the following command: (dont just pull the plug)

```sh
/sbin/reboot
```

## Migrate to the latest version of Openwrt run Installation Scripts

Switch your network cable from `eth0` to `eth1` and login to the router to accept the host.

```sh
ssh root@192.168.1.1
```

Accept the authenticity of the host key.
Log back out of the router.

### Uploading the image and scripts

Scp will not work here as there is no functioning sftp server on this reduced image.

Use the following commands instead. The first command renames the image sysupgrade.img as the script will look for that file explicitely in /tmp during install.

Alternately you can omit uploading the image to /tmp and the script will go out and download the latest. I prefer to do it manually.

Not a bad idea to verify the sha256 hash before and after upload

```sh
sha256sum openwrt-24.10.4-ramips-mt7621-ubnt_edgerouter-x-sfp-squashfs-sysupgrade.bin
```

### Upload the image.

Note: 24.10.x is the latest at time of this writing.

```sh
cat openwrt-24.10.4-ramips-mt7621-ubnt_edgerouter-x-sfp-squashfs-sysupgrade.bin | ssh root@192.168.1.1 "cat > /tmp/sysupgrade.img"

```

### Copy the scripts

```sh
ssh root@192.168.1.1 "cat > /tmp/ubnt_erx_migrate.sh" < ubnt_erx_migrate.sh
```

```sh
ssh root@192.168.1.1 "cat > /tmp/ubnt_erx_stage2.sh" < ubnt_erx_stage2.sh
```

Login to router with ssh and make the /tmp/unbt scripts executable

```sh
cd /tmp && chmod +x ubnt*
```

Verify the folder has the sysupgrade.img file and compare it to the hash you did earlier. It should match 100%. If not then re-upload the file and check again.

```sh
sha256sum sysupgrade.img
```

### Run the installation script

Only run the one script, it will call the second (stage2) script itself.

```sh
./ubnt_erx_migrate.sh
```

The device will upgrade to the latest and reboot. This may take a few minutes.

```sh
ssh root@192.168.1.1.
```

Openwrt should give you a DHCP address. If not just set one manually at 192.168.1.2. If you set a static IP of 192.168.1.2 you can change your interface back to DHCP while the router reboots.

You now have Openwrt 24.10.x on an Edgerouter X or X SFP.

Login to the Luci web interface at https://192.168.1.1

Upgrade to later versions of Openwrt (i.e. 25.x) the way you normally would.
