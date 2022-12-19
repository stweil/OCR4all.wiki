Welcome to the OCR4all wiki!

# How to run OCR4all with podman on macOS

OCR4all can be run with Docker on macOS. Then most of the instructions for Linux apply for macOS, too.
But instead of Docker, the free and Open Source alternative podman also works fine.
Only minor differences between Docker and podman have to be taken into account.
podman uses a virtual machine which runs a small
[Fedora CoreOS](https://getfedora.org/en/coreos?stream=testing)
Linux image to execute Docker images.

macOS on Apple x86_64 hardware can directly execute the existing Docker image for OCR4all.

macOS on Apple M1 (aarch64) hardware cannot directly execute the existing Docker image
for OCR4all because that image contains binaries which were compiled for x86_64,
but it is possible to use QEMU user mode emulation to run it nevertheless.

## Installation of podman

An easy way to install podman is using [Homebrew](https://brew.sh/).
Installation of Homebrew is easy. Just follow the instructions on their website.

As soon as Homebrew was installed, it can be used to install podman. Run this command from the command line:

```
brew install podman
```

Then create and start the virtual machine:

```
# Create virtual machine with the required mounts.
podman machine init -v $PWD/data:/var/ocr4all/data -v $PWD/models:/var/ocr4all/models/custom podman-machine-ocr4all
podman machine start podman-machine-ocr4all
podman system connection default podman-machine-ocr4all
```

For M1, the emulation which allows running x86_64 code must be installed inside of the virtual machine:

```
# Connect to the virtual machine.
podman machine ssh --username root podman-machine-ocr4all
```

Install the QEMU usermode emulation inside of the virtual machine:

```
# Install required package.
rpm-ostree install qemu-user-static
# Reboot the virtual machine.
systemctl reboot
```

## Prepare OCR4all

This is identical to Linux.

## Run OCR4all

Start OCR4all with podman:

```
podman run -p 1476:8080 \         
    -u `id -u root`:`id -g $USER` \
    -v $PWD/data:/var/ocr4all/data
    -v $PWD/models:/var/ocr4all/models/custom \
    --name ocr4all \
    -it uniwuezpd/ocr4all
```
