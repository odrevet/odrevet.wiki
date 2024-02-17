# Init

```
chsh -s /bin/bash
/bin/bash
xbps-install -u xbps
xbps-install alsa-utils moc qemacs fzf sox
useradd -m -g audio player -s /bin/bash
```

# enable audio

uncomment `dtparam=audio=on` in `/boot/config.txt`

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

Log onto tty2 using `chvt2` and do
```
rm /var/service/agetty-tty1
ln -s /etc/sv/agetty-autologin-tty1 /var/service
```

# Changes to /etc/fstab

## Auto mount connected usb drive

```
/dev/sda1 /mnt auto defaults,nofail 0 0
```

## Desactivate fs check

Prevent the system to run the rescue shell.
As the raspberry is shutdown by cutting power using a switch.
In `/etc/fstab` set last value to 0

# Fuzzy search add to playlist

With user `player`

`musics_list.txt` must be generated once, and when musics on drive are changed (see `.zshrc`)

* ~/fuzzy-playlist.sh

```
#!/bin/bash

truncat=$1
shuffle=$2

play -n synth 0.1 sine 340

echo "Enter music filter:"
read -r filter

musics=$(fzf -e --filter "$filter" < musics_list.txt)

musics=$(fzf -e --filter "$filter" < musics_list.txt)

if [ -z "$musics" ]; then
    echo "No match"
    exit
fi

mocp --stop
mocp --clear

if [[ -n $shuffle ]]; then
    musics=$(echo "$musics" | shuf)
else
    # sort alphabetically since fzf sort by length
    musics=$(echo "$musics" | sort)
fi

if [[ -n $truncat ]]; then
    musics=$(echo "$musics" | head -n "$truncat")
fi

echo "$musics"
echo "$musics" | xargs -d '\n' mocp -a
mocp --play
```

# .bashrc

```
cd ~

alias emacs=qemacs

if [ -z "$SSH_CLIENT" ]; then
    # Commands to run only for non-SSH interactive sessions

    amixer set 'Headphone' 100%

    # start music on console server
    mocp -S

    # play a beep sound
    play -n synth 0.1 sine 312

    #bind keys
    bind '"\022":"sh random-playlist.sh\n"'        # ctrl-r
    bind '"\002":"bash fuzzy-playlist.sh 12\n"'    # ctrl-b
    bind '"\023":"bash fuzzy-playlist.sh\n 12 1"'  # ctrl-s shuffle on
    bind '"\020":"sh poweroff.sh\n"'               # ctrl-p
    bind '"\e[5~":"mocp -f\n"'                     # page prev : play previous
    bind '"\e[6~":"mocp -r\n"'                     # page next : play next
fi
```

# .moc/config

```
SoundDriver = ALSA
ALSAStutterDefeat = yes
```
