Welcome to the wifi-connect wiki!

## Prereqs
* NetworkManager with wifi
  * For Alpine: networkmanager, networkmanager-wifi, `setup-devd udev`, wpa_supplicant
* iw for scanning
* dbus
* dnsmasq installed but not enabled https://github.com/balena-os/wifi-connect/issues/341
## Notes
On Alpine Linux you get this error:
`Cannot get the NetworkManager service state`
This is just from wifi-connect trying to check if NetworkManager service is running in systemd and starting it if not. Since OpenRC does not use D-Bus for service management, it doesn't work on Alpine. We already know the network manager service is running, so you can ignore the message.