# AI-dokumentation

## 1. Samba konfiguration

Vi använde ChatGPT som stöd för att konfiguera Samba på Ubuntu Server. Syftet var att skapa en fungerande fildelning mellan Ubuntu Server och Windows Server inom samma nätverk.

### Modell

Vi använde ChatGPT (GPT-6.2).

### Promt (Återskapad)

 "Föreslå en lämplig grundkonfiguration för en Samba-server på Linux som kan nås från en Windows-dator inom samma nätverk."

### Resultat och värde

Med hjälp av ChatGPT fick vi fram en grundkonfiguration för Samba.
![sambaconfig](/bilder/Skärmbild%20samba%20config.png)

Vi uppskattar att vi sparade ungefär 10 minuter. 

### Begränsningar och lärdomar

Vi upptäckte inga fel i AI:s svar denna gång.

## 2. Filbehörigheter

Vi använde AI som hjälp för att konfigurera filbehörigheter på Ubuntu Server så att användarna endast får åtkomst till sin egen avdelningsmapp via Samba.

### Modell

Vi använde ChatGPT (GPT-6.2).

### Prompt (Återskapad)

"Hur konfigurerar vi filbehörigheter på Ubuntu Server så att användarna endast får åtkomst till sin egen avdelningsmapp via Samba?"

### Resultat och värde

AI hjälpte oss att välja rätt gruppägarskap och filbehörigheterna (2770) för respektive avdelningsmapp. Vi kontrollerade filbehörigheterna med `ls -ld /data/*` och Samba-konfigurationen med `testparm -s`. Resultaten stämde överens med AI:s förslag

### Begränsningar och lärdomar

Vi lärde oss att det inte räcker att kontrollera konfigurationen, utan att vi även behöver testa användarnas åtkomst i praktiken för att säkerställa att behörigheterna fungerar som tänkt.


