# Windows dokumentation
Vi installerar Windows Server 2025<br>
Väljer Desktop Experience för att få det lättare<br>
Installerar AD DS, DNS <br>
Gjort servern till en domain controller <br>
Skapat grupper och användare för företaget <br>
Lagt windows server och linux server på samma nätverk, så att de kan kommunicera med varandra <br>
Använde commandot ```Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In``` i powershell för att tillåta ubuntu server att pinga windows server <br>