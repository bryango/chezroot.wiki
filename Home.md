**chezroot** is the repo for config files from my root `/`. The name is a derivative of the home manager [**chezmoi**](chezmoi.io). Similarly, a public repo for my `$HOME` is maintained at [**bryango/cheznous**](https://github.com/bryango/cheznous), which is managed with chezmoi.

## management

- the index is a bare git repo located at `$HOME/apps/chezroot.git/`
- the repo is thus `$USER` owned, and sees only `$USER`-readable files in `/`
- the repo only tracks `/` changes passively, it _never_ "back-reacts" on `/`
- checkouts upon `/` are impossible due to insufficient permissions
- this is intentional. It's good for safety.

## whitelist

The files that this repo tracks is defined through [`~/apps/chezroot.git/info/exclude`](https://github.com/bryango/cheznous/blob/-/apps/chezroot.git/info/exclude).