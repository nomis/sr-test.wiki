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
sr_block_open() {
  check_disk_change() {
    disk_clear_events() {
      disk_check_events() {
        // sr0: 39ms
        // sr1: 74ms
      }
    }
    if a media change event is pending {
      // sr0 only, but this can be avoided with an open/close cycle before testing
      revalidate_disk() {
        // sr0: +72ms
      }
    }
  }
}
```

# scsi_cmd_ioctl()


# sr_block_release()
