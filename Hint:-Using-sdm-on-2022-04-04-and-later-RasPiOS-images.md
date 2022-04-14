sdm works fine on RasPiOS 2022-04-04 images (and presumably later). Key considerations for using sdm on these images:
* Add `--disable piwiz` and `--svcdisable userconfig` to the sdm command line if you have fully configured the image using sdm using:
  * `--user`, `--password-user`, `--L10n` (or equivalently `--keymap`, `--locale`, `--timezone`, and `--wifi-country`)
  * `--wpa` to configure WiFi if needed
  * Have NOT used `--poptions noupdate,noupgrade`. That is, the IMG is fully up-to-date.

You CAN use `--disable piwiz` on Lite, since it will only be processed by sdm if the RasPiOS LXDE desktop is present in the IMG.

The only semi-issue that I've identified is that using `--password-same` sets the password for the _pi_ user, which may not be desired. If it's not desired, you can fix it by removing the password. Open an issue in this github if you aren't sure how to do this.