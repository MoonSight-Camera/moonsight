MoonSight is a Linux operating system for IP cameras and vision devices,
based on the OpenWrt Project.
You can install any software you need using the built-in `apk` package manager.

**Goal of this project:** Replace proprietary vendor SDKs and binary blobs with clean, upstream-ready drivers in modern mainline Linux (V4L2, ALSA, mac80211) without legacy out-of-tree forks.


# Why MoonSight?

• True Mainline Kernel: No proprietary vendor blobs (libimp, tx-isp, or legacy kcompat wrappers). Hardware support is written cleanly for upstream Linux and modern U-Boot.

• Any Camera, Any Era: From classic 2010-era ARM/MIPS cameras to modern SoCs with integrated NPUs — one unified architecture across diverse hardware.

• Full Package Ecosystem (apk): Powered by OpenWrt's package manager, giving you instant access to thousands of up-to-date tools (v4l-utils, ffmpeg, mediamtx, wireguard, wpa_supplicant, and more) without rebuilding the entire firmware.

## License

MoonSight is licensed under GPL-2.0
