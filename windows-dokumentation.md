# Windows dokumentation
Vi installerar Windows Server 2025<br>
Väljer Desktop Experience för att få det lättare<br>
Installerar AD DS, DNS <br>
Gjort servern till en domain controller (ADD new forest) <br>
Skapat grupper och användare för företaget <br>
Lagt windows server och linux server på samma nätverk, så att de kan kommunicera med varandra <br>
Använde commandot ```Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In``` i powershell för att tillåta ubuntu server att pinga windows server <br>
Gpo forrest password historik (Enforce password history) satt till 24 lösenord <br>
Minimum password age är satt till 2 dagar <br>
Minimum password length satt till 14 karäktarer <br>
Relax minimum password length limits enabled <br>
Account lockout duration satt till 10 minuter <br>
Account lockoud threshold satt till 10 gånger innan det låser sig <br>
Allow Administrator account lockout enabled <br>
Reset account lockout counter after satt till 10 minuter <br>

## Fildelning
Lagt till fildelning och behörigheter för varje avdelning (Ekonomi, IT, Lager, Ledning)<br>
tilldelar mapparna till respketiva avdelning <br>
Satt rättigheter så grupperna kommer bara åt deras egna mappar <br>