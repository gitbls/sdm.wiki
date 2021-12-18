As mentioned [here](https://github.com/gitbls/sdm/discussions/10), it's not possible to systemd-nspawn into a 64-bit image from a 32-bit system.

Here's how to build a customized 64-bit Bullseye image if all you have today is a 32-bit RasPiOS:

* Blast 64-bit Bullseye onto an SSD/SD Card (without using sdm) and boot it. Lite is smaller and faster, and you'll probably never use this again after you're bootstrapped onto your customized 64-bit system.
* Install sdm onto this 64-bit Bullseye. `sudo curl -L https://raw.githubusercontent.com/gitbls/sdm/master/EZsdmInstaller | bash`
* Use sdm on 64-bit Bullseye to build your customized 64-bit Bullseye image, blast to SSD/SD Card, and boot
* That's it! You're now ready to customize Bullseye AND Buster images (both 32-bit and 64-bit)
