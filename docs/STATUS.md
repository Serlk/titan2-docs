<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# What works: mainline Linux on the Unihertz Titan 2

[Русская версия](STATUS.ru.md) · Installing: [INSTALL-LINUX.md](INSTALL-LINUX.md) ·
Building: [BUILD-LINUX.md](BUILD-LINUX.md)

State of **2026-11-27**: kernel 7.2 (titan2-linux, branch `titan2`), DT variant `all`, Alpine
v3.24, tested on one phone (Titan 2, firmware V01.00.14, crDroid 16 as the Android side).
"Works" means it was used on that phone; it does not mean it was tested in every situation.

**Works** · **Partly**: works with limits, or only parts were tested · **Not yet** · **Not tested**: may work, nobody has tried

## Phone functions

| function | state | notes |
|---|---|---|
| VoLTE calls, outgoing and incoming | **Works** | through ModemManager (our `mtk-ccci` plugin), AMR-WB, audio both ways through the earpiece and the microphone; IMS set up by the plugin. Both SIMs at once: each SIM is its own ModemManager modem (signal, registration, calls, SMS); an incoming call on one SIM while the other has a call is rejected (DSDS). Not tested: emergency calls, calls after every kind of cold boot, incoming on SIM 2, the DSDS rejection, loudspeaker in a call |
| Calls without LTE (2G/3G, CSFB) | **Not tested** | |
| SMS | **Works** | receiving and sending; messages also arrive while the phone sleeps (the modem's new-SMS indication wakes it). SMS on SIM 2 are not read yet |
| MMS | **Not yet** | |
| Mobile data | **Works** | LTE through NetworkManager, about 17-36 Mbit/s measured, also right after waking from sleep; network preference 5G/LTE first (5G not verified on the air). IPv4 only; data is on SIM 1 (SIM 2 data is off by default and not tested). Both SIMs attach to LTE and register IMS from a cold start; a bad record the modem once wrote into its NVRAM working copy prevented that, and the modem service now checks that copy before every start (`t2-modem-nvcheck`) |
| Waking up for a call or SMS while asleep | **Works** | an incoming VoLTE call was taken while the phone was asleep; SMS arrive while asleep. Ringing and the call screen over the lock screen depend on the desktop |

## Connectivity

| function | state | notes |
|---|---|---|
| Wi-Fi | **Works** | 2.4 and 5 GHz, WPA2, NetworkManager, connects at boot, survives sleep; the firmware wake filter lets the phone sleep on a Wi-Fi network and wakes it for traffic to it (ping, SSH). Programs of the desktop session can request Wi-Fi scans as a normal user (a polkit rule for group `netdev`; add the user to `netdev`). Hotspot not tested |
| Bluetooth | **Partly** | power on, scanning. The driver is loaded by hand (`modprobe btmtkbgf`); headsets (A2DP/HFP) not verified |
| USB | **Works** | device mode: network (172.16.42.1) and serial console. Unplugging the cable now ends the gadget session in the kernel, so the phone can sleep after a USB session (sleep after unplugging not yet verified on the phone). USB host (OTG) is not enabled |
| Firewall | **Works** | ufw (`t2-firewall` in titan2-tools): nothing is reachable from the mobile network or any Wi-Fi; only SSH from the PC over the USB link by default (`T2_FW_SSH_FROM` adds your own Wi-Fi network) |
| NFC, infrared | **Not yet** | |

## Display, input, sound

| function | state | notes |
|---|---|---|
| Main display | **Works** | 1440x1440 command-mode DSI panel with mediatek-drm, backlight, on/off (DPMS). The display now works behind the IOMMU from the first frame and the display power domain is switched off in sleep, with the picture back after waking; `all-fb` keeps the bootloader framebuffer as a fallback |
| GPU | **Works** | Mali-G615 with panthor; hardware rendering (OpenGL ES with panfrost, Vulkan with panvk) needs our Mesa 26.3 build from titan2-tools (`scripts/build-mesa.sh`; 26.3 is the first Mesa release with this GPU); without it, CPU rendering (llvmpipe). Smoother frames by default: a GPU frequency floor, in-fences for niri (`syncobj`), GTK 4 on Vulkan (panvk) with OpenGL ES as the fallback |
| Keyboard, touchscreen, keyboard touchpad | **Works** | The touchscreen is multitouch since 2026-11-27: two and more fingers at once, pinch works (before, only one contact was reported). Sym and Fn reach Wayland as KEY_PROG3/KEY_PROG4; no Esc key on the hardware. Keyboard backlight: LED `white:kbd_backlight` (brightness 0-100, 0 switches the PWM and its clocks off) |
| Buttons, vibration | **Works** | power, volume, side keys; vibration motor |
| Loudspeaker, earpiece, microphone | **Works** | loudspeaker needs `frsm-spk1.bin` from your phone (INSTALL-LINUX.md section 9); earpiece and microphone are used in calls |
| Headset over USB-C | **Not yet** | |
| Rear (second) display | **Not yet** | |
| Notification LED | **Not yet** | |

## Power

| function | state | notes |
|---|---|---|
| Battery level | **Works** | SH366100 fuel gauge: percentage, current, voltage, temperature |
| Charging | **Works** | USB PD chargers (9 V contract, up to 1.5 A input) and USB-A chargers, PC ports with BC1.2 detection; up to 2.05 A into the battery with a charge voltage of 4.45 V, the factory values (DT `all`); charging also in sleep (500 mA). Battery temperature window 5-45 °C with a reduced current below 15 °C |
| Sleep (s2idle) | **Partly** | enters and resumes reliably, wakes on RTC alarm, modem and Wi-Fi; `t2-powerd` puts the phone to sleep and wakes it. Since 2026-11-27 the published kernel has the deep-sleep defaults (suspend through the system-suspend path, unused clocks gated, unused PLLs off): in a first, short test (seven sleeps) the deepest state (26 MHz clock and vcore off) was reached for 74-83 % of the sleep time, with no aborted suspend. Short test only; the standby current with this kernel has not been measured yet |
| Battery guard | **Not tested** | `t2-powerd` runs hooks at 15 % and 5 % and powers the phone off at 2 % (after two readings in a row) while discharging; tested on a PC with a simulated battery only |
| CPU frequency and thermal | **Works** | eight cores up to 2.5 GHz, thermal zones, CPU idle states |

## Sensors, camera, location, security

| function | state | notes |
|---|---|---|
| Accelerometer, light, proximity | **Works** | through the sensor hub and iio-sensor-proxy (`monitor-sensor`); the calibration records of the Android install are loaded into the hub at boot (titan2-tools package `titan2-sensors`: gyroscope, accelerometer and magnetometer corrected; values the hub learns are kept on Linux, the Android partition is only read). Screen rotation follows the accelerometer; automatic brightness works but its curve still needs tuning; the screen turns off at the ear during calls |
| Cameras | **Works** ([titan2-camera](https://github.com/Serlk/titan2-camera)) | all three (IMX766, Hi-847, S5KGD1SP); photos with GNOME Snapshot, qcam, `cam`, contrast autofocus on both rear cameras; the GPU software ISP is the default and keeps 1080p at 30 fps; Snapshot records H.264/MP4 1080p30 with sound through the software encoder (the one-minute acceptance run is still open). The camera kernel series carries streaming fixes of the JPEG encoder (MJPEG), not tested yet. No hardware video encoder yet. Since 2026-11-27 the hardware ISP path (RAW/YUV engines) is on the default `all` entry (`-raw` is the same and stays as an alias): with request dumps captured on your own phone libcamera picks the hardware ISP there for the main camera (auto exposure, about 28 fps, GNOME Snapshot); without them the main camera stays on the software ISP. Every ISP setting (colour, white balance) is frozen in the captured request (titan2-camera README, "Hardware ISP replay") |
| GNSS | **Works** ([titan2-gnss](https://github.com/Serlk/titan2-gnss)) | fixes with many satellites, position through GeoClue, A-GPS data download. Time to first fix not measured; the speed value was wrong in the last test |
| Fingerprint | **Partly** ([titan2-fingerprint](https://github.com/Serlk/titan2-fingerprint)) | the TEE and the HALs run; with the patched bionic_translation (r108) a touch reaches the HAL, enrollment completes and enrolled fingers match. The daemon keeps one HAL session and one authentication across touches and follows the sensor's lockout; an optional PAM package gives lock-screen stacks (PIN = account password with faillock, fingerprint through fprintd). On the phone a desktop's lock screen on these stacks unlocks with the PIN and with the finger, also **with the screen off**: with the phone asleep a touch of an enrolled finger wakes and unlocks it and the panel comes on (t2-fpd's hold mode, the default since titan2-fingerprint 0.5); vibration feedback is left to the desktop. Still open: the counted acceptance runs on the phone (20 screen-off attempts, the match rate of the open session); the battery cost of the screen-off unlock is not measured |
| Hardware video decode/encode | **Not yet** | |

## Storage and system

| function | state | notes |
|---|---|---|
| UFS storage | **Works** | read-write on the `linux` partition only; every other partition is read-only with a lock root cannot lift |
| Dual boot with Android | **Works** | the titan2-boot menu: Android, recovery (TWRP), power-off charging, Linux from `boot_a` and from the `linux` partition |
| Kernel updates | **Works** | `linux-update.sh` from the PC, with the previous kernel kept as a menu entry |
| Desktop | **Partly** | niri runs on the GPU; our own desktop environment is being developed and is not published; other Wayland compositors are untested |
| Android apps | **Partly** | Android Translation Layer with our patches (titan2-tools `tools/atl`), rendering on the GPU. On the phone Gravity Defied starts and renders (an earlier ATL build); on the PC VM bench GLES apps, touch and keys, verified APK installs and updates, typing in the F-Droid Editor app and TLS downloads work. Not yet: the F-Droid client itself, Google services/microG, cameras, notifications. No APKs or Google components are distributed |

## Known issues

- Deep sleep with the new kernel: short test only, the standby current has not been measured yet
  (see above).
- GNSS: after boot, the first start of the location engine service can loop on a chipset check
  and never open its socket; a second start (`rc-service t2-mnld restart`) works. Seen on several
  boots; being investigated.
- After a modem exception the kernel now powers the modem off and reports it (uevent
  `MODEM_STATE=exception`; not tested yet: no exception has happened with this kernel), but the automatic restart in user space is not published yet: after
  a failed modem start or an exception, `rc-service t2-modem restart` or a reboot brings it back.
- SMS: messages to SIM 2 are not read.
- Bluetooth driver not loaded automatically; Bluetooth and Wi-Fi together at boot are not
  verified.
- The menu shows only the first entries of `extlinux.conf` (12 or more, depending on the
  titan2-boot version).
- Logs (`dmesg`, `mmcli`) contain your serial number, IMEI and MAC addresses.
