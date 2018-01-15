# On your Mac
Integrated tools (performing well) :
(https://www.tweaking4all.com/hardware/raspberry-pi/macosx-apple-pi-baker/)

Command line (very slow, see step by step description below) :
(https://computers.tutsplus.com/articles/how-to-clone-raspberry-pi-sd-cards-using-the-command-line-in-os-x--mac-59911)

## Backup :

Insert SDCard to backup in your SD Card reader,

Check mount point with diskutil :

```sh
az01732@FRLA000013 ~ $diskutil list

/dev/disk0 (internal):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                         500.3 GB   disk0
   1:                        EFI EFI                     314.6 MB   disk0s1
   2:                 Apple_APFS Container disk1         500.0 GB   disk0s2

/dev/disk1 (synthesized):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      APFS Container Scheme -                      +500.0 GB   disk1
                                 Physical Store disk0s2
   1:                APFS Volume Macintosh HD            187.0 GB   disk1s1
   2:                APFS Volume Preboot                 20.7 MB    disk1s2
   3:                APFS Volume Recovery                506.6 MB   disk1s3
   4:                APFS Volume VM                      6.4 GB     disk1s4

/dev/disk2 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *15.6 GB    disk2
   1:             Windows_FAT_32 boot                    43.7 MB    disk2s1
   2:                      Linux                         15.5 GB    disk2s2

```

Backup your SD Card to a local file :

If you have `pv`:
```sh
az01732@FRLA000013 ~ $ sudo dd if=/dev/disk2 | pv | dd of=./raspberrypi.dmg                                                                                                                       
```

If you don't have `pv`:
```sh
az01732@FRLA000013 ~ $ sudo dd if=/dev/disk2 of=./raspberrypi.dmg                                                                                                                       
```

## To restore an image on a SD Card:
Insert the SD Card (be sure to have selected the right one !!) where to restore your image in your SD Card reader.

Check mount point with diskutil :

```sh
az01732@FRLA000013 ~ $ diskutil list

/dev/disk0 (internal):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                         500.3 GB   disk0
   1:                        EFI EFI                     314.6 MB   disk0s1
   2:                 Apple_APFS Container disk1         500.0 GB   disk0s2

/dev/disk1 (synthesized):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      APFS Container Scheme -                      +500.0 GB   disk1
                                 Physical Store disk0s2
   1:                APFS Volume Macintosh HD            187.0 GB   disk1s1
   2:                APFS Volume Preboot                 20.7 MB    disk1s2
   3:                APFS Volume Recovery                506.6 MB   disk1s3
   4:                APFS Volume VM                      6.4 GB     disk1s4

/dev/disk2 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *15.6 GB    disk2
   1:             Windows_FAT_32 boot                    43.7 MB    disk2s1
   2:                      Linux                         15.5 GB    disk2s2

```

Unmount the SD Card :
```sh
az01732@FRLA000013 ~ $ diskutil unmountDisk /dev/disk2
```

Format the SD Card :
```sh
az01732@FRLA000013 ~ sudo newfs_msdos -F 16 /dev/disk2
```

Restore the image on the SD Card :

If you have `pv`:
```sh
az01732@FRLA000013 ~ dd if=./raspberrypi.dmg | pv | sudo dd of=/dev/disk2
```

If you don't have `pv`:
```sh
az01732@FRLA000013 ~ sudo dd if=./raspberrypi.dmg  of=/dev/disk2
```

Note : more your SD Card has capacity, more time and space is needed to backup/restore.
