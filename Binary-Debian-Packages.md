Binary builds for *Debian/amd64* can be found in the [Froonix Repository](https://debrep.froonix.org/froonix/)!

Tested at Debian Jessie and Stretch.

## Rebuild for other architectures or distributions
```bash
sudo apt install build-essential libusb-dev git
git clone "https://github.com/froonix/pcsensor-temper.git"
cd "pcsensor-temper"
debuild -us -uc
```
