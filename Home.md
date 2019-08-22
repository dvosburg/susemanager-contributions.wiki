Welcome to the susemanager-contributions wiki!

SUSE Manager 4 installation tips:
 - Partitioning:  Make sure there are separate partitions (preferably LVM) for the following mount points:
      -  / - (BTRFS, XFS, or ext4) root filesystem 
      -  /var/lib/pgsql - (XFS) database
      -  /var/spacewalk - (XFS) package content
      -  /var/cache/rhn - (XFS) repository metadata content