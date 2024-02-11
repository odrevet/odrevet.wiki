# Init

```
chsh -s /bin/bash
xbps-install -Su
xbps-install -u xbps
xbps-install alsa-utils moc qemacs fzf
useradd -m -d /home/player -g audio player
qemacs /boot/config.txt # uncomment dtparam=audio=on
```

# Auto login

```
cp -R /etc/sv/agetty-tty1 /etc/sv/agetty-autologin-tty1
qemacs /etc/sv/agetty-autologin-tty1/conf
```

Auto log `player` user
```
GETTY_ARGS="--autologin player --noclear"
BAUD_RATE=38400
TERM_NAME=linux
```

Connection tty2 puis
```
rm /var/service/agetty-tty1
ln -s /etc/sv/agetty-autologin-tty1 /var/service
```

# .zshrc

```
alias  emacs=qemacs
mocp -S
bindkey -s '!' "zsh ~/fuzzy-playlist.sh\n"
```

# Play a stream

```
mocp -a http://relay2.bide-et-musique.com:9100
mocp -p
```

# Fuzzy search add to playlist


* ~/fuzzy-playlist.sh

```
mocp --clear
find /mnt -type f | fzf --multi --bind='ctrl-a:select-all' | xargs -d '\n' mocp -a
mocp --play

```

# Auto mount connected usb drive

In `/etc/fstab`

```
/dev/sda1 /mnt auto defaults,nofail 0 0
```

# bind a key to a script

To control mocp


Example, start server on s press
```
bindkey -s "s" "mocp -S"
```

## tts

To test: `mimic`

# Desactivate fs check

Prevent the system to run the rescue shell.
As the raspberry is shutdown by cutting power using a switch.

```
in /etc/fstab set last value to 0
```

# Sources

## Sound
https://docs.voidlinux.org/config/media/alsa.html
https://forums.raspberrypi.com/viewtopic.php?t=130099


## Auto login
https://wiki.voidlinux.org/voidlinux_en_all_2021-04/A/Automatic_Login_to_Graphical_Environment
