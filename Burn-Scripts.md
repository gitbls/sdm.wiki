Burn scripts enable you to do updates that are specific to a single system as you burn the media for it.

## Overview

There are cases where it is desirable to do per-system customization on the SD Card or burn image after it has been burned. Examples include:

* Copy additional files onto the SD Card
* Configuration files customized for a specific system
* Apps installed for a specific system

If the only differences between your "standard" image and per-device customizations are relatively modest (from your perspective), you can use Burn Scripts to implement these customizations on the burn output device or file.

In the first case (copying additional files), your script will need access to both the host system and the SD Card. `--b1script` should be used for this. The execution environment for `--b1script` is the same as *Phase 0* (see https://github.com/gitbls/sdm/wiki/Custom-Phase-Script), and should follow the guidelines for a Custom Phase Script Phase 0.

In the second and third cases, your script wants to do things in the context of the newly-created system. sdm will nspawn into the SD Card, so your script should follow the guidelines for a Custom Phase Script Phase 1.

The argument to both switches is a /complete/path/to/script.

If you want to do any logging in your Burn Scripts, execute the command `source /mnt/sdm/usr/local/sdm/sdm-cparse` (for `--b1script`) or `source /usr/local/sdm/sdm-cparse` (for `--b2script`) at the top of your script. You can then use `logtoboth "string to log"` to write additional log entries onto the SD Card.

The `--b2script` script will be copied to /etc/sdm/assets on the SD Card/image before the nspawn, and is not deleted.

## What are Burn Scripts good for?

Burn Scripts can be used to further customize an SD Card for a specific host when it's burned. For instance:

* If you want to copy specific files onto an SD Card for a specific host, use `--b1script`
* If you want to install packages for a specific host onto its SD Card, use `--b2script`

## Command-Line customization switches that can be used with --burn

These switches can be used with `--burn`. When used this way, they affect only the output SSD/SD Card, and not the IMG file.

* `--apip`
* `--apssid`
* `--b1script`
* `--b2script`
* `--bootscripts`
* `--dhcpcd`
* `--exports`
* `--keymap`
* `--locale`
* `--noreboot`
* `--rebootwait`
* `--password-pi`
* `--password-user`
* `--password-root`
* `--rclocal`
* `--reboot`
* `--sysctl`
* `--timezone`
* `--wifi-country`
* `--wpa`
