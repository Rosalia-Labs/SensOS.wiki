The script `SensOS/client/bin/create-boot-image.sh` constructs the boot image for later writing to boot media, such as an SD card. It handles several tasks specific to SensOS and then calls `build-docker.sh` in `SensOS/client/pi-gen/`. The resulting image will be saved in `Sensos/client/pi-gen/deploy`. Here is the help message:

```
Usage: ./client/bin/create-boot-image.sh [OPTIONS]

Options:
  --remove-existing              Delete previously created boot images in the deploy directory
  --build-docker-images          Build and store docker images for offline use
  --continue                     Continue from a previously interrupted build
  -h, --help                     Show this help message and exit
```

* The `remove-existing` option deletes anything found in `SensOS/client/pi-gen/deploy`.
* `build-docker-images` will create tar files containing the docker images required for onboard data processing. These will be saved to the boot image and restored when docker is configured on the device. This allows devices to be setup without any internet connection.
* The `continue` option just passes this to `build-docker.sh` in `pi-gen`. If your build fails part way, this will speed things up.

After calling this script, you may wish to call [`SensOS/client/bin/burn-boot-image.sh`](Burn-Boot-Image).
