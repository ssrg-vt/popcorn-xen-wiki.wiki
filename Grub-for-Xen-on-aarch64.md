Here we compile a new version of Grub to work with Xen on arm64. Note that this is native compiling so you need to have an aarch64 machine (or to emulate one). For cross-compilation, it was not tested but have a look [here](https://wiki.linaro.org/LEG/Engineering/Grub2/Xen_booting_on_Foundation_FVP_model_by_GRUB#Reference:_Cross-compiling_GRUB2.2FXEN.2FDOM0_Linux_kernel).

## Debian packages needed
```
sudo apt-get install autoconf bison flex
```

We need a special version of grub, get it there:
```
git clone https://github.com/olivierpierre/grub-xen-aarch64.git
cd grub-xen-aarch64
git branch # You should be on "popcorn-xen-branch"
```

## Compiling and Installing
```
./autogen.sh
./configure --with-platform=efi
make
sudo make install
sudo mount /dev/your_boot_partition /mnt
sudo grub-install --efi-directory=/mnt/EFI
sudo update-grub
```