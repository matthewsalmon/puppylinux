# dotfiles

Config files shared between my Puppy Linux save folders (and any future
Linux install). Each file lives here and is linked into place, so a change
made in one Puppy shows up in all of them.

## Setup

Clone the repo onto the save partition, outside the save folders, so it
doesn't add to their size:

```
cd /mnt/home
git clone https://github.com/matthewsalmon/puppylinux.git
```

Link a file into place (here, `bashrc`):

```
ln -sf /mnt/home/puppylinux/dotfiles/bashrc ~/.bashrc
```

Repeat the `ln` line in each save folder (e.g. moonfish and webdev), then
save the session so the link is kept.

## Adding a file

```
mv ~/.bashrc /mnt/home/puppylinux/dotfiles/bashrc
ln -s /mnt/home/puppylinux/dotfiles/bashrc ~/.bashrc
cd /mnt/home/puppylinux
git add dotfiles/bashrc
git commit -m "Add bashrc"
git push
```

Other candidates:

| File here           | Linked to                         |
|---------------------|-----------------------------------|
| `bashrc`            | `~/.bashrc`                       |
| `micro-settings.json` | `~/.config/micro/settings.json` |
| `labwc-rc.xml`      | `~/.config/labwc/rc.xml`          |

## Notes

- This repo is public: no passwords, tokens or API keys in these files.
- `/mnt/home` only exists in a normal boot, so the links won't work in
  `pfix=ram` mode.
- After pulling changes, run `source ~/.bashrc` (or open a new terminal).
