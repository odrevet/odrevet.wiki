# Init

```
chsh -s /bin/bash
xbps-install -Su
xbps-install -u xbps
xbps-install alsa-utils moc qemacs fzf sox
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

Log onto tty2 then
```
rm /var/service/agetty-tty1
ln -s /etc/sv/agetty-autologin-tty1 /var/service
```

# Auto mount connected usb drive

In `/etc/fstab`

```
/dev/sda1 /mnt auto defaults,nofail 0 0
```

# Desactivate fs check

Prevent the system to run the rescue shell.
As the raspberry is shutdown by cutting power using a switch.

```
in /etc/fstab set last value to 0
```

# Fuzzy search add to playlist

## Interactive mode
~/fuzzy-playlist.sh

```
mocp --clear
find /mnt -type f | fzf --multi -e --bind='ctrl-a:select-all' | xargs -d '\n' mocp -a
mocp --play

```

## Interacrive mode with cache

Add in .zshrc: 

```
find /mnt > musics_list.txt
```

~/fuzzy-playlist.sh

```
mocp --clear
fzf --multi -e --bind='ctrl-a:select-all' < musics_list.txt | head -n 99 | xargs -d '\n' mocp -a
mocp --play
```

## from input
```
play -n synth 0.1 sine 340

echo "Enter music filter:"
read -r filter

mocp --clear
fzf -e --filter "$filter" < musics_list.txt | head -n 64 | xargs -d '\n' mocp -a
mocp --play
```

# bind a key to a script

```
bindkey -s '!' "zsh ~/fuzzy-playlist.sh\n"
```

# .zshrc

```
alias  emacs=qemacs    
amixer set 'Headphone' 100%

# start music on console server
mocp -S


# cache music list
find /mnt -type f -name "*.mp3" -o -name "*.ogg" -o -name "*.flac" > musics_list.txt

# play a beep sound
play -n synth 0.1 sine 340

#bind keys
bindkey -s '!' "zsh ~/fuzzy-playlist.sh\n"
bindkey -s '*' "zsh ~/fuzzy-dir-playlist.sh\n"
bindkey -s '?' "zsh ~/random.sh\n"
```

# Sources

## Sound
https://docs.voidlinux.org/config/media/alsa.html
https://forums.raspberrypi.com/viewtopic.php?t=130099


## Auto login
https://wiki.voidlinux.org/voidlinux_en_all_2021-04/A/Automatic_Login_to_Graphical_Environment
