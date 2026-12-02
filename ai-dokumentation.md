# AI-dokumentation

## 1. Samba konfiguration

Vi använde ChatGPT som stöd för att konfiguera Samba på Ubuntu Server. Syftet var att skapa en fungerande fildelning mellan Ubuntu Server och Windows Server inom samma nätverk.

### Modell

Vi använde ChatGPT (GPT-6.2).

### Promt (Återskapad)

 "Föreslå en lämplig grundkonfiguration för en Samba-server på Linux som kan nås från en Windows-dator inom samma nätverk."

### Resultat och värde

Med hjälp av ChatGPT fick vi fram en grundkonfiguration för Samba, enligt bilden nedan.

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

AI hjälpte oss att välja gruppägarskap och filbehörigheter för respektive avdelningsmapp. Vi kontrollerade filbehörigheterna med `ls -ld /data/*` och Samba-konfigurationen med `testparm -s`. Resultaten stämde till stor del överens med AI:s förslag

### Begränsningar och lärdomar

Vi lärde oss vikten av att kontrollera och anpassa AI:s förslag efter vår egen servermiljö. AI föreslog 2770, medan vi även använde 770 på vissa avdelningsmappar.

## 3. Brandvägg (UFW)

Vi använde AI som hjälp för att konfigurera brandväggen på Ubuntu Server och endast tillåta nödvändig trafik.

### Modell

Vi använde ChatGPT (GPT-6.2).

### Prompt (Återskapad)

"Vilka portar behöver vi öppna i UFW för att SSH, Nginx och Samba ska fungera?" 

### Resultat och värde

AI hjälpte oss att identifiera vilka portar som behövde öppnas. Vi tillät trafik på port 22, 80, 443 och 445 samt blockerade övrig inkommande trafik som standard. Vi verifierade brandväggsreglerna med `sudo ufw status` och kontrollerade att rätt portar var öppna.

### Begränsningar och lärdomar

Vi lärde oss vikten av att endast öppna nödvändiga portar för att minska serverns attackyta, vilket är en viktig del av serverhärdening.

## 4. SSH-Härdening

Vi använde AI som hjälp för att göra SSH-anslutningen till Ubuntu Server säkrare.

### Modell

Vi använde ChatGPT (GPT-6.2).

### Prompt (Återskapad)

"Hur kan vi göra SSH-anslutningen till vår Ubuntu Server säkrare?"

### Resultat och värde

AI hjälpte oss att identifiera lämpliga säkerhetsåtgärder för SSH. Vi använde SSH-nycklar, inaktiverade root- och lösenordsinloggning samt begränsade antalet autentiseringsförsök till 3. Vi verifierade konfigurationen genom att testa inloggning med SSH-nyckel och kontrollera att lösenordsinloggning nekades.

### Begränsningar och lärdomar

Vi lärde oss vikten av att testa SSH-nycklarna innan lösenordsinloggningen inaktiveras för att undvika att låsa oss ute från servern.

## 5. Windows Server Backup

Vi använde AI som hjälp för att konfigurera automatisk säkerhetskopiering från Windows Server till Ubuntu Server.

### Modell

Vi använde ChatGPT (GPT-6.2).

### Prompt (Återskapad)

"Hur konfigurerar vi en automatisk backup från Windows Server till Ubuntu Server via Samba?"

### Resultat och värde

AI hjälpte oss att konfigurera en schemalagd backup via Windows Server Backup. Vi valde att säkerhetskopiera en testmapp varje dag kl. 10.00 till vår Samba-server. Vi verifierade backupen genom att återställa filer från backupmappen på Ubuntu Server.

### Begränsningar och lärdomar

Vi lärde oss att en ny backup kan skriva över den tidigare om samma nätverksmapp används. Det är även viktigt att testa återställningen för att säkerställa att backupen fungerar.
