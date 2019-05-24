# Add to /etc/fstab

```
# external Crucial
UUID=f1807543-15c4-472a-897f-361ceaa2bcbd /crucialssd ext4 nofail,auto,noatime,rw,user,x-systemd.device-timeout=15 0
```

# make mountpoint

`sudo mkdir /crucialssd`

# (first time only) Bring it up

```
sudo mount -a
sudo swapon -a
```

Everything will mount on subsequent IPLs if the drive is connected at IPL time.