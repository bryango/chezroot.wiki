Here we document some journal/logging related stuff, migrated from https://github.com/bryango/technotes.

## suppress audits in dmesg & journal

`audit` spams dmesg. To exclude unneeded messages, see [`/etc/audit/rules.d/`](https://github.com/bryango/chezroot/blob/-/etc/audit/rules.d/)

- To refresh the rules, follow the wiki: https://wiki.archlinux.org/title/Audit_framework. 
- For more on the rules, see: https://man.archlinux.org/man/auditctl.8.en. 

For the rules to work one need to enable `auditd.service`. See https://github.com/bryango/chezroot/commit/cb7a162.