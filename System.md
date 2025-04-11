Display kernel version

```bash
uname -r
```

Display long kernel version

```bash
uname -a
```

Report file system disk space usage

```bash
df [/] [/home]
sudo btrfs filesystem usage -h [/]
```

Display system tasks

```bash
top
htop
```

Display system information

```bash
inxi --admin --verbosity=7 --filter --width
```

Display a tree of processes

```bash
pstree
```

Switch to tty

```console
    Ctrl+Alt+F1
    Ctrl+Alt+F2
    Ctrl+Alt+F3
    Ctrl+Alt+F4
    Ctrl+Alt+F5
    Ctrl+Alt+F6
```

Switch to the X session

    Ctrl+Alt+F7

Start a unit

```bash
systemctl start unit
```

Stop a unit

```bash
systemctl stop unit
```

Check status of a unit

```bash
systemctl status unit
```

Enable a unit

```bash
systemctl enable unit
```

Disable a unit

```bash
systemctl disable unit
```

Restart a unit

```bash
systemctl restart unit
```

Shut down the system

```bash
poweroff
```


Restart the system

```bash
reboot
```
