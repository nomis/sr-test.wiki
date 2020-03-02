With a per-device `sr_mutex`, when there are two PATA devices (master and slave) on the same controller, one of them is somehow inevitably blocked for over a second by the other. This can happen anywhere in the `open`/`ioctl`/`close` sequence.

# systemd-udevd
This process likes to interfere by opening and closing the device. Make sure it's stopped before testing.
```
systemctl stop systemd-udevd-kernel.socket
systemctl stop systemd-udevd-control.socket
systemctl stop udev
```

# sr_block_open()
```
__blkdev_get() {
  sr_block_open() {
    check_disk_change() {
      disk_clear_events() {
        // this can be avoided with an open/close cycle before testing
        // **A**: +1.1s
      }
      if (a media change event is pending) {
        revalidate_disk() {
          // **B**: +72ms
        }
      }
    }
  }
  bdev_disk_changed() {
    if (bdev->bd_invalidated) {
      revalidate_disk() {
        // if **A** doesn't happen, then **C** will
        // **C**: +1.2s
      }
    }
  }
}
```

# scsi_cmd_ioctl()


# sr_block_release()
