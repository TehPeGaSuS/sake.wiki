# sakectl

sakectl sends a `BouncerServ` command to a running sake instance. See
[[IRC Service]] for the full command reference.

sakectl requires a `listen unix+admin://` directive in the sake configuration
file (see [[Configuration]]). sakectl needs to be run with write permissions
on the sake admin socket.

## Options

**-h, -help**
Show help message and quit.

**-config** `<path>`
Path to the config file. If unset, the default config file path is used,
if any.

## Authors

sake is a fork of soju maintained by TehPeGaSuS. soju itself is maintained by
Simon Ser <contact@emersion.fr> and other open-source contributors; for
more information about upstream soju, see <https://soju.im>. For
sake-specific changes and issues, see
<https://github.com/TehPeGaSuS/sake>.

See also: [[Command Line Reference]].
