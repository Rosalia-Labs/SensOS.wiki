The cloned github repo will be lacking certain elements that cannot be stored on github. In particular, you can optionally add ssh keys for passwordless access to the client, and you can add the [BirdNET model](https://zenodo.org/records/15050749), which is required to run [BirdNET](https://github.com/birdnet-team/BirdNET-Analyzer) on the device.

* The current version of SensOS uses [BirdNET_v2.4_tflite.zip](https://zenodo.org/records/15050749/files/BirdNET_v2.4_tflite.zip?download=1). The after unzipping the tflite archive, place the `BirdNET_v2.4_tflite` directory in `SensOS/client/sensos/stage-base/00-sensos/files/docker/birdnet/model/`.
* [Ssh](https://www.openssh.com/) [public keys](https://www.ssh.com/academy/ssh/public-key-authentication) placed in `SensOS/client/sensos/stage-base/00-sensos/files/keys/authorized_keys` will be copied into the `sensos-admin` user's ssh folder allowing you to use ssh without a password if you hold the corresponding private key.
* You can pre-seed the boot image with the server API password chosen when configuring the server. Place the password in `SensOS/client/sensos/stage-base/00-sensos/files/keys/api_password` and it will be available to the configuration utilities installed on the device. Otherwise, you will have to enter the password in the console during configuration.
* These actions must take place before calling `create-boot-image.sh`.

Once you have prepared the repo, the client boot image is prepared with the following steps:

1. [SensOS/client/bin/generate-config.sh](Generate-Config)
1. [SensOS/client/bin/create-boot-image.sh](Create-Boot-Image)
1. [SensOS/client/bin/burn-boot-image.sh](Burn-Boot-Image)

**Note:** There is a bug in recent versions of pi-gen that breaks docker-based builds. You can manually configure and build according to pi-gen's documentation as a workaround. Or you can add `bmap-tools` to the list of packages installed in the docker image before calling `build-docker.sh` in the pi-gen directory. The file to edit is `SensOS/client/pi-gen/Dockerfile`. Since this is a sub-module of the SensOS repo, it is not patched by default. If this bugs you as much as it bugs me, please let your feelings be known [here](https://github.com/RPi-Distro/pi-gen/issues/855).

