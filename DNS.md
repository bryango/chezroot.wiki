Here we document some DNS related stuff, migrated from https://github.com/bryango/technotes.

By default the DNS is handled by NetworkManager alone.
On the other hand, apps like `tailscale` will attempt to write to `/etc/resolv.conf` which results in conflicts. `resolvconf` is an interface (standard?) to manage `/etc/resolv.conf`. Unsurprisingly, systemd has a built-in `resolvconf`, but do not be tempted! [Here be dragons.](#systemd-resolved-is-broken-fundamentally-by-design)

Instead, we shall use `openresolv` & `unbound`, set up below. If the app, in this case `tailscale`, fails to pick up the change, then stop `unbound` `NetworkManager` `tailscaled` and restart each of them in sequence.

## systemd-resolved is broken fundamentally, by design

See e.g., this hateful thread: https://github.com/systemd/systemd/issues/5755

After much research, I've settled with the following setup, realized in [chezroot: 772036f...807ff3f](https://github.com/bryango/chezroot/compare/772036f...807ff3f). Note that the config is further tweaked to cope with various network conditions; refer to the latest `master` for updates.

- `systemd-resolved` disabled
- `systemd-resolvconf` **uninstalled** -- this is important!
- openresolv for `resolvconf`
- networkmanager in `resolvconf` mode
- `unbound` for global DNS setup (see below for updates & details)

... following https://wiki.archlinux.org/title/NetworkManager#Use_openresolv.

## openresolv & unbound

openresolv is not very well documented (for _the uninitiated_); to understand its options,
- check out `man resolvconf.conf`
- examine the source code, which are simple shell scripts

The final config is realized in
- `/etc/resolvconf.conf`
- `/etc/unbound`

One should refer to the latest `master` for updates.