Execute command as root

```bash
sudo [command]
```

Empty password cache

```bash
sudo -k
```

Change user password

```bash
passwd username
```

Change owner and group of file

```bash
chown [owner]:[group] -c [file]
```

Change file permissions

```bash
chmod [permissions] -c [file]
```

Set permissions in octal mode: 4(read) 2(write) 1(execute)

Example: 755 read-write-execute for owner and read-execute for group and others

Display files and permissions [of directory]

```bash
ls -lh [dir]
```
