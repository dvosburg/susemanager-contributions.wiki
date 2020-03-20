## SUSE Manager 4 Tips and Troubleshooting

### SUSE Manager 4 installation tips:
 - Partitioning:  Make sure there are separate partitions (preferably LVM) for the following mount points:
      -  / - (BTRFS, XFS, or ext4) root filesystem 
      -  /var/lib/pgsql - (XFS) database
      -  /var/spacewalk - (XFS) package content
      -  /var/cache/rhn - (XFS) repository metadata content

 - Apache security change needed for SLES11 (and potentially other clients)
     

On SLES 11 systems, clients can sometimes have SSL errors which make some operations unusable, including package management and bootstrapping. In this case, you will see an error like this:

 Repository 'SLES11-SP4-SUSE-Manager-Tools x86_64' is invalid.
 [|] Valid metadata not found at specified URL(s)
 Please check if the URIs defined for this repository are pointing to a valid repository.
 Skipping repository 'SLES11-SP4-SUSE-Manager-Tools x86_64' because of the above error.
 Download (curl) error for 'www.example.com':
 Error code: Unrecognized error
 Error message: error:1409442E:SSL routines:SSL3_READ_BYTES:tlsv1 alert protocol version

This occurs because Apache requires TLS v1.2, but older versions of SLES do not support this version of the TLS protocol. To fix this error, you need to force Apache to accept a greater range of protocol versions. Open the /etc/apache2/ssl-global.conf configuration file, locate the SSLProtocol line, and update it to read:

SSLProtocol all -SSLv2 -SSLv3

This will need to be done manually on the Server, and with a Salt state on the Proxy. Restart the apache service on each system after making the changes.

systemctl restart apache2  

OR

spacewalk-service restart

*Known Issues*


* Public cloud - add storage for /var/cache/rhn
Once you have completed the script to add storage (/usr/sbin/suma-storage), you will want to have it cover /var/cache/rhn as well.  Here is the script I used to accomplish this:

#!/bin/bash
# Remove any crud from previous usage
rm /var/cache/salt/* -Rf
rm /etc/salt/minion_id -Rf
rm /etc/salt/pki/minion/* -Rf
rm /etc/salt/minion.d/susemanager* -Rf
rm /etc/zypp/repos.d/susemanager* -Rf
zypper -n rm salt salt-minion
# Prepare client for
vi /etc/hostname
hostname -F /etc/hostname


` #!/bin/bash`
 `# Add /var/cache/rhn/ to the suma-storage environment AFTER successful run of the 'suma-storage' script`
 `# Created by dvosburg at suse dot com 2019-03-Dec`
 `cd /manager_storage/`
 `mkdir -p /manager_storage/rhn`
 `chown wwwrun:www /manager_storage/rhn`
 `rsync -Pav /var/cache/rhn/ /manager_storage/rhn/`
 `mv /var/cache/rhn /var/cache/rhn-old`
 `ln -s /manager_storage/rhn /var/cache`




