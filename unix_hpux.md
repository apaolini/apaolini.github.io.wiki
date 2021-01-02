# HP-UX

## Administration shell


*  Newer: **smh**
*  Older: **sam**

## Package management

See the list of installed packages:

    swlist

Install an add-on package:

    swinstall -s /full/path/foobar-1.2.3.depot foobar

## System Info

General system info (HW/SW): `print_manifest` or `stm`

## System setup

Set System parameters (address, timezone...): `set_parms`

## Add-on software

Download from [Porting And Archive Centre For HP-UX](http://hpux.connect.org.uk/)

## Extend a mounted vxfs filesystem

1.  Reorganize filesystem: `fsadm -d -D -e -E /mine`
2.  Extend Logical Volume (whith -L you give the final size in MB): `lvextend -L 16384 /dev/vg00/lv_mine`
3.  Extend filesystem: `fsadm -b 16384m /mine`

## Equivalent commands

### strace/truss

Use `tusc(1)` -- from http://hpux.connect.org.uk/

### top

Use:
*  `glance` (text)
*  `gpm` (X11)
