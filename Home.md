Configuring Emacs Prelude
=============

**Table of Contents**
- [Manual Installation](#manual-installation)
- [Personalizing & Tweaking](#personalizing--tweaking)
- [Help, I'm using Windows!](#help-im-using-windows)

Read Prelude's full [README.md](../blob/master/README.md) for comprehensive
installation and usage instructions. This file contains more condensed
installation instructions and an explanation on how we configure Emacs
Prelude to fit our own needs in a multi-user fashion.

### Manual Installation

Start up a terminal if you do not already have one open.

The easiest way to get started with our custom flavour of Prelude is
to move or remove your existing `.emacs.d` directory. If you have an
existing Emacs installation we would recommend you make a backup of
your `emacs.d` directory instead of removing it. From your home
directory either `run rm -r .emacs.d` or `mv .emacs.d .emacs.d.old`.

You are now ready to install Emacs Prelude:

```bash
git clone git@github.com:ben-denham/prelude.git ~/.emacs.d
cd ~/.emacs.d
ln -s sample/username/prelude-modules.el
```

The first command clones a fork of Prelude from Ben's GitHub account.

The second command is self explanatory.

The third command creates a symbolic link of your custom
prelude-modules.el into the current directory. You can view this
symbolic link with a simple `ls` command.

Congratulations, you have now installed Emacs Prelude. Start up Emacs the way
you normally would and Prelude will download any needed packages. It
may take a few seconds or minutes for Emacs to start the first time.

### Personalizing & Tweaking

By default, Emacs Prelude loads any files in the `personal/`
directory. Our flavour of Prelude has a single file that is
autoloaded, `load-subdirs.el`, which loads all files in
`personal/common/`, and all files in the directory defined by the
`custom-profile` variable. This variable should be set in your
`prelude-modules.el`. See
[Ben's prelude-modules.el](../blob/master/sample/ben/prelude-modules.el) for an
example.

### Help, I'm using Windows!

Install [Git for Windows](https://msysgit.github.io/) and use the
`git-bash` terminal to follow the instructions above to install and
configure Emacs Prelude. The `ln -s` command won't work out of the
box, so we would suggest you simply `cp` the `prelude-modules.el` file
instead. The disadvantage of this approach is that any changes made to
that file will have to be made in two places in order for the changes
to be committed.

If for some reason you are unable to install git, we would recommend
just manually downloading the repository and unzipping it in your
Emacs home directory, which is normally located in `%appdata%` by
default.
