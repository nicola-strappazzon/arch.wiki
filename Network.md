Display network information

```bash
nmcli
```

List wireless access points

```bash
nmcli c
```

Enable firewall [package Community: ufw]

```bash
ufw enable
```

Allow/deny all incoming traffic

```bash
ufw default [allow/deny]
```

Displays firewall status and rules

```bash
ufw status
```

Allows/deny incoming traffic on the specified port

```bash
ufw [allow/deny] [port]
```

Allows/deny incoming traffic from specified IP address

```bash
ufw [allow/deny] from [ip]
```

## NetworkManager

### VPN

Import VPN config:

```bash
nmcli connection import type openvpn file ~/Downloads/THN.ovpn
```

Set username:

```bash
nmcli connection modify THN +vpn.data username=ns
```

First connect to ask password:

```bash
nmcli connection up THN --ask
```
