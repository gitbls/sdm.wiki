sdm works fine on RasPiOS 2022-04-04 images (and presumably later). Key considerations for using sdm on these images:
* Add `--disable piwiz` and `--svc-disable userconfig` to the sdm command line if you have fully configured the image using sdm using:
  * `--user`, `--password-user`, `--L10n` (or equivalently `--keymap`, `--locale`, `--timezone`, and `--wifi-country`)
  * `--wpa` to configure WiFi if needed
  * Have NOT used `--poptions noupdate,noupgrade`. That is, the IMG is fully up-to-date.

You CAN use `--disable piwiz` on Lite, since it will only be processed by sdm if the RasPiOS LXDE desktop is present in the IMG.

If you are customizing a Lite IMG, be sure to use `--svc-disable userconfig` to the sdm command line, since a new user has already been created.
