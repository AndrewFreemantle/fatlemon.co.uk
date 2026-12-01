---
title: 'Cluster Part 1: SD card preparation'
permalink: /2026/12/rpi-cluster-part1/
excerpt: 'Cluster Series: Base operating system image options for a Raspberry Pi Kubernetes cluster'
redirect_from:
  - /rpi-cluster-part1/
tags:
  - Raspberry Pi
  - Kubernetes
  - Cluster
  - Ansible
---

![A row of SD memory cards on a desk]({{ site.imageurl }}2026/rpi-cluster-part1/sd-cards.jpeg)

<div class="notice--success text--success">
  <i class="fa-solid fa-server"></i> This is part 1 of a <a href="{{ site.url }}/rpi-cluster/">series of posts</a> setting up a <a href="https://kubernetes.io">Kubernetes</a> cluster of <a href="https://www.raspberrypi.com">Raspberry Pis</a>, using <a href="https://www.redhat.com/en/ansible-collaborative">Ansible</a> to automate as much as possible.
</div>

## 🔥 Burn, burn
The first step towards our cluster is creating the boot media. As we're using Raspberry Pis, we'll use the official Raspberry Pi Imager, following the wizard. Here are some reasonbly sensible options as a starting point:

### <i class="fa-brands fa-raspberry-pi"></i> Raspberry Pi Model & OS Selection
![Screenshot of the Raspberry Pi Imager software, Model selection screen with Model 3 selected]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-model.png)

I have:
- 2x Raspberry Pi 3 Model B's, and
- 1x Raspberry Pi 1 (Original)

We don't need a desktop or graphical user interface, so we'll choose `Raspberry Pi OS (other) > Raspberry Pi OS Lite (64-bit)`[^1]

### <i class="fa-solid fa-signature"></i> Hostname
![Screenshot of the Raspberry Pi Imager software, hostname screen with the text 'node1' entered]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-hostname.png)

This is the bit we need to change for each Raspberry Pi/SD card - we'll use `nodeX` and increment `X`

### <i class="fa-solid fa-earth-europe"></i> Localisation
![Screenshot of the Raspberry Pi Imager software, Localisation screen with selections made for London (United Kingdom), Europe/London timezone and 'gb' keyboard layout]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-localisation.png)

Localisation settings for our region. This matters for time synchronisation and for keyboard layout should we need to connect directly to them.

### <i class="fa-regular fa-user"></i> Username
![Screenshot of the Raspberry Pi Imager software, Username screen with `pi` as the username and a strong password set (but not visible)]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-username.png)

Leave the default `pi` username, but set a [suitably strong password](https://www.ncsc.gov.uk/blog-post/three-random-words-or-thinkrandom-0)

### <i class="fa-solid fa-wifi"></i> WiFi / Network
![Screenshot of the Raspberry Pi Imager software, WiFi configuration screen unconfigured or left blank]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-wifi.png)

If we're using WiFi then the credentials would go in here, but I'm going to be using Ethernet networking so I've left the WiFi configuration blank.

### <i class="fa-solid fa-unlock-keyhole"></i> Remote Access / SSH authentication
![Screenshot of the Raspberry Pi Imager software, Remote Access screen with SSH enabled and 1 SSH key configured]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-ssh.png)

It's worth creating a [new SSH keypair](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key) for the cluster and adding the public part of the key on this screen, using the same SSH keypair for all nodes in the cluster.

### <i class="fa-solid fa-unlock-keyhole"></i> Raspberry Pi Connect
![Screenshot of the Raspberry Pi Imager software, Raspberry Pi Connect screen with option switch off]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-connect.png)

We don't need the Connect feature to find our nodes on our network, so we can leave this feature disabled.

### <i class="fa-solid fa-sd-card"></i> Write, verify, insert and BOOT!
![Screenshot of the Raspberry Pi Imager software, Writing screen with progress at 95%]({{ site.imageurl }}2026/rpi-cluster-part1/raspberry-pi-imager-writing-95.png)

Having written all 3 SD cards, making only the hostname `nodeX` change between them, we can then insert our new operating system media, connect ethernet and power and boot our devices.


---
[^1]: As long as your Raspberry Pi supports 64bit. The v1 Raspberry Pi is 32bit <i class="fa-brands fa-raspberry-pi"></i>