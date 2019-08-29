Follow the SUSE Manager 4 Installation tips for preparing the "target" server for migration

If you are migrating before the 4.0.2 Maintenance Update (September 2019), you will need to deal with two bugs:
  * Bug 1144889 spacewalk-reposync errors out with 'duplicate key value violates unique constraint "rhn_pkg_clr_pid_cld_uq"
    - related to SLES 15 SP1

    - PTF for SUSE Manager 4:   https://ptf.suse.com/f2cf38b50ed714a8409693060195b235/susemanager-4.0/18129/x86_64/20190813

  * Bug 1144175 allServerKeywordSinceReboot

    - Workaround:  Download this file, and run 'spacewalk-sql --select-mode restoreAllServerKeywordsSinceReboot.sql':
             https://bugzilla.suse.com/attachment.cgi?id=812838
      