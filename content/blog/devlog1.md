+++
date = '2026-12-28T20:58:51+05:30'
draft = false
title = 'turning a broken android into a server'
+++

My old Moto G60 which I replaced after the touchscreen stopped working had been lying useless at my home for a while now. The display is fine, it gets excellent battery life, and the speakers, cameras are all good as well. The only problem is that you can't use it with your fingers since the touchscreen does not work. But that seemed like a minor issue to warrant completely throwing the phone away. Therefore, I got myself an OTG connector so I could use the phone with a USB mouse. Then I got to thinking, maybe I could use this phone as a server of sorts, that permanently hosts something for me, and then lets me access it's contents from anywhere through any of my devices. So that's what I spent my evening on.


## the basics
The first step was getting a terminal emulator running on the phone, and of course the go-to choice is termux. Then I disabled battery optimization for it from the android settings since I didn't want it to get killed by android while it's idle.

Next up was getting all the necessary packages installed, which is simple enough:

```bash 
pkg update && pkg upgrade
pkg install openssh git nano -y
```
git and nano are nice to have extras that you'll probably need in any linux system.

We also need termux to be able to access the android filesystem, which can be done using `termux-setup-storage`, which creates a `~/storage` directory. Then I setup a password for termux using `passwd`, which is necessary for setting up ssh. And this was a good time to note down my termux username using `whoami`.

## connecting over local network
Now it was time to get ssh set up. I started the ssh server using `sshd`. Termux's ssh server listens on port 8022 by default. Next I looked up my phone's IP address from the Android settings -> Network & Internet -> Internet, where tapping on the connected Wi-Fi network shows it's details, including the IP address. Note that you cannot get android's IP address directly from termux using `ip addr`, since it has no permission to do that.

Connecting to termux from my PC was then just doing:
```bash
ssh -p 8022 USERNAME@PHONE_IP
```
The first time when ssh asks if you trust the host, just type yes, then enter the password you set using `passwd`. And now we can use our termux session from our laptop! This was especially nice since till this point I was typing on my phone using a mouse and the on-screen keyboard which is not so optimal.

We can also make the ssh login process much more simpler by setting up ssh-key authentication. For this, in my arch-system, I ran:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/moto_g60
```
This creates a private and public key in our system. We then share the public key with the phone:
```bash
ssh-copy-id -i ~/.ssh/moto_g60.pub -p 8022 USERNAME@PHONE_IP
```

Now we can connect to termux without having to enter the password using:
```bash
ssh -i ~/.ssh/moto_g60 -p 8022 USERNAME@PHONE_IP
```
I was still typing `ssh USERNAME@PHONE_IP` everytime I wanted to connect, so I added the following in `~/.ssh/config` to help with that:
```bash
Host moto
    HostName PHONE_IP
    User USERNAME
    Port 8022
    IdentityFile ~/.ssh/moto_g60
    IdentitiesOnly yes
```
With this, I could just type `ssh moto` to connect to my phone.

## connecting from anywhere
And now it was time to setup the best part, being able to access the phone from any network and not just my home Wi-Fi. For this, I used **Tailscale**, which is a peer-to-peer mesh vpn. Essentially what it does is that it gives my phone a stable private IP address which can be used regardless of the nwtwork it is connected to. I just had to install it on my phone and my arch system, then login using the same account on both. 

### android
Install the Tailscale app from the Google Play Store, then log in using any of the given methods. The app then requests for creating a VPN connection, which we approve. 

### arch
Install tailscale using `sudo pacman -S tailscale`, then enable and start it's systemd service using `sudo systemctl enable --now tailscaled`. Now run `sudo tailscale up` to get the authentication url, from where we can login to tailscale using the same account we used for android. This takes us to the Tailscale Machines Dashboard which shows all the connected devices in our tailnet. I took noted down the Tailscale IP for my Moto G60 from here.

Now I could use this IP to ssh into my phone's termux session. I edited `~/.ssh/config` and replaced the HostName with this new Tailscale IP. Now the command `ssh moto` works on both local and remote networks, as long as both devices are connected to tailscale.

That is pretty much it. I disconnected my arch-system from my home Wi-Fi and connected to a mobile hotspot, and I could still ssh into my phone! Now how cool is that? 

## closing remarks
Now I have a remote server which I can access from any network using my Tailscale account, and all that remains is to find something useful to do with it. I am planning to setup a system that syncs all my markdown notes from my laptop across my other devices, or maybe use it as a private cloud storage, or a mixture of both and maybe more. Yes, there are much more easier and less roundabout ways of achieving all this, but where's the fun in that? :)

Sometimes you just gotta do stuff just for the novelty of it. That explains my entire linux journey. And next time you're about to throw away an old smartphone, think again. It's probably not as useless as it seems. 

