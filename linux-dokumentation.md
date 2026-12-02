# Linux Server dokumentation

## Installation

Vi installerar Ubuntu Server 26.04.1

Språk: Engelska<br>
Tangentbord: Svenska<br>
Base: Ubuntu default (inte Minimal)<br>
Default nätverk<br>
Ingen proxy<br>
Ingen mirror<br>
Ingen LVM grupp<br>
Standard partitionering:<br>
1G FAT 32 /boot/efi<br>
29G ext4 /<br>
Hostname: ubuntu-lejon<br>
Användare: användrarnamn<br>
Ingen Ubuntu Pro<br>
Install OpenSSH Server<br>
Ingen Snap paket<br>
<br>
Efter installeringen uppdaterar man servern:<br>
```sudo apt update && sudo apt upgrade```

## Webbserver

Installerar nginx (sudo apt install nginx)<br>
Skapar en enkel test-hemsida:<br>
<br>
```sudo rm /var/www/html/index.nginx-debian.html```<br>
```sudo nano /var/www/html/index.html```<br>
Skriv in texten från hemsida.html<br>
Spara med Ctrl+O<br>
Stäng med Ctrl+X<br>
<br>
Startar nginx (sudo systemctl enable --now nginx)<br>

## Fildelning

Skapar mappar för varje avdelning<br>
Skapar grupper för varje avdelning<br>
tildelar alla mappar respektive avdelning<br>
En samba server sattes med rättigheter så att bara grupperna kan komma åt sin egna mapp<br>

![sambaconfig](/bilder/Skärmbild%20samba%20config.png)

![lsldata](/bilder/Skärmbild%20ls%20l%20data.png)

Lade till en till folder för att kunna förvara backups

## Härdening

### Brandvägg regler

```sudo ufw default deny incoming``` <br>
```sudo ufw default allow outgoing``` <br>
```sudo ufw allow 22/tcp``` <br>
```sudo ufw allow 80/tcp``` <br>
```sudo ufw allow 443/tcp``` <br>
```sudo ufw allow 445/tcp``` <br>
```sudo ufw enable``` <br>

### SSH

Skapar SSH-nycklar för att få mer säkra anslutningar:

```ssh-keygen -t rsa```<br>
```ssh-copy-id <username>@<host>```<br>

Regler för /etc/ssh/sshd_config (sätt endast **PasswordAuthentication no** efter att man har satt upp och testat SSH-nycklar):

```PermitRootLogin no```<br>
```PasswordAuthentication no```<br>
```MaxAuthTries 3```<br>

### Inaktivera oanvända filsystemmoduler

För att öka säkerheten så inaktiverar vi oanvända filsystem:

Skapar/ändrar denna fil: ```sudo nano /etc/modprobe.d/disable-filesystems.conf```

Lägger till detta i filen för att stänga av flera filsystem:

```blacklist cramfs```<br>
```install cramfs /bin/false``` <br>
```blacklist freevxfs```<br>
```install freevxfs  /bin/false```<br>
```blacklist hfs```<br>
```install hfs /bin/false```<br>
```blacklist hfsplus```<br>
```install hfsplus /bin/false```<br>
