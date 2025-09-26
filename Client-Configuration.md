Clients are configured by running:

1. ./client/bin/generate-config.sh
1. ./client/bin/create-boot-image.sh
1. ./client/bin/burn-boot-image.sh

The cloned github repo will be lacking certain elements that cannot be stored on github. In particular, you can optionally add ssh keys for passwordless access to the client, and you can add the [BirdNET model](https://zenodo.org/records/15050749), which is required to run BirdNET](https://github.com/birdnet-team/BirdNET-Analyzer) on the device. The current version of SensOS uses [BirdNET_v2.4_tflite.zip](https://zenodo.org/records/15050749/files/BirdNET_v2.4_tflite.zip?download=1).

