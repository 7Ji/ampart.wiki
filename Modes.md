**WARNING: THIS WIKI IS ONLY INTENDED TO BE USED WITH AMPART PRIOR TO COMMIT 2706de76d36d0663eb2d352cc197a3d236c7a490 (v0.1.1), FOR DOCUMENTATION OF THE CURRENT VERSION, READ THE DOC IN THE REPO DIRECTLY**

This documents the major and minor modes available in ampart, most of ampart's behaviour are different and you should choose wisely which mode you want to use
# Major Modes
You can only enable **one** major mode at each ampart session, these are the modes and their differences:
## Normal Mode
This is the default mode when neither Clone Mode or Update Mode is activated
* Only non-reserved partitions can be defined by users
* Reserved partitions ``bootloader`` and ``reserved``, if existing in the old part table, will be cloned to the new part table
* Reserved partitions ``env``, ``misc``, ``logo``, if existing in the old part table, will be inserted into the gap between ``bootloader`` and ``reserved`` if possible, then placed one by one after the ``reserved`` partition
* All user-defined partitions are placed after the last reserved partition
* For each partition argument, some details can be omitted and will be automatically set by ampart

This is basically the same as when you partition a new disk with traditional partition tool,  like enter ``o`` or ``g`` when using fdisk, or enter ``mklabel`` when using parted, as we create the new partition table almost from ground up (except reserved partitions are kept as possible to avoid bricking the box)
## Clone Mode
When ``--clone`` or ``-c`` options is given, ampart will work in this mode
* All partitions **must** be defined by users explicitly
* No insertion optimization will be done
* For each partition argument, every detail must be set

This is the mode where you can restore a snapshot taken in Snapshot Mode, or mass-partition a ton of devices with the same emmc cap to get same part tables. The result part table will be guaranteed to be a 1:1 binary replica on all different devices
## Update Mode
When ``--update`` or ``-u`` option is given, ampart will work in this mode
* Only the modifications about the old table should be defined by users
* No insertion optimization will be done
* For each partition argument, some details can be omitted and will be automatically set by ampart
* Additional selector partition argument is available for users to modify old partitions

This is the mode where you just adjust some details of the existing part table, like shrinking a partition and create a new partition, or clone a partition entry, etc


# Minor Modes
Multiple minor Modes can be enabled, and can work with either Major Mode, these are the modes and their differences
## Dry-run Mode
When ``--dry-run`` or ``-D`` option is given, ampart will work in this mode
* Works in all three Major Modes
* New partition table will only be generated in memory and printed for validation
* No actual write will happen

## Snapshot Mode
When ``--snapshot`` or ``-s`` option is given, ampart will work in this mode
* Works before Major Mode
* Old partition table will be read, and two snapshots will be printed at the last two lines of ampart's output before it quits, that can be used in Clone Mode to restore the partition table
* Human-readable snapshot will always on the first line. E.g.
    ````
    bootloader:0B:4M:0 reserved:36M:64M:0 cache:108M:512M:2 env:628M:8M:0 logo:644M:32M:1 recovery:684M:32M:1 rsv:724M:8M:1 tee:740M:8M:1 crypt:756M:32M:1 misc:796M:32M:1 boot:836M:32M:1 system:876M:2G:1 data:2932M:4524M:4
    ````
    Script should report this to user if it wants user to record this on somewhere safe
* Machine-friendly snapshot will always on the last line. E.g.
    ````
    bootloader:0:4194304:0 reserved:37748736:67108864:0 cache:113246208:536870912:2 env:658505728:8388608:0 logo:675282944:33554432:1 recovery:717225984:33554432:1 rsv:759169024:8388608:1 tee:775946240:8388608:1 crypt:792723456:33554432:1 misc:834666496:33554432:1 boot:876609536:33554432:1 system:918552576:2147483648:1 data:3074424832:4743757824:4
    ````
    Script can get this with a simple ``ampart --snapshot /dev/mmcblk0 | tail -n 1``, then work with this with easy seperation on space and colon 
* No actual write will happen
* No partition argument will be parsed