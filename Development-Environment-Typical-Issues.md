When redploying droplets you'll run into issues with dnf or yum udpate

```
dnf update rpm
```

then

```
dd if=/dev/zero of=/mnt/2GB.swap count=2048 bs=1024K
mkswap /mnt/2GB.swap
chmod 600 /mnt/2GB.swap
swapon /mnt/2GB.swap
```

```
yum update -y
```