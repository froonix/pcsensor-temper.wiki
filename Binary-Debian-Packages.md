Experimental binary packages for Debian (currently only amd64) can be found in the [Froonix Repository](https://debrep.froonix.org/froonix/).

Tested at Debian Jessie, but there's no guarantee that the package works on every Debian release!

## Rebuild for other architectures or distributions
```bash
sudo apt install git build-essential libusb-dev
git clone "https://github.com/froonix/pcsensor-temper.git"
cd "pcsensor-temper"

# Build fake tarball for source format quilt...
tar cfva ../pcsensor-temper_1.1.0.orig.tar.xz ./

# Build the package, but don't sign it!
debuild -us -uc
```
