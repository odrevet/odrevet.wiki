# Goal

Create a music player using a raspberry pi.

it's designed so the screen is optional.  

# Init

* Set shell to bash
* Install packages
** alsa-utils: sound driver
** moc: music player using the console
** fzf: fuzzy search for musics to play
** sox: play bip sounds to inform the user when the system is up or when to type
** mimic: text to speech used to read how musics found and other information's
* qemacs: lightweight text editor for maintenance (personal preference)
* Create a user named `player` to play with unprivileged rights

```
chsh -s /bin/bash
/bin/bash
xbps-install -u xbps
xbps-install alsa-utils moc qemacs fzf sox mimic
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
    $'\EOP'|$'\E[[A') bash fuzzy-playlist.sh 32;;
    $'\EOQ'|$'\E[[B') bash fuzzy-playlist.sh 32 1;;
    $'p') mocp --play;;
    $'\020') sh poweroff.sh;; #ctrl-p
    $'s') mocp --stop;;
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

`musics_list.txt` must be generated once, and when musics on drive are changed:  
```
find /mnt -type f \( -name "*.mp3" -o -name "*.ogg" -o -name "*.flac" -o -name "*.it" -o -name "*.xm" -o -name "*.wav" \) > musics_list.txt
```

```
#!/bin/bash

truncat=$1
shuffle=$2

play -n synth 0.1 sine 340

echo "Enter music filter:"
read -r filter

musics=$(fzf -e --filter "$filter" < musics_list.txt)

if [ -z "$musics" ]; then
    echo "No match"
    play -n synth 0.1 sine 200
    play -n synth 0.1 sine 200
    exit
fi

mocp --stop
mocp --clear

musics_count=$(echo "$musics" | wc -l)

echo "$musics_count musics found"
mimic "$musics_count musics found"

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

    bash readkeys.sh
fi
```

# .moc/config

```
SoundDriver = ALSA
ALSAStutterDefeat = yes
```


# /etc/sudoers

Allow the system to be shutdown without a password

```
player ALL=(ALL) ALL
player ALL=(ALL) NOPASSWD: /sbin/poweroff
```
