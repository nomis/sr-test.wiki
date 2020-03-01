With a per-device `sr_mutex`, when there are two PATA devices (master and slave) on the same controller, one of them is somehow inevitably blocked for over a second by the other. This can happen anywhere in the `open`/`ioctl`/`close` sequence.

# sr_block_open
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
        // sr0: +68ms
      }
    }
  }
}
```

# scsi_cmd_ioctl


# sr_block_release
