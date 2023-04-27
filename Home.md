**chezroot** is the repo for config files from my root `/`. The name is a derivative of the home manager [**chezmoi**](chezmoi.io). Similarly, a public repo for my `$HOME` is maintained at [**bryango/cheznous**](https://github.com/bryango/cheznous), which is managed with chezmoi.

The wiki will serve as a blog for sysadmin ideas realized in the chezroot repo.

## root manager

- the index is a bare git repo located at `$HOME/apps/chezroot.git/`
- the repo is thus `$USER` owned, and sees only `$USER`-readable files in `/`
- the repo only tracks `/` changes passively, it _never_ "back-reacts" on `/`
- checkouts upon `/` are impossible due to insufficient permissions
- this is intentional. It's good for safety.

However, this also means that it's difficult to manage documentations (such as this one) in tree. Fortunately, github provides a convenient wiki feature, so the README for this repo will be maintained here.

## whitelist

The files that this repo tracks is defined through [`~/apps/chezroot.git/info/exclude`](https://github.com/bryango/cheznous/blob/-/apps/chezroot.git/info/exclude).