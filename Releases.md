atmel_mxt_ts Release History
============================

#### maxtouch-20150730

Changes since maxtouch-20140501
 * Merge upstream change
   * Use ABS_MT_DISTANCE for hover reporting
   * Combine T9 and T100 init functions
 * Improve reporting of stylus buttons
 * Add support for ACPI
 * Remove "Interrupt triggered but zero messages" warning
 * Remove "Must have reset GPIO to use regulator support" debug
 * Numerous other minor fixes
 * Full changelog: <https://github.com/atmel-maxtouch/linux/compare/maxtouch-v3.14-20150501...atmel-maxtouch:maxtouch-v3.14-20150730>

maxtouch-v3.14 files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20150501/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20150501/include/linux/platform_data/atmel_mxt_ts.h
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20150501/include/dt-bindings/input/atmel_mxt_ts.h

---
#### maxtouch-20150501

Changes since maxtouch-20140619
 * Fix issue with edge triggering and probe when finger already down
 * Update bootloader code to make it fully interrupt driven
 * Update config CRC calculation for chips with T71
 * Fix bug in debug output for T100
 * Update device tree documentation
 * Improve handling of hover and other touch types
 * Merge upstream changes
 * Numerous other minor fixes
 * Full changelog: <https://github.com/atmel-maxtouch/linux/compare/maxtouch-v3.14-20140619...maxtouch-v3.14-20150501>

maxtouch-v3.0 files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20150501/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20150501/include/linux/platform_data/atmel_mxt_ts.h
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20150501/include/dt-bindings/input/atmel_mxt_ts.h

maxtouch-v3.10 files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.10-20150501/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.10-20150501/include/linux/platform_data/atmel_mxt_ts.h
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.10-20150501/include/dt-bindings/input/atmel_mxt_ts.h

maxtouch-v3.14 files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20150501/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20150501/include/linux/platform_data/atmel_mxt_ts.h
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20150501/include/dt-bindings/input/atmel_mxt_ts.h

---
#### maxtouch-20140619

Changes since maxtouch-v3.0-20140316
 * Add device tree support
 * Fix bug with regulator initialisation (vdd being checked instead of avdd)
 * Fix error with endian conversion in reading t9 resolution
 * Allow input name to be specified in platform data
 * Use async firmware load interface. Driver need not be compiled as module to use config load support
 * Add early suspend patch (maxtouch-v3.0 only)
 * Add sysfs node for config checksum
 * Various small bug fixes
 * Full changelog: <https://github.com/atmel-maxtouch/linux/compare/maxtouch-v3.0-20140316...maxtouch-v3.0-20140619>

maxtouch-v3.0 files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20140619/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20140619/include/linux/i2c/atmel_mxt_ts.h

maxtouch-v3.14 files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20140619/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.14-20140619/include/linux/i2c/atmel_mxt_ts.h

Errata
 * In case of info block CRC mismatch, "calculated= read=" values are swapped

---
#### [maxtouch-v3.0-20140316](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20140316)

Changes since maxtouch-v3.0-20130628:
 * Fix bug in mem_access_write routine
 * Fix completion bugs in regulator handling and increase delay on regulator enable before listening to CHG line
 * Fix completion-related bugs in CRC handling
 * Fix timeout bug with T6 CRC detection when CRC already known
 * Various updates for upstreaming
   * Reformat multiline comments
   * Improve use of brackets in ternary expressions
   * Reduce debug level of some messages
 * Full changelog: <https://github.com/atmel-maxtouch/linux/compare/maxtouch-v3.0-20130628...maxtouch-v3.0-20140316>

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20140316/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20140316/include/linux/i2c/atmel_mxt_ts.h

Errata:
 * In case of info block CRC mismatch, "calculated= read=" values are swapped

---
#### [maxtouch-v2.6.38-20131029](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.38-20131029)

Port 2.6.35 driver to v2.6.38:
 * Use MT protocol A input reporting to be compatible with Android 2.2

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.38-20131029/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.38-20131029/include/linux/i2c/atmel_mxt_ts.h

Errata:
 * debug in proc_t9_messages causes compile warning

---
#### [maxtouch-v3.0-20130628](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20130628)

Changes since maxtouch-v3.0-20130524:
 * Implement faster sysfs interface for MSG debug output
 * Fix bug with bootloading failing at end of process on 2952T
 * Fix dmesg family/variant output bug
 * Fix bug with bootloading if chip in APP_CRC_FAIL mode
 * Fix bugs in config upgrade/downgrade
 * Fail probe if info block CRC zero
 * Various minor non-functional changes relating to upstreaming work

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130628/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130628/include/linux/i2c/atmel_mxt_ts.h

---
#### [maxtouch-v3.0-20130524](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20130524)

Changes since maxtouch-v3.0-20130503:
 * Only warn when config CRC does not match
 * Fix bugs with upgrading/downgrading configuration
 * Fix RETRIGEN workaround support

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130524/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130524/include/linux/i2c/atmel_mxt_ts.h

---
#### [maxtouch-v3.0-20130503](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20130503)

Changes since maxtouch-v3.0-20121214:
 * Fix to T100 tool type
 * Bootloader address fix
 * Ignore CHG line errors after bootloading
 * Allow missing objects when downgrading firmware

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130503/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130503/include/linux/i2c/atmel_mxt_ts.h

---
#### [maxtouch-v3.0-20130412](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20130412)

Changes since maxtouch-v3.0-20130412:
 * Add regulator support
 * Add T100 support
 * Merge patches from Chromium project
 * Use completions for bootloader CHG line detection and reset, improving performance
 * Remove read_chg()
 * To update firmware, must echo firmware name to update_fw
 * Must set cfg_name in platform data to update config on probe
 * Can update configuration after probe, echo config name to update_cfg
 * Check family/variant IDs in config update
 * T15 now configured via platform data
 * Add support for mapping T19 GPIO to keys
 * Improve RETRIGEN/IRQ handling
 * Use inlines rather than #defines for instances/size
 * Remove mxt_device_state
 * Improve suspend handling
 * Improve error handling for I2C failures
 * Handle bootloader addresses for mXT1188S/mXT1664S automatically
 * Suppress multiple CFGERR dmesg output
 * Numerous cleanups for upstream submission
 * Remove EARLY_SUSPEND support

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130412/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20130412/include/linux/i2c/atmel_mxt_ts.h

Notes:
 *  T18 CTRL should be configured with CHG in Mode 1, level triggering is recommended, however RETRIGEN should be enabled if edge triggering is used

Errata:
 * Flash from probe in bootloader mode does not work
 * Can no longer set input_name from platform data

---
#### [maxtouch-v3.0-20121214](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20121214)

Changes since maxtouch-v3.0-16-Oct-2012:
 - Check Information Block CRC on probe
 - Support for passive stylus
 - Reset slot state on suspend
 - Disable ISR in suspend
 - Remove little-used pause_driver interface
 - Merge a large number of patches from upstream from Daniel Kurtz
 - Always dump unhandled messages to dmesg
 - Always use IRQF_ONESHOT flag

Files:
  *  https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20121214
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20121214/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20121214/include/linux/i2c/atmel_mxt_ts.h

Notes:
  *  T18 CTRL should be configured with CHG in Mode 1, level triggering is recommended, however RETRIGEN should be enabled if edge triggering is used
  *  For mXT1664S/mXT1188S, use `#define BOOTLOADER_1664_1188 1`
  *  On Android, MAX_SLOTS in InputReader.cpp should be updated from 32 to 34 if using Active Stylus

Known issues:
  * Driver does not handle chip in bootloader mode on probe correctly

---
#### [maxtouch-v2.6.35-13-Nov-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.35-13-Nov-2012)
  * Fix occasional crash on probe

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-13-Nov-2012/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-13-Nov-2012/include/linux/i2c/atmel_mxt_ts.h

Notes:
  *  T18 CTRL should be configured with CHG in Mode 1, level triggering is recommended, however RETRIGEN should be enabled if edge triggering is used
  *  IRQF_ONESHOT should be enabled in irqflags

Known issues:
 * dmesg output occasionally reports following benign messages:
  * Interrupt triggered but zero messages
  * Unexpected invalid message
 * Bug in T9 message decoding (can provide fix)

---
#### [maxtouch-v3.0-16-Oct-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-16-Oct-2012)

Changes since maxtouch-v3.0-4-Sep-2012:
  * Handle different T5 DMA read behaviour on mXT224
  * Fix typo in 1664 bootloader #ifdef
  * Fix bug with pause_driver
  * Use else in input status handling rather than separate if
  * Add input_sync for non-T44 input handling
  * Fix a couple of indentation problems

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-16-Oct-2012/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-16-Oct-2012/include/linux/i2c/atmel_mxt_ts.h

Notes:
  *  T18 CTRL should be configured with CHG in Mode 1, level triggering is recommended, however RETRIGEN should be enabled if edge triggering is used
  *  IRQF_ONESHOT should be enabled in irqflags
  *  For mXT1664S/mXT1188S, use `#define BOOTLOADER_1664_1188 1`

---
#### [maxtouch-v2.6.35-15-Oct-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.35-15-Oct-2012)

Backport of maxtouch-v3.0-4-Sep-2012:
  * Import protocol-A touch event reporting from maxtouch-v2.6.35-23-Jan-2012
  * Optimise touch event reporting code
  * Remove active stylus support

Files:
  *  https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.35-15-Oct-2012
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-15-Oct-2012/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-15-Oct-2012/include/linux/i2c/atmel_mxt_ts.h

Notes:
  *  T18 CTRL should be configured with CHG in Mode 1, level triggering is recommended, however RETRIGEN should be enabled if edge triggering is used
  *  IRQF_ONESHOT should be enabled in irqflags

Known issues:
  * dmesg output occasionally reports following benign messages:
    * Interrupt triggered but zero messages
    * Unexpected invalid message

---
#### [maxtouch-v3.0-4-Sep-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-4-Sep-2012)
  * Disabled configuration file CRC check if info block CRC does not match
  * Fix bug in key array support
  * Increased delay in bootloader CHG line handling

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-4-Sep-2012/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-4-Sep-2012/include/linux/i2c/atmel_mxt_ts.h

Notes:
  *  T18 CTRL should be configured with CHG in Mode 1, level triggering is recommended, however RETRIGEN should be enabled if edge triggering is used
  *  IRQF_ONESHOT should be enabled in irqflags
  *  for mXT1664S/mXT1188S, use "#define BOOTLOADER_1164_1188 1" at top of driver

Errata:
  * pause_driver is broken in this release

---
#### [maxtouch-v3.0-16-Aug-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-16-Aug-2012)

  *  Add support for T44 Message Count DMA reads
  *  Add T63 Active Stylus support
  *  Add T15 Key array support
  *  Add reporting of orientation/vector
  *  Add reporting of pressure
  *  Support both level and edge triggering interrupt
  *  Speed up MSG handling on non-T44 devices by doing adaptive multi-MSG reads
  *  Check CRC of configuration file before downloading
  *  Display debug messages from T48 Noise Suppression
  *  Display debug messages from T42 Touch Suppression
  *  Updated touch reporting optimised for MT protocol B/Android ICS
  *  Fix numerous bootloader bugs and improve performance by handling CHG line correctly
  *  Allow configuration of input device name through platform data
  *  Add i2c retries (will now work on mXT1386 without additional retry patch)
  *  Remove chip-specific code in reset handling
  *  Add error message to detect firmware file in .enc format
  *  Recover from device in bootloader mode on probe
  *  Read object table and information block in single i2c transactions
  *  Remove static #define for MSG length
  *  Add version/build sysfs entries
  *  Numerous other small improvements and bugfixes

Files:
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-16-Aug-2012/drivers/input/touchscreen/atmel_mxt_ts.c
  *  https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-16-Aug-2012/include/linux/i2c/atmel_mxt_ts.h

Notes:
  *  T18 CTRL should be configured with CHG in Mode 1, level triggering is recommended, however RETRIGEN should be enabled if edge triggering is used
  *  IRQF_ONESHOT should be enabled in irqflags
  *  mXT1188S uses different bootloader addressing and requires a minor patch to enable firmware upgrade

---
#### [maxtouch-v2.6.28-9-Feb-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.28-9-Feb-2012)

Backport of maxtouch-v2.6.35-7-Feb-2012:
 * Address API differences in 2.6.28
 * Rework touch event handling for single touch
 * Fix small bugs with newlines in dmesg output

Files:
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.28-9-Feb-2012/drivers/input/touchscreen/atmel_mxt_ts.c
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.28-9-Feb-2012/include/linux/i2c/atmel_mxt_ts.h

Known issues:
 * Driver initialisation can fail if touches are present on startup - http://code.google.com/p/chromium-os/issues/detail?id=22220
 * Firmware upgrade can fail close to completion, this is suspected to be due to CHG line handling

---
#### [maxtouch-v2.6.35-7-Feb-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.35-7-Feb-2012)
 * Improvements in I2C handling in bootloader code
 * Better error handling in bootloader
 * Add a warning if MXT_MAX_FINGERS is exceeded
 * Various patch cleanups for upstream submission

Files:
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-7-Feb-2012/drivers/input/touchscreen/atmel_mxt_ts.c
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-7-Feb-2012/include/linux/i2c/atmel_mxt_ts.h

Known issues:
 * MXT_MAX_FINGER should be updated appropriately for the chip being used (set to maximum number of touches * number of T9 instances)
 * Driver initialisation can fail if touches are present on startup - http://code.google.com/p/chromium-os/issues/detail?id=22220
 * Firmware upgrade can fail close to completion, this is suspected to be due to CHG line handling

---
#### [maxtouch-v3.0-27-Jan-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-27-Jan-2012)
 * Improvements in I2C handling in bootloader code
 * Better error handling in bootloader
 * Add a warning if MXT_MAX_FINGERS is exceeded
 * Various patch cleanups for upstream submission

Files:
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-27-Jan-2012/drivers/input/touchscreen/atmel_mxt_ts.c
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-27-Jan-2012/include/linux/i2c/atmel_mxt_ts.h

Known issues:
 * MXT_MAX_FINGER should be updated appropriately for the chip being used (set to maximum number of touches * number of T9 instances)
 * Driver initialisation can fail if touches are present on startup - http://code.google.com/p/chromium-os/issues/detail?id=22220

---
#### [maxtouch-v2.6.35-23-Jan-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.35-23-Jan-2012)
 * Report pressure information from the driver
 * Handle suppress messages properly
 * Fix a small bug in resolution handling
 * Fix a coding error which prevented the chip going into deep sleep mode
 * Improve failure detection in read_message_reportid
 * Changed default permissions on sysfs interface to be root only
 * Remove duplicate output from debug_enable
 * Some small improvements in debugging output

Files:
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-23-Jan-2012/drivers/input/touchscreen/atmel_mxt_ts.c
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-23-Jan-2012/include/linux/i2c/atmel_mxt_ts.h

---
#### [maxtouch-v3.0-20-Jan-2012](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-20-Jan-2012)
 * Handle suppress messages properly
 * Fix a small bug in resolution handling
 * Fix a coding error which prevented the chip going into deep sleep mode
 * Improve failure detection in read_message_reportid
 * sysfs interface improvements
   * Generalised error checking in mem_access
   * Derive correct size for mem_access file
   * Return error codes from failed writes to pause_driver and debug_enable
   * Changed default permissions to be root only
 * Fix minor bugs
   * Remove duplicate I2C address pair
   * Numerous small improvements in debugging output and code formatting

Files:
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20-Jan-2012/drivers/input/touchscreen/atmel_mxt_ts.c
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v3.0-20-Jan-2012/include/linux/i2c/atmel_mxt_ts.h

---
#### [maxtouch-v2.6.35-22-Dec-2011](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.35-22-Dec-2011)
 * Previous 2.6.35 work
 * Address numerous revision comments
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-22-Dec-2011/drivers/input/touchscreen/atmel_mxt_ts.c
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-22-Dec-2011/include/linux/i2c/atmel_mxt_ts.h

---
#### [maxtouch-v2.6.35-24-Nov-2011](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v2.6.35-24-Nov-2011)
 * Previous 2.6.35 work + raw config improvements
 * Tested on mXT143E

Files:
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-24-Nov-2011/drivers/input/touchscreen/atmel_mxt_ts.c
 * https://github.com/atmel-maxtouch/linux/blob/maxtouch-v2.6.35-24-Nov-2011/include/linux/i2c/atmel_mxt_ts.h

---
#### [maxtouch-v3.0-23-Nov-2011](https://github.com/atmel-maxtouch/linux/commits/maxtouch-v3.0-23-Nov-2011)
 * Linux mainline driver as of v3.0
 * Add backported patches from Linux mainline post v3.0
 * Add debug interface
 * Improve configuration handling
 * Improve bootloading
 * Improve power management
 * Better error reporting
 * Numerous other small bug fixes
 * Tested on mXT143E and mXT224E
