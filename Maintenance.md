Generates a random mirrorlist for the users and sort them by their current access time.

```bash
sudo pacman-mirrors --fasttrack
```

Generate cache list:

```bash
du -sh ~/.cache/*
```

Purge files not accessed in 100 days:

```bash
find ~/.cache/ -type f -atime +100 -delete
```

Report journal current size:

```bash
journalctl --disk-usage
```

Remove but recent entries by size or time:

```bash
journalctl --vacuum-size=50M
journalctl --vacuum-time=2weeks
```
