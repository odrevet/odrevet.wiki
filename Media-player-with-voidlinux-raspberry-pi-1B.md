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
```

Edit `/etc/sv/agetty-autologin-tty1/conf` and change it to:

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

# readkeys.sh 

```
#!/usr/bin/env bash

interrupt_handler() {
    echo "Interrupt signal received"
    if [ -n "$SSH_CLIENT" ]; then
        exit 1
    fi
}

trap interrupt_handler INT TERM HUP QUIT SIGTSTP STOP

read_key() {
    if read -sN1 key; then
      while read -sN1 -t 0.001 ; do
        key+="${REPLY}"
      done
    fi
}

while read_key; do
  case "${key}" in
    $'\EOP') bash fuzzy-playlist.sh 32;;   # F1
    $'\EOQ') bash fuzzy-playlist.sh 32 1;; # F2
    $'p') mocp --play;;
    $'\020') sh poweroff.sh;; #ctrl-p
    $'s') mocp --stop;;
    $'b') bash play-bide.sh;;
    $'r') bash random-playlist.sh;;
    $'\E[A') mocp -r;;      # arrow up
    $'\E[B') mocp -f;;      # arrow down
    $'\E[C') mocp -k +10;;  # arrow right
    $'\E[D') mocp -k -10;;  # arrow left
    *) printf %q\\n "$key";;
  esac
done
```

# fuzzy-playlist.sh

Fuzzy search add to playlist (With user `player`)

`musics_list.txt` must be generated once, and when musics on drive are changed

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
    play -n synth 0.1 sine 200
    play -n synth 0.1 sine 200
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
# If not running interactively, don't do anything
[[ $- != *i* ]] && return

alias ls='ls --color=auto'
PS1='[\u@\h \W]\$ '

# prevent ctrl-s hang up
stty -ixon

cd ~


alias emacs=qemacs

if [ -z "$SSH_CLIENT" ]; then
    # Commands to run only for non-SSH session

    amixer set 'Headphone' 100%

    # start music on console server
    mocp -S

    # play a beep sound
    play -n synth 0.1 sine 312

    #bind keys
    #bind -x '"\C-r":"sh random-playlist.sh"'
    #bind '"\C-w":"bash fuzzy-playlist.sh 64 \n"'
    #bind '"\C-x":"bash fuzzy-playlist.sh 32 1 \n"'
    #bind -x '"\C-p":"sh poweroff.sh"'
    #bind -x '"\033[5~":"mocp -r"'   # page up
    #bind -x '"\033[6~":"mocp -f"'   # page down
    #bind -x '"\C-b":"bash play-bide.sh"'

    bash readkeys.sh
fi
```

# .moc/config

```
SoundDriver = ALSA
ALSAStutterDefeat = yes
```
