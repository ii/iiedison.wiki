I used an external SD card, and just mounted it under /mnt.

Seems that by default partition 1 of the sdcard gets mounted under /media/sdcard.

```
mount /dev/mmcblk1p2 on /mnt
cd /mnt

```

setup-chroot-mounts.sh 

```bash
#!/bin/ash

set -e

DEBIAN_CHROOT=/mnt/debianchroot

if ! mount | grep -q $DEBIAN_CHROOT/dev; then
  mount --bind /dev $DEBIAN_CHROOT/dev
fi

if ! mount | grep -q $DEBIAN_CHROOT/proc; then
  mount -t proc proc $DEBIAN_CHROOT/proc
fi

if ! mount | grep -q $DEBIAN_CHROOT/sys; then
  mount -t sysfs sys $DEBIAN_CHROOT/sys
fi
```

bootstrap-debian-edison.sh

```bash
#!/bin/ash

set -e

DEBIAN_MIRROR_URL=http://ftp.debian.org/debian
CDEBOOTSTRAP_PACKAGE_VERSION=0.5.9_i386
SHA1SUM_SOURCE_URL=ftp://ftp.gnupg.org/gcrypt/binary/sha1sum.c
DEBIAN_CHROOT=/home/root/debian
DEBIAN_DIST=wheezy

if [ -e $DEBIAN_CHROOT ]; then
  echo $DEBIAN_CHROOT exists already
  exit 1
fi

if [ -d /tmp/debootstrap-bin/ ]; then
  rm -r /tmp/debootstrap-bin/
fi

mkdir /tmp/debootstrap-bin/
cd /tmp/debootstrap-bin

wget -q $DEBIAN_MIRROR_URL/pool/main/c/cdebootstrap/cdebootstrap-static_$CDEBOOTSTRAP_PACKAGE_VERSION.deb

ar -x cdebootstrap-static_$CDEBOOTSTRAP_PACKAGE_VERSION.deb

tar xzOf data.tar.gz ./usr/lib/cdebootstrap/cdebootstrap_$CDEBOOTSTRAP_PACKAGE_VERSION.tar.gz > cdebootstrap_$CDEBOOTSTRAP_PACKAGE_VERSION.tar.gz

tar xzf cdebootstrap_$CDEBOOTSTRAP_PACKAGE_VERSION.tar.gz

wget -q $SHA1SUM_SOURCE_URL
cc -O3 -o sha1sum sha1sum.c

PATH=/tmp/debootstrap-bin/:$PATH ./cdebootstrap --allow-unauthenticated $DEBIAN_DIST $DEBIAN_CHROOT $DEBIAN_MIRROR_URL

rm -r $DEBIAN_CHROOT/dev/*
```