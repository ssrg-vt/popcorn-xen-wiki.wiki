Using ivshmem one can share some memory between the host and the guest (and thus between multiple guests) in a qemu-kvm environment.

Basic usage:
1. __(Host)__ You will need the `ivshmem-server` program. For that, install the debian package `qemu-utils`. It should come with the `qemu-kvm` package, otherwise if you are compiling qemu from source it is in `qemu/contrib/ivshmem-server`. To launch it in the foreground, in verbose mode:

```bash
./ivshmem-server -F -v
```

If you get an error, _address already in use_/_cannot bind_, try deleting the file `rm /tmp/ivshmem_socket`.

This will create a shared memory posix object named `ivshmem`, it can be accessed in `/dev/shm/ivshmem`. It also creates a socket for sending and receiving interrupts to/from the guests (to arbitrate communications implemented on top of the shared memory) accessible from the host through the file `/tmp/ivshmem_socket`.

Using some command line parameters of the server you can customize the size of the shared memory region, the name of the shared memory object/socket, run in the background, etc. Use `ivshmem-server -h` to check out the options.

2. __(Host)__ Launch a guest using the additional following qemu parameters:
```bash
qemu-system-x86_64 <your regular options> -chardev socket,path=/tmp/ivshmem_socket,id=ivshmem -device ivshmem_doorbell,chardev=ivshmem
```
Of course `qemu` can be substituted by `kvm` here if your computer and setup allows it. The server running in the foreground should output a few lines.

3. __(Guest)__ In the booted guest, clone this repository:
```bash
git clone https://github.com/henning-schild/ivshmem-guest-code.git
```

4. __(Guest)__ Compile the kernel module in `kernel_module/uio` and insert it:
```bash
modprobe uio
insmod uio_ivshmem.o
```

This should create a character device file in `/dev/uio0`.

5. Going further:
Me speculating:
* Mapping the shared memory in the host: I guess it should be done through `/dev/shm/ivshmem` (or any name you gave to the server through the `-M` parameter at launch time)
* Sending interrupts from the host: study the code of `ivshmem_client` (present in qemu sources, in `contrib/ivshmem-client`
* Mapping the memory and receiving interrupts in the guest: study the examples in the `uio` folder of the git repository `ivshmem-guest-code`.

### Links
* https://www.linux-kvm.org/images/e/e8/0.11.Nahanni-CamMacdonell.pdf
* https://github.com/henning-schild/ivshmem-guest-code
* Qemu source code: [qemu/contrib/ivshmem-server](https://github.com/qemu/qemu/tree/master/contrib/ivshmem-server)
* Qemu source code: [qemu/contrib/ivshmem-client](https://github.com/qemu/qemu/tree/master/contrib/ivshmem-client)
* Qemu source code: [qemu/docs/specs/ivshmem-spec.txt](https://github.com/qemu/qemu/blob/master/docs/specs/ivshmem-spec.txt)