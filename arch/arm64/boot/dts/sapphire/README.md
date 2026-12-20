# Xiaomi sapphire

This package uses the OpenDuet RAM path and the USB diagnostics loader. The two CPU groups
have affinities 0..3 and 0x100..0x103. The first four are efficiency cores. There is no
writable storage section and no enabled board driver. See device/xiaomi/sapphire/README.md
for the evidence, build command, watchdog limits and the separate virtual XNU target.
