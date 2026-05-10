# OpenConnect for Haiku

This tree contains an experimental Haiku port of OpenConnect with a Haiku `vpnc-script`.

Build on Haiku:

```sh
cd /boot/home/Build/OpenConnect-Haiku/openconnect
./autogen.sh
./configure --prefix=/boot/home/config/non-packaged \
  --with-vpnc-script=/boot/home/config/non-packaged/bin/vpnc-script \
  --without-gnutls \
  --without-libproxy \
  --without-stoken \
  --without-lz4 \
  --disable-nls \
  --without-openssl-version-check \
  --with-external-browser=no
make -j2
make install
install -m 755 ../vpnc-script /boot/home/config/non-packaged/bin/vpnc-script
ifconfig tun/0 up
```

Example:

```sh
openconnect --protocol=anyconnect --useragent=AnyConnect --interface=tun/0 vpn.example.com
```
