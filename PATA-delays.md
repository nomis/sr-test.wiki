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
      // +1.1s
    }
    if a media change event is pending {
      // this can be avoided with an open/close cycle before testing
      revalidate_disk() {
        // +72ms
      }
    }
  }
}
// +1.1s
```

# scsi_cmd_ioctl()


# sr_block_release()
