**WARNING: THIS WIKI IS ONLY INTENDED TO BE USED WITH AMPART PRIOR TO COMMIT 2706de76d36d0663eb2d352cc197a3d236c7a490 (v0.1.1), FOR DOCUMENTATION OF THE CURRENT VERSION, READ THE DOC IN THE REPO DIRECTLY**

This documents the partition arguments used in ampart

Depending on the major mode you are using ampart for (normal mode, clone mode, update mode), the partition can be described in different ways

### Common partition describer
**Syntax** name:offset:size:mask  
**Availability** normal mode, clone mode, update mode  
**Parts**:
- **name**: Partition name, [a-z], [A-Z], and _(underscore), 15 characters at max. Reserved names (``bootloader``, ``reserved``, ``env``) can **only** be set in **clone mode**    
  - **Requirement**: Must be set  
  *eg:boot, system, data, vbmeta_boot_a*
- **offset**: Parititon offset, absolute offset (relative to the disk's start), or relative offset (relative to last partition's end). Must be set in clone mode. When leaved empty in normal/update modes, default to last partition's end.
  - **absolute offset**:
      - **Syntax**: {Integer}({Suffix})
        - **Integer** [0-9]+
        - **Suffix** B/K/M/G/T, 1K=1024B, 1M=1024K, etc
      - **Availability**: normal mode, clone mode, update mode  
      *e.g.: 32M, 1G, 4096*
  - **relative offset**:
      - **Syntax**: +{Intefer}({Suffix})
        - **Integer** [0-9]+
        - **Suffix** B/K/M/G/T, 1K=1024B, 1M=1024K, etc
      - **Availability**: normal mode, update mode   
      *e.g.: +8M, +0, +4K*
  - **Requirement**:
    - **Normal/Update mode**: optional, default to last partition's end if empty
    - **Clone mode**: must be set
- **size**: Partition size.
  - **Syntax**: {Integer}({Suffix})
    - **Integer** [0-9]+
    - **Suffix** B/K/M/G/T, 1K=1024B, 1M=1024K, etc  
    *e.g. 1G, 234M, 8192*
  - **Requirement**:
    - **Normal/Update mode**: optional, default to the size of remaining space after the last partition if empty
    - **Clone mode**: must be set
- **mask**: Partition mask flags.
  - **Syntax**: {Integer}  
  - **Flags**:
    - 0 for reserved partitions (bootloader, env, etc)
    - 1 for pre-boot partitions (logo)
    - 2 for system partitions (system). Will always be cleaned during USB Burning no matter which erase mode is selected.
    - 4 for user partitions (data). Will only be cleaned during USB Burning if total erase mode is selected.
  - **Requirement**
    - **Normal/Update mode**: optional, default to 4 if empty
    - **Clone mode**: must be set

*Examples*
  - *data:::*
    - *Normal/Update mode: Create a data partition after last partition, take all remaining space, masks 4*
    - *Clone mode: Illegal, offset, size and masks not set*
  - *system:+8M:1G:2*
    - *Normal/Update mode: Create a 1G system partition, leave an 8G gap before it, masks 2*
    - *Clone mode: Illegal, relative offset can't be used*
  - *super:1346M:2G:2*
    - *Normal/Clone/Update mode: Create a 2G super partition starting at 1346M, masks 2*

### Select partition describer
**Syntax** select:name:offset:size:mask  
**Availability** update mode  
**Parts**
 - **select**: Selects or operates an existing partition
    - **Syntax**: ^{selector}({operator})
      - **selector** Selects an existing partition
        - **name selector**: name of an existing partition
        - **forward selector**: integer starting from 0, 0 for the first partition, 1 for the second, ... **at the time the arg is parsed**
        - **backwards selector**: integer starting from -1, -1 for the last partition, -2 for the second last, ... **at the time the arg is parsed**
      - **operator** Do special operation on a partition
        - ? delete the partition, content after the ? mark in the same argument is ignored
        - % duplicates the partition, content after the % mark:
          - **name** The name of the new partition to be created with the same offset, size, masks with the selected one
      - *e.g.*
        - ***^1** selects the second partiton*
        - ***^-1?** selects the last partition, and deletes it from the table*
        - ***^data%:storage** selects the data partition, and duplicates it as storage*
 - **name**: New name to be set for the partition. Refer to the name part in Common partition describer for its syntax
    - **Requirement**: Can be ignored. Keep the old name if empty
 - **offset**: New absolute offset to be set for the partition. Or delta for old offset.
    - **absolute offset** Refer to the same part in Common partition describer for its syntax
    - **delta offset** Increase/Decrease the old offset
      - **Syntax**: +/-{Intefer}({Suffix})
        - **Integer** [0-9]+
        - **Suffix** B/K/M/G/T, 1K=1024B, 1M=1024K, etc

      *e.g.: +8M to increase the offset by 8M, -4K to decrease the offset by 4M*
    - **Requirement**: Can be ignored. Keep the old offset if empty
 - **size**: New size to be set for the partition. Or delta for old size
    - **plain size** Refer to the same part in Common partition describer for its syntax
    - **delta size** Increase/Decrease the old offset
      - **Syntax**: +/-{Intefer}({Suffix})
        - **Integer** [0-9]+
        - **Suffix** B/K/M/G/T, 1K=1024B, 1M=1024K, etc

      *e.g.: +4M to increase the size by 4M, -1G to decrease the size by 1G*

    - **Requirement**: Can be ignored. Keep the old size if empty
 - **mask**: New masks to be set for the partition. Refer to the same part in Common partition describer for its syntax.
   - **Requirement**: Can be ignored. Keep the old masks if empty

*Examples*
  - ***^data?** deletes the data partition*
  - ***^-1:storage::-1G:** change the name of last partition to storage, and decrease its size by 1G*
  - ***^data%:library** duplicates the data partition, create a library partition with the same offset, size and masks*
  - ***^system:super:::** rename the system partition to super*


### Special note
All offset/size, unless in clone mode, will be rounded up to the nearest multiply of 4K (4096) **after** it's parsed. So if you increase a size 3K by 1M, the parsed value is 1027K, and will be rounded up to 1028K.

Uppercase letters can be used for name, but it's not suggested as this may confuse some bootloader/kernels, and it's against the naming scheme for Linux devices (a device file with the same name will be created under the /dev virtual fs)