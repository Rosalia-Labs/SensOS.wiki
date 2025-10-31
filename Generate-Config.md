The `generate-config.sh` script is a simple wrapper that writes the `SensOS/client/pi-gen/config` file used by pi-gen. You can create this file manually using any editor you like. The pi-gen documentation is [here](https://github.com/RPi-Distro/pi-gen#config). Here is the help message for `generate-config.sh`:

```
Usage: ./client/bin/generate-config.sh [options]

Options:
  --pi-gen-release <value>                   (default: SensOS reference)
  --pigen-docker-opts <value>                (default: -v <deploy specific path>:/sensos)
  --stage-list <value>                       (default: stage0 stage1 stage2)
  --img-name <value>                         (default: sensos)
  --timezone-default <value>                 (default: UTC)
  --keyboard-keymap <value>                  (default: us)
  --keyboard-layout <value>                  (default: English (US))
  --locale-default <value>                   (default: C.UTF-8)
  --first-user-name <value>                  (default: sensos)
  --first-user-pass <value>                  (default: sensos)
  --disable-first-boot-user-rename <0|1>     (default: 1)
  --wpa-country <value>                      (default: US)
  --deploy-compression <value>               (default: none)
  --enable-wifi-ap                           Enable AP (default: disabled)
  --image-size <value>                       (default: 8192 MB)
  --help                                     Display this help message
```

Most of these simply set defaults that are reasonable for users in the U.S. See the [pi-gen documentation](https://github.com/RPi-Distro/pi-gen#config) for more information.

* The `enable-wifi-ap` option is specific to SensOS. When enabled, the pi will create an access point as soon as it is booted. You can join this network by choosing the `sensosnet` ssid and using the password `sensossensos`. This is obviously not secure, so you will want to disable this network later with `sudo systemctl disable auto-hotspot.service`, which will take effect after a reboot. Once connected to this WiFi network, you can reach the client using secure shell: `ssh <first-user-name>@10.42.0.1` and typing `<first-user-pass>`, which both default to `sensos`.
* `disable-first-boot-user-rename` uses the values of `first-user-name` and `first-user-pass` when true. If you enable renaming, you must have a console and keyboard connected to the pi when it boots as you will be asked to enter these values. Note that it is possible to handle the pi first boot interaction using `ssh`. See the pi-gen documentation for more details.
* `image-size` sets the boot image file size. The default is large enough to hold the docker images if they will be stored in the image. You can increase this as needed. If you are running out of space on the build machine, you may want to decrease this number and enable compression of the image. 

After calling this script, you may wish to call [`Sensos/client/bin/create-boot-image.sh`](Create-Boot-Image).
