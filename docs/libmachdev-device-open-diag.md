# Diagnostic: `device_open` returns MIG_SERVER_DIED (-308) on machdev trivfs devices

Context: testing the `drm-intel` translator (see PR #88) on Debian GNU/Hurd
x86_64 in QEMU (virtio-vga-gl). The server claims the PCI device, creates
`/dev/drm/card0` and logs the open, but the client gets `-308`.

## Observed behavior

Server log (`/root/drm-intel.log`):
```
hw_init: pci_system_init OK
hw_init: dev 0000:00:02.0 / found=1
GPU trouve: pci:0000:00:02.0 devid=0x1050
open mode=3
open: create err=0 d=0x2000000044a0
open: done dev=43
```

Client (rpctrace):
```
device_open (3 "card0") ... -> kr=-308 (MIG_SERVER_DIED)
device_get_status (-1069521920 64) = 0x9c6 (D_NO_SUCH_DEVICE)
```

## Analysis of the libmachdev plumbing

- `machdev_is_master_device()` (libmachdev/trivfs_server.c:109) returns true
  for any port in `port_bucket` (trivfs protid/cntl classes), so
  `ds_device_open()` accepts the client's dport and calls `emul_ops->open`.
- Our `open` op allocates a `struct mach_device` via
  `machdev_create_device_port(sizeof *d, &d)`, sets `d->dev.emul_ops`,
  and returns `*dev = ports_get_right(d)`, `*dev_type = MACH_MSG_TYPE_COPY_SEND`.
  The server side completes fine (`open: done dev=43`).
- Yet the MIG reply never reaches the client as success: the stub reports
  `MIG_SERVER_DIED`. The server process stays alive (verified with ps), so
  this is not a crash: the reply path is broken.

### Suspected root cause

`drm-intel` (like `rumpdisk`) runs **two** port buckets in two threads:

1. `ports_manage_port_operations_multithread(machdev_device_bucket, drm_intel_demuxer, …)`
2. `machdev_trivfs_server_loop(NULL)` → `ports_manage_port_operations_one_thread(port_bucket, demuxer, 0)`

`device_open` arrives on `port_bucket` (trivfs protid) and is handled by
thread 2; the new device port lives in `machdev_device_bucket` (thread 1).
If the MIG reply for `device_open` is routed through the wrong bucket/thread
state (or the reply port is drained by thread 1 while thread 2 is mid-reply),
the client stub sees the port as dead → `MIG_SERVER_DIED` (-308), and later
`device_get_status` on the dport gives `D_NO_SUCH_DEVICE` (2502) because the
device port was never properly registered as open in the bucket the client
ends up using.

## Proposed fix (to validate)

Chain both demuxers in a **single** thread over a single bucket, i.e. replace
the two loops in `drm-intel/main.c` with one:

```c
static int
one_demuxer (mach_msg_header_t *inp, mach_msg_header_t *outp)
{
  if (machdev_demuxer (inp, outp))
    return TRUE;
  return trivfs_demuxer (inp, outp);   /* from libmachdev/trivfs_server.c */
}
/* main(): ports_manage_port_operations_multithread (port_bucket, one_demuxer, …) */
```

and keep `machdev_device_bucket` fed by the same loop (merge the buckets or
forward device ports into `port_bucket`).

## Test client (annex)

```c
/* test-card0.c — open /dev/drm/card0, device_open, DRM ioctls, fb read/write */
#include <stdio.h>
#include <fcntl.h>
#include <string.h>
#include <hurd.h>
#include <device/device.h>
struct drm_version { int vmaj,vmin,vpat; unsigned long name_len; char *name;
                     unsigned long date_len; char *date; unsigned long desc_len; char *desc; };
#define BASE 'd'
#define IOC(dir,nr,size) ((int)((((unsigned)(dir))<<30)|(((unsigned)(size))<<16)|((unsigned)BASE<<8)|(unsigned)(nr)))
#define V IOC(3,0x00,sizeof(struct drm_version))
int main(void){
  int fd = open("/dev/drm/card0", O_RDWR);
  if (fd<0){perror("open");return 1;}
  mach_port_t dp = getdport(fd);
  device_t dev;
  kern_return_t kr = device_open(dp, D_READ|D_WRITE, "card0", &dev);
  printf("device_open kr=%d dev=%u\n", kr, dev);
  if (kr) return 1;
  struct drm_version v; memset(&v,0,sizeof v);
  mach_msg_type_number_t len = sizeof v;
  kr = device_get_status(dev, V, (dev_status_t)&v, &len);
  printf("VERSION kr=%d %d.%d.%d %.*s\n", kr, v.vmaj, v.vmin, v.vpat, (int)v.name_len, v.name);
  return kr ? 1 : 0;
}
```

Expected after fix: `device_open kr=0`, `VERSION kr=0 1.6.0 i915`.
