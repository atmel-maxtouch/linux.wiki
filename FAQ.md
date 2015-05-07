Frequently Asked Questions
==========================

#### Does the driver support older chips?

Our driver is generally chip-independent and fully backward compatible.
We have ported our driver into a range of Linux kernels

#### What is the plan for upstreaming the github driver to Linux mainline kernel?

We are currently working with the upstream Linux kernel maintainers to 
upstream our driver changes. For information about this, read the 
linux-input mailing list.

The current patch queue for mainline submission can be seen at:
https://github.com/dtor/input/compare/next...ndyer:for-dtor

#### Do you provide any tools to test your chips/driver?

Yes, we do provide a range of utilities that can be used in various
environments to perform numerous operations. Please refer to following
sections of this document for a brief overview of their features:

#### I see family ID mismatch. What should I do?

Following errors may mean that the configuration that is being used is
incompatible to the firmware loaded onto the chip:

* Family ID mismatch
* Varient ID mismatch

This situation generally arises when the user is using a config not
meant for this chip/firmware. Please ensure that the correct config is
being used.

#### I observe “I2C transfer failed” error messages. What could be the issue?

This problem could be due to any of following reasons, but not limited
to:

* Physical connection issue between the chip and the host. Make sure
  I2C and CHG line connections are OK.
* Host uses incorrect I2C address to access the chip. The correct 
  address can be found in the data sheet.

#### How does your driver handle firmware upgrades? Do I have to modify it to support a new firmware?

Our driver is firmware-independent – it does not need to be modified to
support a different firmware.

#### Can you provide me with a USB driver for maXTouch chips?

We recommend using the standard Linux USB hid-multitouch driver, see USB.

#### I observe “Interrupt triggered but zero messages”. What causes this issue?

The interrupt/CHG line is configured wrongly. You should enable CHG line
mode 1 and the RETRIGEN feature.

#### Does your driver support older Linux kernel versions?

The major API break is caused by the multitouch protocol handling.

The MT protocol B or "MT slots" was a performance improvement introduced
to stop the reporting of every bit of active touch state in every sync.
This works well with maXTouch because a touch message is only generated
when the touch state changes.

We have older branches for Linux v2.6.35 and v2.6.28 (before MT slots) 
which may be updated on customer request.

#### The driver in my system doesn't support the DebugInterface. Can I still use tool support?

You may be able to use the i2c-dev interface, see 
[mxt-app](https://github.com/atmel-maxtouch/mxt-app/blob/master/README.md#i2c-debug-interface)
