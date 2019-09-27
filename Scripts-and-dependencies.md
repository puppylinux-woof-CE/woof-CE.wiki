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

## peasyglue (image joiner)
- netpbm (txz, deb)
- (netpbm apps: pnmcat, jpegtopnm, pngtopnm, tifftopnm, pdftoppm, pnmtojpeg, pnmtopng)

## peasyport
- pnscan (pet, deb)
- arp-scan (deb)

## peasyprint (graphic/photo printing)
- netpbm (txz, deb)
- (netpbm apps: jpegtopnm, pngtopnm, pdftoppm, pnmfile, ppmlabel, pnmtops
- ghostscript (txz, deb)
- gphotofs (deb)
- image-changer (THE SOURCE FOR THIS APP IS MISSING)

## peasyscale
- image-changer (the source for this app is missing)

## pupcamera
- libgphoto2 (txz, deb)
- gphoto2 (txz, deb)
- gphotofs (deb)

## pupmtp
- libmtp (pet, deb)
- simple-mtpfs (pet, deb)
