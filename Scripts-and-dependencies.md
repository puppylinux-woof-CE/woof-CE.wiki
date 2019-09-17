Some built-in and noarch scripts require some specific apps.

Some dependencies can be found in the common32/64 repos, other dependencies
are provided by the compat distro or a specific pet repo.

# PKGS_SPECS
* pet (common32/64): yes|pkg||exe,dev,doc,nls
* compat (deb,txz) : yes|pkg|pkg[,pkg2,etc]|exe,dev,doc,nls

# GUI Basic deps
These apps are always required:
- gtkdialog (pet)
- yad (pet,deb)
- Xdialog (pet)
- gxmessage (pet,deb)

# Scripts

## pcur
- xcur2png

## peasyport
- pnscan (pet, deb)
- mpscan (pet) - peasyport 2.7 does not require this
- arp-scan (deb)

## peasyscale
- image-changer (the source for this app is missing)

## pupcamera
- libgphoto2 (txz, deb)
- gphoto2 (txz, deb)
- gphotofs (deb)

## pupmtp
- libmtp (pet, deb)
- simple-mtpfs (pet, deb)
