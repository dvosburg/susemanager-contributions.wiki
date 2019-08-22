Welcome to the susemanager-contributions wiki!

SUSE Manager 4 installation tips:
 - Partitioning:  Make sure there are separate partitions (preferably LVM) for the following mount points:
        /
        /var/lib/pgsql - database
        /var/spacewalk - package content
        /var/cache/rhn - repository metadata content