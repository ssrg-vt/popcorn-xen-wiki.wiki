Using ivshmem one can share some memory between the host and the guest (and thus between multiple guests) in a qemu-kvm environment.

Basic usage:
1. __(Host)__ You will need the `ivshmem-server` program. For that, install the debian package `qemu-utils`. It should come with the `qemu-kvm` package, otherwise if you are compiling qemu from source it is in `qemu/contrib/ivshmem-server`. To launch it in the foreground, in verbose mode:

```bash
./ivshmem-server -F -v
```

If you get an error, _address already in use_/_cannot bind_, try deleting the file `rm /tmp/ivshmem_socket`.


2. __(Host)__ Launch a guest using the additional following qemu parameters:
```bash
qemu-system-x86_64 -chardev socket,path=/tmp/ivshmem_socket,id=ivshmem -device ivshmem_doorbell,chardev=ivshmem
```
of course `qemu` can be substituted by `kvm` here if your computer and setup allows it.


### Links
* https://www.linux-kvm.org/images/e/e8/0.11.Nahanni-CamMacdonell.pdf
* https://github.com/henning-schild/ivshmem-guest-code
* Qemu source code: [qemu/contrib/ivshmem-server](https://github.com/qemu/qemu/tree/master/contrib/ivshmem-server)
* Qemu source code: [qemu/contrib/ivshmem-client](https://github.com/qemu/qemu/tree/master/contrib/ivshmem-client)
* Qemu source code: [qemu/docs/specs/ivshmem-spec.txt](https://github.com/qemu/qemu/blob/master/docs/specs/ivshmem-spec.txt)