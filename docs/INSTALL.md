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

- `nfsrdma-kmod-0.3.2026122000.tar.gz`: module source.
- `nfsrdma-kmod-port-0.3.2026122000.tar.gz`: port recipe and distinfo.

```sh
cd /path/to/downloads
tar -xzf nfsrdma-kmod-port-0.3.2026122000.tar.gz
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

An RDMA connection reports nothing when its client loses power. Nothing is
being sent, so nothing fails, and the server would keep the connection's
queue pair and buffers until nfsd stops.

The server therefore probes connections that go silent. Every 60 seconds
it looks at each connection and, if nothing arrived on it since the
previous look, sends it a zero-length RDMA Write. The client's adapter
acknowledges the probe by itself; the client's NFS code does not see it and
no receive buffer or credit is used. If no acknowledgement arrives within
the retry time that the connection manager negotiated, the server closes
the connection and releases its resources.

A client that disappears is therefore reclaimed within about two intervals
and one retry time. The retry time is the path's acknowledgement timeout
multiplied by the client's requested retry count plus one, for the first
transmission. A healthy client stays connected however long it is idle. Busy
connections are not probed.

With a Linux client on 100 Gb/s InfiniBand the retry time measured 29 to 30
seconds: that client asks for a retry count of 6, and the path's
acknowledgement timeout was about 4.2 seconds. With the default interval the
server reclaimed a lost client 91 to 150 seconds after the loss.

With the same client on RoCEv2 over 40 Gb/s Ethernet the retry time measured
12 to 13 seconds, and the server reclaimed a lost client 77 to 130 seconds
after the loss. The acknowledgement timeout comes from the client's
connection request, so the bound differs between fabrics and clients.

What is reclaimed is the connection: its queue pair, completion queues,
registered buffers and CM identifier. The NFS server can keep the small krpc
transport object of a closed connection for as long as an NFSv4.1 session
refers to it, as it does for a TCP connection. That ends when the client
returns or its NFSv4 state expires.

A connection also holds up to 16 buffers for RDMA Reads, 1,052,672 bytes
each. When the connection closes, they go back to a cache that all
connections share. The cache keeps at most 256 buffers and frees them under
memory pressure and when the module unloads. In `vmstat -m`, the `nfsrdma`
memory of a server without RDMA connections is therefore a whole number of
such buffers, not zero.

To change the interval:

```sh
sysctl vfs.nfsd.rdma_keepalive=60
```

The range is 0–3600 seconds, and 0 turns the probes off. A new value applies
to all connections after the pass that is already scheduled, so a shorter
interval can take one old interval to show. To set it when the module loads,
add `vfs.nfsd.rdma_keepalive="60"` to `/boot/loader.conf`.

The probe shows that the client's adapter still holds its end of the
connection. It does not show that the client's operating system is
responsive. If the path to a healthy client is down for longer than the
retry time while a probe is outstanding, the server closes the connection
and the client connects again when it next uses the mount.

The client's queue pair must accept RDMA Writes. Every NFS client needs
that to receive a reply larger than the inline limit, and the connection
manager enables it. For a client that refuses them, set the interval to 0.

The kernel log reports a connection closed this way, with the completion
status of the probe. Status 12 is retry exhaustion. The message is
rate-limited.

```
nfsrdma: keepalive probe failed (12), closing
```

## Build without ports

From the repository root:

```sh
cd src
make SRCTOP=/usr/src SYSDIR=/usr/src/sys
```

For a custom kernel, also set `KERNBUILDDIR`. This builds without installing.
