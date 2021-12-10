# Booting cOS on raspberrypi

- Only `aarch64` is supported (rpi3 & rpi4).
- Both approaches require you to install luet. Grab the latest release from
https://github.com/mudler/luet/releases .
- An 8GB+ SD-Card is required

## From quay.io

Navigate to https://quay.io/repository/costoolkit/examples?tag=latest&tab=tags
and get the latest tag for the raspberry pi image, e.g. `quay.io/costoolkit/examples:rpi-0.7.9-9-g55eff5c9.img`.

```
$> sudo luet util unpack quay.io/costoolkit/examples:<tag acquired from quay>.img pi.img
$> sudo dd if=pi.img/build/cOS-example-<tag acquired from quay>.img of=/dev/sdX
bs=16M status=progress
```

## Build locally

```
$> git clone https://git@github.com/rancher-sandbox/cOS-toolkit
$> cd cOS-toolkit
$> sudo ./images/arm-img-builder.sh --model rpi64
$> sudo dd if=arm.img of=/dev/sdX bs=16M status=progress
```
