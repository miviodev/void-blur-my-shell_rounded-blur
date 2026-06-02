## INSTALLING DEPENDS
```bash
xbps-install gobject-introspection pipewire-devel startup-notification-devel gnome-desktop-devel gsettings-desktop-schemas-devel glib-devel mutter-devel
```
## INSTALLING ROUNDED BLUR FOR BLUR MY SHELL
```bash
curl https://raw.githubusercontent.com/aunetx/blur-my-shell/refs/heads/master/scripts/rounded_blur_build.sh | bash -s -- -i
```
! Warning ! If you use doas, you should create a link `ln -s /bin/doas /bin/sudo` because the script does not work if you do `alias sudo='doas'`
