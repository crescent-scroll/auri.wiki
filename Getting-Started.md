# Installation

Auri is available on the [Arch User Repository](https://aur.archlinux.org/packages/auri) and can be installed either manually as described in the [Arch Linux Wiki](https://wiki.archlinux.org/index.php/Arch_User_Repository) or using the [AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers) of choice:

`$ pacaur -S auri`

# Configuration

## Device configuration

Auri relies on a file located at _/etc/auri/layout_ for device configuration. This file is similar to _/etc/fstab_, though it uses a different syntax:

```
<mode> device <label>[: <parent>] {
    identifier '<identifier>'
    mount-point '<mount-point>'
    [options '<options>']
}
```
| Keyword       | Description |
| ------------- | ----------- |
| `device`      | Declares a new section for the device alias `<label>`, which can be any combination of alphanumeric characters. This keyword is preceded by either the `volatile` or `persistent` modifier and optionally followed by a `:` and the label of a parent device. |
| `identifier`  | Assigns a physical device path (e.g. _/dev/sda2_) to the device alias. |
| `mount-point` | Defines a mount point location (e.g. _/boot_) for the device. |
| `options`     | Optionally specifies a number of options used during the mount operation. |

A valid device layout contains at least one device section, where the topmost declaration is not allowed to reference any parent label. This specific device is also referred to as root device and is mounted first at runtime.

Other than the root device, all remaining section declarations are required to specify a parent device. Device sections referenced as parents must be defined before they are used. Parent devices are guaranteed to be mounted earlier than their descendants at boot.

Device options are directly passed to the _mount_ utility during mount operations. By default, `volatile` devices use the _ro_ option and `persistent` devices the _rw_ option respectively. Specifying custom options overrides this behavior.

The following device layout instructs Auri to:
1. Mount the device _/dev/sda1_ at _/mnt/auri/root/core_ in read-only mode
2. Create a temporary filesystem and mount it at _/mnt/auri/root/shell_ in read-write mode
3. Overlay _/mnt/auri/root/core_ with _/mnt/auri/root/shell_ and mount the result at _/_ in read-write mode
3. Mount the device _/dev/sda2_ to _/boot_ in read-only mode
4. Mount the devide _/dev/sda3_ to _/home_ in read-write mode

```
volatile device root {
    identifier '/dev/sda1'
    mount-point '/'
}

persistent device boot: root {
    identifier '/dev/sda2'
    mount-point '/boot'
    options 'ro'
}

persistent device home: root {
    identifier '/dev/sda3'
    mount-point '/home'
}
```

Invoking `$ auri layout --nice` shows the current configuration and checks for errors.

## System Configuration

Auri relies on an [Initial RAM Filesystem](https://wiki.archlinux.org/index.php/Mkinitcpio), which needs to be passed to the kernel at system startup. For this to work, _/etc/mkinitcpio.conf_ needs to be configured to use the hook provided by Auri:

```
...

HOOKS="base udev block auri autodetect modconf filesystems keyboard fsck"

...
```

Depending on the filesystems used, some additional modules may be required:

```
...

MODULES="vfat"

...
```

Assuming that the stock Arch Linux kernel is installed, `# mkinitcpio -p linux` generates a new Initial RAM Filesystem. Finally, the generated image needs to be added to the [kernel parameters](https://wiki.archlinux.org/index.php/kernel_parameters):

`... initrd=/boot/initramfs-linux.img ...`