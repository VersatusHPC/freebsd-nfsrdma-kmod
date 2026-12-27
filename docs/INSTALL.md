# Build and install

Requires FreeBSD 16-CURRENT, a ports tree at `/usr/ports`, and kernel sources
at `/usr/src` that match the running kernel.

## Build the port

```sh
git clone --depth 1 \
    https://github.com/VersatusHPC/freebsd-nfsrdma-kmod.git
cd freebsd-nfsrdma-kmod/port
make SRC_BASE=/usr/src stage check-plist package
```

Install as root:

```sh
make SRC_BASE=/usr/src install
```

### Custom kernels

Set `KERNBUILDDIR` to your kernel's configured object directory:

```sh
make SRC_BASE=/usr/src \
    MAKE_ARGS="SRCTOP=/usr/src KERNBUILDDIR=/path/to/kernel/objects" \
    stage check-plist package
```

Use the same `MAKE_ARGS` when running `make install`. The option headers
must match the running kernel, including `INVARIANTS` and `WITNESS`.

### Offline installation

Download both archives from the
[releases page](https://github.com/VersatusHPC/freebsd-nfsrdma-kmod/releases)
and copy them to `/path/to/downloads` on the FreeBSD host:

- `nfsrdma-kmod-0.3.2026122700.tar.gz`: module source.
- `nfsrdma-kmod-port-0.3.2026122700.tar.gz`: port recipe and distinfo.

```sh
cd /path/to/downloads
tar -xzf nfsrdma-kmod-port-0.3.2026122700.tar.gz
cd nfsrdma-kmod
make DISTDIR=/path/to/downloads SRC_BASE=/usr/src stage check-plist package
```

Install as root:

```sh
make DISTDIR=/path/to/downloads SRC_BASE=/usr/src install
```

## Start the listener

Set up the RDMA interface and NFS exports first. The FreeBSD `nfsd` rc script
must support `nfs_server_rdma_enable` and `nfs_server_rdma_listen`.

For a link-local IPv6 client, include the server's receiving interface
in the host entry in `/etc/exports`, for example `fe80::1%mce0`.

Stop nfsd before loading or replacing the module. If an older copy is loaded,
unload it after nfsd stops. Run these commands as root:

```sh
service nfsd stop
kldload /boot/modules/nfsrdma.ko
sysrc nfs_server_rdma_enable=YES
sysrc nfs_server_rdma_listen=20049
service nfsd start
kldstat -m nfsrdma
sysctl vfs.nfsd.rdma_listen
```

The listener logs its port and address families at startup. Check the kernel
log if it fails to start.

The module refuses to unload while nfsd is running. To disable RDMA, stop
nfsd, set `nfs_server_rdma_enable=NO`, unload `nfsrdma`, and restart nfsd.

### Callback credits

The server allows up to eight outstanding callbacks per RDMA connection by
default. To change the limit for new connections:

```sh
sysctl vfs.nfsd.rdma_callback_credits=8
```

The range is 1–64. Existing connections keep their original limit, and the
server also respects the client's credit grant. Larger limits reserve more
receive buffers per connection. A connection is refused if the device cannot
provide the callback reserve plus room for forward requests and reposts.

To set the limit when the module loads, add
`vfs.nfsd.rdma_callback_credits="8"` to `/boot/loader.conf`.

### Connection keepalive

A client that loses power sends no disconnect, and an idle RDMA connection
reports no error. The server therefore probes silent connections. Every 60
seconds it sends a zero-length RDMA Write on each connection that received
nothing since the previous check. It closes the connection if the client's
adapter does not acknowledge the probe.

An idle client with a working adapter stays connected. The server closes the
connection of a lost client within about two intervals plus the retry time
of its queue pair. With the default interval and a Linux client, that took
91 to 150 seconds on InfiniBand and 77 to 130 seconds on RoCEv2.

To change the interval:

```sh
sysctl vfs.nfsd.rdma_keepalive=60
```

The range is 0–3600 seconds, and 0 disables the probes. A new value applies
after the check that is already scheduled. To set it when the module loads,
add `vfs.nfsd.rdma_keepalive="60"` to `/boot/loader.conf`.

If the path to a healthy client stays down for longer than the retry time
during a probe, the server closes the connection. The client connects again
on its next request.

The kernel log reports a connection closed this way. The message is
rate-limited, and status 12 is retry exhaustion:

```
nfsrdma: keepalive probe failed (12), closing
```

A closed connection returns its RDMA Read buffers to a shared cache.
`vmstat -m` therefore shows `nfsrdma` memory on a server without RDMA
connections.

## Build without ports

From the repository root:

```sh
cd src
make SRCTOP=/usr/src SYSDIR=/usr/src/sys
```

For a custom kernel, also set `KERNBUILDDIR`. This builds without installing.
