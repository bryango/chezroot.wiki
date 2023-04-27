Here we document some DNS related stuff, migrated from https://github.com/bryango/technotes.

By default the DNS is handled by NetworkManager alone.
On the other hand, apps like `tailscale` will attempt to write to `/etc/resolv.conf` which results in conflicts. `resolvconf` is an interface (standard?) to manage `/etc/resolv.conf`. Unsurprisingly, systemd has a built-in `resolvconf`, but do not be tempted! We shall use `openresolv` & `unbound`, set up below. 

If the app, in this case `tailscale`, fails to pick up the change, then stop `unbound` `NetworkManager` `tailscaled` and restart each of them in sequence.

## systemd-resolved is broken fundamentally, by design

See e.g., this hateful thread: https://github.com/systemd/systemd/issues/5755

After much research, I've settled with the following setup, realized in [chezroot: 772036f...807ff3f](https://github.com/bryango/chezroot/compare/772036f...807ff3f)

- `systemd-resolved` disabled
- `systemd-resolvconf` **uninstalled** -- this is important!
- openresolv for `resolvconf`
- networkmanager in `resolvconf` mode
- `unbound` for global DNS setup

... following https://wiki.archlinux.org/title/NetworkManager#Use_openresolv.

