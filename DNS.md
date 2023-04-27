Here we document some DNS related stuff, migrated from https://github.com/bryango/technotes.

## systemd-resolved is broken fundamentally, by design

See this hateful thread: https://github.com/systemd/systemd/issues/5755

After much research, I've settled with the following setup:
- `systemd-resolved` disabled
- `systemd-resolvconf` **uninstalled** -- this is important!
- openresolv for `resolvconf`
- networkmanager in `resolvconf` mode
- `unbound` for global DNS setup

following https://wiki.archlinux.org/title/NetworkManager#Use_openresolv

The setup is realized in https://github.com/bryango/chezroot/compare/772036f...807ff3f