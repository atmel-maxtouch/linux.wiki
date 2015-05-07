Linux kernel HID over I2C driver
================================

Some maXTouch chips contain support for operating in HID over I2C mode.
This is enabled in hardware with the I2CMODE pin. The Linux kernel can
support this protocol directly, via the i2c-hid driver. This was added
in kernel v3.8 (Feb 2013).

It is enabled by the CONFIG\_I2C\_HID option.

There is some tool support via [mxt-app](https://github.com/atmel-maxtouch/mxt-app/blob/master/README.md#hidraw)
