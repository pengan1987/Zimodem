# Zimodem modified for XIAO ESP32-C3

This fork of Zimodem is modified from original Zimodem code to use Seeed XIAO ESP32-C3 as slip Wifi adapter to provide SLIP connection for DOS/Windows PC

- The pin arrangment in `zimodem.ino` was modified to match XIAO ESP32-C3
- The `zslipmode.h` and `zslipmode.ino` was modified to use `LOCK_TCPIP_CORE` in newer ESP32 library

The `pc_script` folder provide two example scripts, one for Windows 3.x with Trumpt Winsock, and another is modified Mark Crossley null modem inf driver for Windows 9x (current only Windows 98 tested), for Windows 98, just setup a SLIP dial up profile with phone number `5517545`, use static IP address same to ESP32 and turn off all flow control and login it will connect to your WLAN.