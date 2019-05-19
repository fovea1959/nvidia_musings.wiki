# in /etc/fstab

```
PARTUUID=84bbcb88-01  /boot           vfat    defaults,ro          0       2
PARTUUID=84bbcb88-02  /               ext4    defaults,ro,noatime  0       1
tmpfs           /tmp            tmpfs   nosuid,nodev      0       0
tmpfs           /var/log        tmpfs   nosuid,nodev      0       0
tmpfs           /var/tmp        tmpfs   nosuid,nodev      0       0
```
# in bashrc

```
# set variable identifying the filesystem you work in (used in the prompt below)
set_bash_prompt(){
    fs_mode=$(mount | sed -n -e "s/^\/dev\/.* on \/ .*(\(r[w|o]\).*/\1/p")
    PS1='\[\033[01;32m\]\u@\h${fs_mode:+($fs_mode)}\[\033[00m\]:\[\033[01;34m\]\
w\[\033[00m\]\$ '
}

alias ro='sudo mount -o remount,ro / ; sudo mount -o remount,ro /boot'
alias rw='sudo mount -o remount,rw / ; sudo mount -o remount,rw /boot'

# setup fancy prompt
PROMPT_COMMAND=set_bash_prompt
```
