Note that Xen will not work with this setup:
- It needs a compatible bootloader (i.e. a very recent verison of gub)
  - This can be solved by compiling grub from source for aarch64. [Here](https://github.com/ssrg-vt/popcorn-xen-wiki/wiki/Grub-for-Xen-on-aarch64) is a little guide.
- It also need support by qemu for GIC (arm Generic Interrupt Controller) version 3. Currently, qemu emulates GICv2 (not compatible with Xen aarch64) and only supports GICv3 when running on an arm64 host.

This was done with a host Ubuntu 14.04 x86_64. Some info described here is taken from there: https://wiki.ubuntu.com/ARM64/QEMU. Note that there is a super-automated script that does basically the same thing as what is described here, you can get it there: https://github.com/olivierpierre/qemu-arch64

## Debian packages needed
```
sudo apt-get update && sudo apt-get install -y git build-essential python pkg-config zlib1g-dev libglib2.0-dev libpixman-1-dev libfdt-dev
```

## Downloading and compiling Qemu

There is a dedicated version of qemu:
```
git clone https://github.com/open-estuary/qemu.git
cd qemu
./configure --target-list="aarch64-softmmu"
make
sudo make install
```

From now you have access from the command line to the command qemu-system-aarch64.

## Setting up the emulated system image

First we create a directory in which we are going to work, for example:
```
mkdir ~/qemu-arm && cd ~/qemu-arm
```

We create two flash volumes for the UEFI boot system we are going to use. We first have to get the EFI image for qemu here:
```
wget https://github.com/olivierpierre/qemu-arch64/blob/master/resources/QEMU_EFI.fd
dd if=/dev/zero of=flash0.img bs=1M count=64
dd if=QEMU_EFI.fd of=flash0.img conv=notrunc
dd if=/dev/zero of=flash1.img bs=1M count=64 
```

Next we download the cloud image of ubuntu:
```
wget http://cloud-images.ubuntu.com/vivid/current/vivid-server-cloudimg-arm64-uefi1.img 
```

And create a configuration file for the VM, as we did in the guide concerning Xen inside KVM:
```
cat > my-user-data <<EOF
#cloud-config
password: $PASS
chpasswd: { expire: False }
ssh_pwauth: True
EOF
cloud-localds my-seed.img my-user-data 
```

## Running the VM

Use this command:
```
sudo qemu-system-aarch64 -m 2048 -cpu cortex-a57 -M virt -nographic -pflash flash0.img -pflash flash1.img -drive if=none,file=vivid-server-cloudimg-arm64-uefi1.img,id=hd0 -device virtio-blk-device,drive=hd0 -drive if=none,file=my-seed.img,id=hd1 -device virtio-blk-device,drive=hd1 -netdev type=tap,id=net0 -device virtio-net-device,netdev=net0
```
And that's it. Login with the id `ubuntu` and password `passw0rd`. The first boot will be very long because of the slow emulation and some initialization steps (like ssh key generation). Subsequent boots will not be extremely fast neither because of emulation.