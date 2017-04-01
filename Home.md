![](https://github.com/crescent-scroll/auri/wiki/image/auri.png)

# What is Auri?

Auri is a software package specifically developed for [Arch Linux](https://www.archlinux.org). It is an attempt to render existing installations of Arch Linux partially or fully immutable by storing filesystem changes in RAM, thus making them volatile.

# What is Auri not?

Auri is not a way to make setups tamper-proof - it only ensures that Arch Linux machines do not write to specific portions of the disk under normal circumstances. Any other operating system with access to the same disk would still be able to modify the filesystem.

Moreover, Auri is not about freezing the current state of a machine and making further changes impossible. In fact, Auri provides a mechanism to still make non-volatile alterations such as updates in a controlled environment.

Auri is also not a portable software solution, as it heavily relies on the Arch Linux way of [Initial RAM Filesystem](https://wiki.archlinux.org/index.php/Mkinitcpio) generation. Therefore, Auri is only available on [Arch Linux-based distributions](https://wiki.archlinux.org/index.php/Arch-based_distributions).

# Why use Auri?

Common desktop machines for personal use usually have no need of the functionality provided by Auri. However, there are use cases where Auri may be of advantage:

- **Single-board computers** like the [Raspberry Pi](https://www.raspberrypi.org) usually utilize SD cards or other forms of Flash memory for storage purposes and are therefore prone to data corruption and wearout. Preventing the operating system from writing to disk effectively eliminates this problem.
- **Embedded systems** which are intended to serve a single purpose within a larger unit are often required to withstand sudden power outages unharmed. Auri provides a fresh installation at the beginning of each power cycle.
- **Slow machines** with old Hard Disks can experience increased responsiveness when writing filesystem modifications to RAM instead.
- **Generic setups** can benefit from the possibility of making temporary changes to the system and discarding them in case something goes wrong.

# Is Auri free software?

Free use of Auri is granted under the terms of the [GNU General Public License](https://www.gnu.org/licenses/gpl-3.0.en.html), version 3. See [LICENSE](https://github.com/crescent-scroll/auri/blob/master/LICENSE) for more information.