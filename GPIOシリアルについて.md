最新のRasbianにおいて

Version:November 2016

Release date:2016-11-25

Kernel version:4.4



GPIOのシリアルをmini-uartから切り替える操作を行うとカーネルパニックを起こす事が分かっています

以下が操作内容になります

1./boot/config.txtを編集する

末尾にこの行を追記

`dtoverlay=pi3-miniuart-bt`


2./boot/cmdline.txtを編集する

内容を書き換え

`otg.lpm_enable=0 rpitestmode=1 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait quiet splash plymouth.ignore-serial-consoles`
