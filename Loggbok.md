**Fredag, V19**
Idag implementerade jag framsidan för hemsidan. Nu kan man se vilka som strömmar och se en preview bild.
Jag tog också några screenshots och började jobba på den färdiga dokumentationen.

**Fredag, V18**

Idag konfigurerade jag nginx på NTI servern som vi fått tilldelade. Nu går live.ygstr.com till port 999 på den servern så nu kan jag ha flera domäner kopplade till samma server som går till olika instanser av node. Jag släppte också första releasen idag, [v.1.0](https://github.com/Yogsther/LIVE/releases/tag/1.0). Nu kan man strömma till live.ygstr.com, dock så kraschar servern under natten. Det jag har kvar att göra är fixa till Download knapparna och ett VOD (video on demand) system som sparar varje live stream som en video efter en strömming.


**Torsdag, V18**

Idag skapade jag ett framework (https://www.npmjs.com/connectia) som jag skulle kunna använda för det här projektet men troligen inte kommer. Socket.io är mycket mer kraftfullt och krävs för LIVE. Jag skapade det snarare för senare projekt.

**Fredag, V15**

Idag laddade jag ned emotes från Twitch (server/public/emotes). Jag började designa chat-systemet. Jag jobbade också på Download knapparna, men dem är inte klara än (server/public/js/download.js). 

**Tisdag, V15**

Idag fixade jag en CSS bug som jag haft problem med i flera dagar. Problemet var en kommentar
som kommenterade ut lite av strukturen, vilket resulterade i en korrupt css. Jag har också förbättrat
ström-sidan (/stream). Gjort den större, och så att den automatiskt uppdaterar viewer-count när nya
personer börjar kolla på strömmen. Jag har också optimerat Java porten lite genom att inte sända en bild
som är identisk till den senaste.

**Helg, V14**

I helgen har jag portat strömklienten till Java så att man nu kan strömma ifrån
vilken dator som helst. Java versionen är såklart långsammare än Swift. I framtiden
kommer jag göra en analys på exakt hur mycket snabbare Swift versionen är.


**Fredag, V14**

Idag körde jag den första strömmen. Vi testa med 6 tittar (5 på dator 1 på Telefon) och det funkade bättre än förväntat.