# Changes

## 0.3.2026122700

- Fix export checks for IPv6 link-local clients. As with TCP, include
  the server's receiving interface in the host entry in `/etc/exports`,
  for example `fe80::1%mce0`.

## 0.3.2026122500

- Shorten the source comments added in the previous release.
- Module code is unchanged from 0.3.2026122000.

## 0.3.2026122000

- Probe silent connections and close the ones whose client is gone.
- Add `vfs.nfsd.rdma_keepalive`, the probe interval in seconds. The default
  is 60, and 0 disables the probes.
- Hold a transport reference for each connection until its disconnect upcall
  returns.

## 0.3.2026111101

- Use GNU gzip to produce matching release archives on zlib and zlib-ng systems.
- Module code is unchanged from 0.3.2026111100.

## 0.3.2026111100

- Synchronize reused SEND buffers before submitting them to the device.
- Queue connection teardown before publishing the closed state.
- Reserve a receive slot for queue draining.
- Respect the peer's negotiated RDMA Read depths.
- Declare direct dependencies on NFS and XDR modules.

## 0.3.2026110300

- Preserve the complete request prefix when it spans multiple mbufs, avoiding
  truncated requests and leaked mbufs.

## 0.3.2026110201

- Restore XDR padding after reduced WRITE data.
- Keep mbuf storage and packet lengths consistent with the restored padding.

## 0.3.2026110200

- Reserve send-queue space before posting large replies.
- Wait for reply cleanup when the queue is full, avoiding failed posts and reconnects.

## 0.3.2026110101

- Add `vfs.nfsd.rdma_callback_credits`, defaulting to eight.
- Apply the callback limit to new connections and size their receive reserve.

## 0.3.2026110100

- Reserve receives for callback replies and overlapping reposts.
- Limit callback calls to the peer grant and the local receive reserve.
- Keep the connection open while callback replies make progress.

## 0.3.2026103001

- Retry inline replies when the send pool is full.
- Close the connection if an RDMA error reply cannot obtain a send buffer.

## 0.3.2026103000

- Add a two-digit daily sequence to release versions. Server code is unchanged.

## 0.3.20261030

- Prepare reply allocations before taking the connection mutex.
- Allow RPC framing beyond a 1 MiB READ payload.
- Reuse whole-reply buffers through the existing buffer cache.
- Free temporary reply storage after posting.

## 0.2.20261029

- Use the connection mutex for pending reply chunks and READ boundaries.

## 0.2.20261028

- Reserve one receive buffer outside the forward-call credit grant.
- Use the same credit grant in inline, chunk and error replies.

## 0.2.20261026

- Allow one page of RPC framing beyond a 1 MiB NFS WRITE payload, as
  suggested by Rick Macklem.

## 0.2.20261024

Initial server module and FreeBSD port.

- Register NFS services on each RDMA connection, including after nfsd restarts.
- Preserve the session's backchannel across client reconnects.
- Use a separate mutex for pending reply chunks and read boundaries.
- Log the listener port and address families without verbose boot.
