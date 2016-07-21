1. turn on bluetooth by `systemctl start bluetooth`
2. check by `systemctl status bluetooth`
3. go to cmdl `bluetoothctl`
4. `power on`
5. `agent on`
6. `default-agent`
7. `connect [MAC adress of the device]`
8. configure in pavucontrol

- in case of new device, use commands `scan on` and `pair`

## Troubleshooting
### Connection failed
- `sudo rfkill unblock bluetooth`
- `systemctl restart bluetooth`
- then again try to power on and connect