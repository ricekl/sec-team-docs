# Windows dokumentation
Vi installerar Windows Server 2025<br>
Väljer Desktop Experience för att få det lättare<br>
Installerar AD DS, DNS <br>
Gjort servern till en domain controller (ADD new forest) <br>
Skapat grupper och användare för företaget <br>
Lagt windows server och linux server på samma nätverk, så att de kan kommunicera med varandra <br>
Använde commandot ```Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In``` i powershell för att tillåta ubuntu server att pinga windows server <br>
Under computer configuration gå till Policies > Windows settings > Security settings > Account policies > Password policy <br>
```Gpo forrest password historik (Enforce password history) satt till 24 lösenord ```<br>
```Minimum password age är satt till 2 dagar``` <br>
```Minimum password length satt till 14 karäktarer ```<br>
```Relax minimum password length limits enabled``` <br>
Computer configuration > Policies > Windows Settings > Security settings > Account policies <br>
```Account lockout duration satt till 10 minuter``` <br>
```Account lockoud threshold satt till 10 gånger innan det låser sig``` <br>
```Allow Administrator account lockout enabled``` <br>
```Reset account lockout counter after satt till 10 minuter``` <br>

## Fildelning
Lagt till fildelning och behörigheter för varje avdelning (Ekonomi, IT, Lager, Ledning)<br>
tilldelar mapparna till respketiva avdelning <br>
Satt rättigheter så grupperna kommer bara åt deras egna mappar <br>

## Windows Server Backup
Installerar Windows Server backup.<br>
Öppnar Windows Server backup och väljer "Backup once".<br>
Väljer "Custom" för att själv bestämma vilka mappar som ska säkerhetskopieras.<br>
Väljer "Remote shared folder" eftersom backupen ska lagras på Ubuntu-servern via samba.<br>
Skapar en separat mapp på Ubuntu-servern för att lagra säkerhetskopiorna.<br>
Väljer den nya Samba mappen som destination för backupen.

## Återställning
Öppnar Windows server backup och väljer "Recover".<br>
Väljer "A backup stored on another location" och sen "Remote shared folder".<br>
Anger sökvägen till backupmappen på samba-servern.<br>
Klickar på "Next" under "Date and type".<br>
Under "Select Items to recover" väljer man vilka filer som ska återställas.<br>
Under "Specify recover options" väljer man "Another location" och anger "C:".<br>
Slutligen väljer man "create copies", "overwrite" eller "do not recover" beroende på filerna ska hanteras.<br>

## Windows Server Backup (Scheduled)
Öppnar Windows Server Backup och väljer "Backup schedule".<br>
Väljer "Custom" för att själv bestämma vilka mappar som ska säkerhetskopieras. Vi valde en mindre testmapp för att spara på utrymme på ubuntuserverns VM.<br>
Väljer hur ofta och vilken tid som serven ska görar en backup. Vi valde varje dag kl 10 eftersom det är då vi har workshop.<br>
Väljer "Backup to a shared network folder". Notera att det säger att man bara kan ha en backup lagrad, en ny backup raderar den gamla.<br>
Fyller i nätverksaddressen till ubuntuservern och vart backupen ska förvaras. Vi skrev ```\\192.168.50.123\myshare>\backupScheduled```. <br>
Fyller i användarnamn och lösenord till den som schemalagde backupen. Observera att användarnamnet måste vara administrator eller backup operator **och** finnas som användare på ubuntu servern med rätt rättigheter.<br>