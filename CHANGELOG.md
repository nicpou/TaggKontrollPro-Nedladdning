# Ändringslogg – TaggKontroll Pro

Sammanfattning av vad som är nytt i varje publicerad version. Fullständiga beskrivningar finns i
`LÄS_MIG.txt` i respektive version. De fem senaste versionerna hålls tillgängliga under Releases.

## 2.14.0 – 2027-01-01

Funktionsversion som följer på säkerhetsversionen 2.13.1. Filerna med de sparade anslutningarna till Kepware och Prosys Forge får en egen behörighet på Windows, `-installera-tjanst` visar ett fel om tjänsten stannar direkt efter starten, och namnregeln för hissar och rulltrappor utelämnar i regel efterledet _DI när det bara är blocktypen. Säkerhetsrättningen och nyheterna i 2.13.1 ingår också. Har ni 2.11.0 eller en äldre version rekommenderar vi att ni uppdaterar både TaggKontroll Pro och TaggKontrollAgent snarast. Det räcker då inte att byta filerna: läs LÄS_MIG 4.5 före bytet. 2.14.0 är en Uppdatering enligt villkoren avsnitt 9 och ingår i varje giltig licens, utan ny licenskod och utan avgift. Agentens nya version är 1.5.13.
Villkoren (1.7) och licenserna är oförändrade.

### Ändrat
- Sparade anslutningar till Kepware och Prosys Forge: filerna får en egen behörighet i stället för datamappens. Anslutningen kan behöva anges på nytt. Kontrollera servern och valet Utgående trafik efter uppgraderingen. Ligger datamappen på en annan volym än Windows-kontots mappar för tillfälliga filer räcker det inte att byta exe-filen: kör också `-forbered-datamapp`, eller `-installera-tjanst` med tjänst, med samma flaggor som förut. (LÄS_MIG 3.3, 4.5, 8.6.2)
- Har andra konton åtkomst till datamappen och går den egna behörigheten inte att sätta, sparas inte en ny eller ändrad anslutning. På en enhet utan stöd för behörigheter, till exempel FAT32, sparas den ändå, med en varning på kortet. (LÄS_MIG 8.6.2)
- Utgående trafik går att stänga av också när valet inte kan sparas. Kortet i Inställningar varnar tills valet är sparat. (LÄS_MIG 8.6.2)
- I en datamapp som inte redan var skyddad kan `-forbered-datamapp` och `-installera-tjanst` nu också ta bort sparade anslutningar. (LÄS_MIG 3.3)
- Kommandona skapar mappen anslutning_tmp i datamappen. (LÄS_MIG 3.3)
- Utskriften när datamappen förbereds säger att egna behörigheter på programmets filer och mappar är upphävda, att andra konton därför kan ha fått åtkomst och vilka konton som var nekade. Den ber er också kontrollera agentkanalens inställningar, sparade exporter och säkerhetskopior i en datamapp som inte var skyddad. (LÄS_MIG 3.3, LÄS_MIG_AGENT 9)
- `-installera-tjanst` i båda programmen följer tjänsten en stund efter starten och visar ett fel om den stannar. Vänta tills kommandot är klart. (LÄS_MIG 3.4, LÄS_MIG_AGENT 4)
- Kepware: Testa anslutningen räknar versionen som provad bara när Kepware svarar att produkten är Kepware Server och versionen 7.1.271. (LÄS_MIG 8.6.2)
- Namnregeln för hissar och rulltrappor: efterledet _DI utelämnas när mönstret slutar på -DI och blocktypen är DI, med undantag som står i handboken. Programmet ber en gång om Kör om analysen. Ett bekräftat namn kan ändras, och bekräftelsen blir då Inaktuell. Har taggarna exporterats förut räknas de nya namnen som nya mål och de gamla som mål att ta bort. Kontrollera att ett gammalt mål inte används innan ni tar bort det. (LÄS_MIG 4.5, 6.3.4, 8.7)

### Rättat
- Går gruppen som är registrerad för datamappen inte att slå upp, till exempel när datorn inte når domänen, avbryts kommandot utan ändring. Förut kunde inloggningarna och agenternas parningar tas bort. Det kan fortfarande hända när ni anger en annan grupp. (LÄS_MIG 3.3)
- Raden "Villkoren är inte godkända för tjänsten" visas inte längre när någon redan har godkänt den aktuella versionen med datamappen. (LÄS_MIG 3.3)

### Känt
- Stoppar kommandot sedan det har börjat ändra datamappen kan filerna och undermapparna i den ha kvar sin tidigare behörighet. Starta om datorn och kör kommandot igen. (LÄS_MIG 3.3)
- Misslyckas inläsningen av en flyttfil går den tidigare anslutningen inte alltid att lägga tillbaka. (LÄS_MIG 11)
- Avslutas programmet innan en avstängning av utgående trafik har kunnat sparas kan trafiken vara på efter nästa start. (LÄS_MIG 8.6.2)
- Avslutas `-installera-tjanst` i förtid kan Windows återstart av tjänsten vid fel vara avstängd efteråt. Kör då kommandot igen. (LÄS_MIG 3.4)
- Förberedelsen av datamappen är provad på Windows Server 2025 med påhittade data och med provbyggen, inte med de publicerade filerna. (LÄS_MIG 14)
- Ett namn som har mist _DI kan få tillbaka det vid en senare analys. Kontrollera filtret Namnkrock före export. (LÄS_MIG 14)
- Går ni tillbaka till 2.13.1: läs LÄS_MIG 11 och gör en säkerhetskopia först. Där gäller inga lärda regler när 2.14.0 har öppnat databasen, och mål som används i målsystemet kan räknas som mål att ta bort. (LÄS_MIG 11)

## 2.13.1 – 2027-01-01

Säkerhetsversion: rättar ett fel i hur `-forbered-datamapp` och `-installera-tjanst` sätter ägare och behörighet på datamappen, i TaggKontroll Pro och i TaggKontrollAgent. Vi bedömer allvarligheten som hög för TaggKontroll Pro och medel för agenten, och rekommenderar att ni uppdaterar båda programmen snarast. Versionen innehåller också nyheterna, ändringarna och rättningarna sedan 2.11.0. Versionerna 2.12.0 och 2.13.0 har inte publicerats; det som var nytt i dem ingår här. 2.13.1 är en Uppdatering enligt villkoren avsnitt 9 och ingår i varje giltig licens, utan ny licenskod och utan avgift. Databasen, inställningarna, godkännandena av villkoren och de sparade anslutningarna är kvar. Exportloggen får nya kolumner med förval och en ny tabell. Ingen omanalys behövs, utom när namnregeln för hissar och rulltrappor är på: då ber programmet en gång om Kör om analysen. Agentens nya version är 1.5.12.
Villkoren (1.7) och licenserna är oförändrade.

### Säkerhet
- Felet finns enligt vår genomgång av koden i TaggKontroll Pro från 1.7.0 och före 2.13.1, och i TaggKontrollAgent före 1.5.12. Ni berörs om någon av de versionerna har kört `-forbered-datamapp` eller `-installera-tjanst`, eller om agenten är installerad, på en Windows-dator där andra än administratörer har ett konto eller kan skapa mappar på den disk där datamappen ligger.
- När kommandona satte ägare och behörighet på datamappen följde de länkar till andra mappar. Hade någon med ett vanligt konto på datorn ordnat en länk i förväg kunde en mapp utanför datamappen få en annan ägare och behörighet. Andra användare och program kunde då förlora sin åtkomst till den mappen, och den som också var med i gruppen för TaggKontroll Pro kunde i värsta fall få högre behörighet på datorn. Filer i datamappen som hade en egen behörighet före förberedelsen kunde behålla den, och den som kunde ändra datamappen innan den förbereddes kunde ha lämnat kvar uppgifter som gav åtkomst till programmet efteråt. Agenten godtog en datamapp som någon annan hade skapat i förväg, och den personen kunde då komma åt agentens filer.
- Enligt vår granskning nås felet inte genom programmens nätverksportar. Det förutsätter att någon kan logga in på datorn, också med fjärrskrivbord, eller på annat sätt kan skapa mappar där datamappen ligger, och att en administratör därefter kör kommandot.
- Det räcker inte att byta filerna. Gör en säkerhetskopia (Mer → System → Exportera allt…), stäng TaggKontroll Pro hos alla användare och stoppa tjänsten. Byt filen och kör sedan som administratör, med den nya exe-filen, `-installera-tjanst` en gång till, eller `-forbered-datamapp` om datamappen har förberetts och TaggKontroll Pro inte är installerat som tjänst. Gör därefter detsamma med agentens `-installera-tjanst` på varje iFIX-server. Använd samma flaggor som förra gången för respektive program, och gör det som utskriften säger. (LÄS_MIG 3.3, 4.5, LÄS_MIG_AGENT 4)
- Kan ni inte uppdatera direkt: kör inte `-forbered-datamapp` eller `-installera-tjanst` i en äldre version, och låt bara behöriga personer ha konton på datorn.
- Alla måste öppna TaggKontroll Pro igen en gång, också när bara exe-filen byts. Var datamappen oskyddad, eller var någon av filerna med inloggningarna eller agentkanalens uppgifter ändrad, tar kommandot bort agenternas parningar, och varje agent måste då paras om på sin iFIX-server. Till dess tar TaggKontroll Pro inte emot något från den. (LÄS_MIG 3.3, 4.5, 9.4)
- 2.13.1 återställer inte ägare och behörighet på mappar utanför datamappen. Kan någon obehörig ha haft ett konto på datorn, eller hittar ni en länk som ni inte känner till, följ "Hittar ni en länk" i LÄS_MIG 3.3 innan ni tar bort något.
- En datamapp som en äldre version har förberett behåller agenternas parningar när filerna är oskadade. Programmet kan inte se vem som hade åtkomst till mappen före den första förberedelsen. Misstänker ni att någon obehörig hade det: följ stegen i LÄS_MIG 3.3, och kontrollera att ni känner till alla agenter i listan.

### Ändrat i förberedelsen av datamappen
- Länkar godtas inte som datamapp eller på vägen till den. En volym som är monterad i en mapp på vägen godtas bara när ingen annan än Administratörer och SYSTEM äger eller kan ändra monteringspunkten. Roten på en enhet, en hel nätverksutdelning och Windows egna mappar godtas inte. Är er datamapp med avsikt en länk startar programmet som förut, men ange den verkliga sökvägen med `-data` när ni kör kommandona. (LÄS_MIG 3.3, 4.5)
- Kunde andra ändra datamappen före förberedelsen tar kommandot bort det som kan ge åtkomst till programmet: fönstrens inloggningar, agentkanalens nyckel och certifikat, listan över parade agenter och parningskoderna. Detsamma gäller när någon av de filerna är en länk, har flera hårda länkar eller kan ändras av någon annan. En mapp som redan var förberedd och har oskadade filer behåller allt innehåll. (LÄS_MIG 3.3)
- En oskyddad datamapp förbereds bara när programmet är stängt hos alla användare och tjänsten är stoppad. Annars avbryts kommandot utan ändring. (LÄS_MIG 3.3)
- Ägare och behörighet sätts på datamappen och på programmets egna filer och mappar i den, en i taget. Annat som ligger i datamappen ändras inte. Länkar och filer med flera hårda länkar ändras inte heller. Utskriften räknar upp detta, och säger hur många filer och mappar som har fått Administratörer som ägare. (LÄS_MIG 3.3)
- Egna behörigheter på programmets filer och mappar i datamappen upphävs, också en snävare behörighet som ni själva har satt, till exempel på mappen `backup` bara för administratörer, och en nekande behörighet för en medlem i gruppen. Gruppen, och tjänstens konto på tjänstens egen datamapp, får Ändra där. Undantaget är agentkanalens nyckel, som behåller en snävare behörighet. Flytta kopior som bara administratörer ska nå till en mapp utanför datamappen innan ni kör kommandot. Agentens datamapp fungerar på motsvarande sätt. (LÄS_MIG 3.3, LÄS_MIG_AGENT 9)
- När `-forbered-datamapp` körs på tjänstens egen datamapp får också tjänstens konto behörighet till mappen. Förut förlorade tjänsten sin åtkomst. (LÄS_MIG 3.3, 3.4)
- `-installera-tjanst` prövar datamappen innan tjänsten stoppas eller ändras. Kommandona i TaggKontroll Pro har slutkoden 3 när de är genomförda men något inte kunde förberedas. Har ni skript som kör kommandona, kontrollera hur de hanterar koden. (LÄS_MIG 3.3, 3.4)
- Agenten godtar bara en datamapp som ägs av Administratörer, SYSTEM, kontot som kör agenten eller tjänstens konto. Beskedet säger hur ägaren rättas så att parningen finns kvar. Agenten godtar inte en enhet utan stöd för behörigheter, till exempel FAT32; TaggKontroll Pro varnar där. (LÄS_MIG_AGENT 5, 9)
- Misslyckas uppgraderingen av agentens tjänst får tjänsten tillbaka sin tidigare inställning och startas igen om den kördes före kommandot. Läs beskedet: det säger om tjänsten är startad eller stoppad. (LÄS_MIG_AGENT 4)

### Nytt
- Prosys Forge via API: nytt kort under Inställningar. Utgående trafik är avstängd från början. Programmet ansluter till Forge först när ni har sparat en anslutning och slagit på trafiken, och bara när en användare väljer Testa anslutningen eller Jämför med Forge (8.5.2). Programmet läser bara: det varken skapar, ändrar eller tar bort något i Forge. API-nyckeln sparas inte – den hålls i minnet tills programmet avslutas och anges igen efter varje omstart, också när programmet körs som tjänst. Jämför med Forge kräver en giltig licens och är spärrad i demoläget och i läsläget. (LÄS_MIG 4.5, 8.5.2)
- Jämför med Forge: ger ingen tagg i urvalet en typ för en komponent jämförs komponentens namn, plats och nodslag men inte typen. Fönstret visar hur många av komponenterna i Forge som inte har fått typen jämförd. Att en sådan komponent räknas till dem som finns säger inget om dess typ i Forge. (LÄS_MIG 14)
- Slutar Forge svara medan listan över noder läses avbryts läsningen. Fönstret säger då att jämförelsen inte kunde göras, och inget resultat visas. Avbryt gäller också medan resultatet räknas fram. De två fallen är inte provade mot Prosys Forge. (LÄS_MIG 8.5.2)
- Forge-batcher: zip-filen har en ny fil, For_hand_i_Forge.csv, när taggar i exporten har ändrats sedan de senast exporterades. Räkna med att importen inte för in ändringarna. Ändringar som följde med exporter från 2.11.0 och äldre finns inte i listan, och inte heller en ändrad iFIX-adress (8.5). Importinstruktion.txt och frågan före exporten säger nu att ni ska kontrollera att en nod inte används innan ni tar bort den i Forge. En sådan nod kan höra till en annan tagg. (LÄS_MIG 4.5, 8.5)
- Forge-batcher: ett nytt stycke i Importinstruktion.txt säger hur många taggar på de valda stationerna som finns i tidigare Forge-batcher och nu är undantagna från export, men inte ingår i exportens urval. Noderna kan finnas kvar i Forge. En sådan nod kan höra till en annan tagg eller användas där: kontrollera det innan ni tar bort den. (LÄS_MIG 8.5)
- Namnregeln för hissar och rulltrappor läser fler beskrivningar. Beskrivningen får ha en kod efter objektets nummer, och saknar den både station och nummer tas stationen ur anläggningsregistret. Taggar som börjar med H räknas som hisstelefoni och får signalnamn som börjar med Tel. Slutar mönstret på _AR följer _AR i regel med i de nya namnen. Regeln är fortfarande av från början. Namnen kontrolleras inte mot datamodellen – granska dem innan de används. (LÄS_MIG 6.3.4)
- Stationen följer namnet för hissar och rulltrappor. En tagg som namnregeln ger ett namn räknas i analysen till stationen i det namnet, på alla noder med taggnamnet. Det märks i filtret Station, Forge-urvalet, andra val per station och rapporterna. Undantag från export hör till taggen och ändras inte. Analysens kvitto säger hur många taggar som bytte station och hur många av dem som är undantagna, och förhandsvisningen av namnreglerna visar hur många taggar som byter station innan regeln slås på eller av. Stationen är ett förslag, precis som namnet: granska den. En tagg som byter till en station vars taggar ni har undantagit från export blir inte själv undantagen: kontrollera urvalen och undantagen före nästa export. (LÄS_MIG 4.5, 6.3.4)
- Rapporten och detaljpanelen säger tydligare varför en tagg inte fick något namn av regeln. (LÄS_MIG 6.3.4, 8.3.6)

### Ändrat
- Inloggningarna gäller vid uppgradering bara från 2.13.1 och senare versioner. Startas 2.13.1 medan en äldre version körs säger dialogen att fönstren måste öppnas igen en gång. (LÄS_MIG 4.5)
- Frågan när tidigare exporterade namn ändras har knappen "Fortsätt" i stället för "Skriv över", och exporthistoriken visar "N taggar med ändrat namn" i stället för "N namn överskrivna". (LÄS_MIG 8.5.1, 8.7.1)
- Gateway-export: Importinstruktion.txt och förhandsvisningens rad om mål som nu är kopplade till funktionsblock säger att ni ska kontrollera att ett mål inte används i målsystemet innan ni tar bort det. En ny import tar troligen inte bort målet. Ett undantaget mål kan ha en annan källa i filen. Listan att ta bort är oförändrad. (LÄS_MIG 8.8, 8.9)
- Korten Kepware via API och Prosys Forge via API avvisar en ändring när anslutningen har ändrats sedan kortet visades, till exempel av en annan användare. Programmet säger att åtgärden inte genomfördes: kontrollera uppgifterna i kortet innan ni gör om den. Att stänga av utgående trafik eller ta bort anslutningen avvisas inte, och gäller då den anslutning som är sparad nu.
- Kepware: utgående trafik går att stänga av också i läsläget. (LÄS_MIG 8.6.2)
- Namnregeln för hissar och rulltrappor: text inom vinkelparenteser i beskrivningen ingår inte längre i namnet. Namn från 2.11.0 kan ändras av det, eller utebli när ingen annan text finns. Namn på taggar som börjar med H ändras också. (LÄS_MIG 4.5, 6.3.4)
- Gateway-exporten: mål som regeln har träffat kan få en annan beskrivning och räknas då som ändrade en gång i nästa export med bara ändringar. Får en exporterad tagg ett nytt namn eller en ny station kan det gamla målet räknas att ta bort. Kontrollera att det inte används innan ni tar bort det i målsystemet. (LÄS_MIG 4.5, 8.6, 8.7)
- Kortet Namnregler visar hur många taggar som har fått namn av regeln, och märker en ändring "Inte sparad" tills den är förhandsvisad och sparad. (LÄS_MIG 8.9.1)
- Rapporten Hissar och rulltrappor – att granska visas nu bara med en giltig licens. (LÄS_MIG 8.3.6)

### Rättat
- Namn för hissar och rulltrappor, Visa listan…: Avbryt eller Esc i frågan Ta bort raden stänger nu bara frågan. Esc när en rad är öppen för ändring stänger bara redigeraren. Förut stängdes hela listan, och det du hade skrivit gick förlorat. (LÄS_MIG 8.9.5)
- Läs från Kepware: taggar som inte ingår i jämförelsen kallas inte längre "Finns bara i Kepware". Fönstret visar hur många mål jämförelsen gäller och varnar när urvalet eller valet av namn inte är detsamma som vid läsningen. Ta inte bort taggar eller grupper i Kepware med stöd av listan utan att ha kontrollerat dem. (LÄS_MIG 8.6.2)
- Kepware: datorns namn godtas som server också när Windows ger en länklokal IPv6-adress för namnet. (LÄS_MIG 8.6.2)
- Kepware: med HTTP går localhost bara till 127.0.0.1. Lyssnar er Kepware bara på ::1 skriver ni den adressen i fältet Server och anger lösenordet igen. (LÄS_MIG 4.5, 8.6.2)
- Kepware: programmet ansluter inte heller till några fler adresser som leder vidare till en annan adress eller hör till en molnplattforms egen tjänst.
- Läs från Kepware avbryts med ett besked när Kepware inte svarar på det första anropet inom 20 sekunder. (LÄS_MIG 8.6.2)
- Kepware via API: slås Kontot har inget lösenord av utan att ett lösenord anges säger Kepware-kortet att lösenordet saknas, och inget anrop görs. Förut stod det som angivet och kontot skickades med tomt lösenord.
- Misslyckades en flyttimport kunde en sparad anslutning som inte gick att läsa ändå försvinna. Nu finns den kvar och kortet visar samma besked som före försöket.
- Forge: importanvisningen är provad också i Prosys Forge 2026.2.4, med påhittade data och få taggar. En ändrad iFIX-adress på en signal som redan fanns i Forge fördes inte in i provet. (LÄS_MIG 8.5)
- Frågan före gateway-exporten sade att det tidigare exporterade namnet skrivs över, och att målen med det gamla namnet står i borttagningslistan. Exporten skriver inte över något i målsystemet, och ett mål som en annan tagg har kvar står inte i borttagningslistan. Texten säger nu det, och att ett mål ska kontrolleras innan det tas bort. Inga exportfiler ändras.
- Texterna om undantagna taggar som finns i en Forge-batch (vyn Taggar, detaljpanelen och Forge-kortet) säger att noden kan finnas kvar i Forge. Detaljpanelen och kortet säger också att den ska kontrolleras innan den tas bort.
- Taggtabellen och Exporthistoriken ritas också när servern svarar innan alla skript har laddats. Förut kunde de stå tomma till nästa omritning.
- Beskrivningen i gatewayfilerna kunde försvinna i 2.11.0. När namnregeln för hissar och rulltrappor var på och inte kunde läsa beskrivningens text stod bara namnet i iFIX i filen, i Kepware, Cogent DataHub, Matrikon Tunneller och edgeAggregators mappningslista. Nu följer hela beskrivningen med. Har ni använt sådana filer: kör om analysen, granska namnen och exportera igen. Prova importen i en testmiljö först. (LÄS_MIG 4.5, 8.6)
- Namnregeln för hissar och rulltrappor: är beskrivningen tom eller går inte att läsa på den första noden används en annan nods beskrivning, både för namnet och i gatewayfilerna. (LÄS_MIG 6.3.4)
- Upplysningen efter en ändrad namnregel är "Namnreglerna har ändrats sedan analysen. Kör om analysen." Förut talade den om avstängda regler också när en regel hade slagits på. (LÄS_MIG 6.12, 8.9.1)

### Känt
- Förberedelsen skyddar inte mot att andra användare byter namn på eller ersätter en mapp ovanför datamappen. Lägg datamappen där bara administratörer kan ändra mapparna ovanför. (LÄS_MIG 3.3)
- I en nätverkssökväg prövas bara den sista mappen, och en ny mapp på en utdelning har den ärvda behörigheten en kort stund när den skapas. I vårt prov stannade tjänsten utan felmeddelande när datamappen låg på en nätverksutdelning, fast `-installera-tjanst` hade slutkoden 0. Datamappen ska ligga på en lokal disk. (LÄS_MIG 3.2, 3.3)
- Ett program som redan hade datamappen eller en fil i den öppen kan behålla sin åtkomst tills det avslutas. Starta om datorn när utskriften säger det. (LÄS_MIG 3.3)
- Programmet upptäcker inte alltid om en fil i datamappen har bytts ut av någon som hade åtkomst till den, och kan inte alltid skilja en utomståendes fil från en gruppmedlems. Databasen behålls också i en mapp som var oskyddad: misstänker ni att någon har ändrat den, jämför med en säkerhetskopia. (LÄS_MIG 3.3)
- Agenten prövar inte om innehållet i dess egen datamapp ändrades innan mappen fick sin behörighet. (LÄS_MIG_AGENT 9)
- När `-installera-tjanst` skapar agentkanalens nyckel har filen under ett kort ögonblick datamappens behörighet, så att också gruppen för TaggKontroll Pro kan läsa den. (LÄS_MIG 9.8)
- Förberedelsen av datamappen är provad på Windows Server 2025 med provbyggen av 2.13.1, inte med de publicerade filerna. Inte provat på Windows: en domängrupp som `-grupp`, ett domänkonto för agentens tjänst, en datamapp på en annan dators nätverksutdelning, att tjänsten får tillbaka sin tidigare inställning när `-installera-tjanst` misslyckas efter att tjänsten har stoppats, återställning av datamappen från en säkerhetskopia och dialogen när 2.13.1 tar över från en äldre version utan tjänst. En del prov, till exempel med FAT32 och med en volym som är monterad i en mapp, gjordes bara med ett tidigare provbygge av 2.13.1. (LÄS_MIG 14)
- 2.11.0 och agenten 1.5.11 har kvar säkerhetsfelet: kör inte kommandona där, och uppgradera igen så snart ni kan om ni har gått tillbaka. Gör en säkerhetskopia (Mer → System → Exportera allt…) innan datamappen öppnas i en äldre version. Läs LÄS_MIG 11 innan ni läser in en export från 2.11.0 i ett målsystem. (LÄS_MIG 11)
- Prosys Forge via API: Testa anslutningen och Jämför med Forge är provade bara med Prosys Forge 2026.2.4, med HTTPS och med HTTP, med Forge och programmet på samma Windows-dator och med påhittade taggar. Hela vägen, från batchfiler ur programmet genom importen i Forge till Jämför med Forge, är provad bara med få taggar. Med fler taggar och noder är jämförelsen provad bara mot noder ur våra egna provfiler. Andra versioner, Forge på en annan dator, en API-nyckel med bara läsrätt, programmet som tjänst, jämförelsen när batchfiler ur mer än en export har importerats och mycket många noder i Forge är inte provade. Prova först i en testmiljö. (LÄS_MIG 8.5.2, Inte provat)
- Jämför med Forge visar om det finns en nod med signalens NodeId i Forge och om nodens namn, plats och nodslag stämmer. Beskrivning, iFIX-adress, larm och komponentens typ jämförs inte per signal. Finns i Forge betyder alltså inte att noden är aktuell, och jämförelsen visar inte vad som kan tas bort i Forge. (LÄS_MIG 8.5.2)
- Forge-batcher: importen är provad bara i Prosys Forge 2026.2.2 och 2026.2.4, med påhittade data och få taggar. I proven fördes en ändrad beskrivning på en signal som redan fanns i Forge inte in, och i 2026.2.4 inte heller en ändrad iFIX-adress. Forge visade inget besked om det. Inte provat: andra versioner av Forge, stora mängder i importdialogen, målmodellens typer och att uppdatera en datamodell eller en NodeSet som redan finns. Prova importen i en testmiljö före drift. For_hand_i_Forge.csv täcker inte alla ändringar, bland annat inte en ändrad iFIX-adress (8.5). TaggKontroll Pro räknar ändå taggarna som exporterade. Har ni tidigare exporterat ändrade taggar till samma Forge, kontrollera att ändringarna finns där, och för in dem för hand. Importen kan ta lång tid när filerna har många taggar. (LÄS_MIG 8.5, 14)
- Namnregeln för hissar och rulltrappor förutsätter vissa former på taggnamn och beskrivningar. Hos er kan fler taggar bli osäkra eller behöva granskas, och en tagg vars beskrivning har en annan form behåller programmets förslag. Namnet kontrolleras inte mot datamodellen. Bedömningen Rättad betyder bara att regeln har gett namnet; den säger inget om att namnet passar datamodellen, ett målsystem eller anläggningen. Vad som är en kod eller en markering avgörs efter formen och kan bli fel. Taggar som börjar med H räknas alltid som hisstelefoni, också när H betyder något annat hos er. Har objekten olika texter för ett mönster kan namnet bli ett annat än ni väntar. Regeln är provad bara med påhittade taggar. Granska taggarna i rapporten, och granska namnen innan de används i ett målsystem. (LÄS_MIG 6.3.4, 8.3.6, 14)
- Börjar en beskrivning utan nummer med en station som programmet inte känner, kan stationen hamna i signalnamnet. Med en inläst stationslista (8.9.2) känner programmet stationerna i listan. Utan stationslista kan omvänt ett vanligt ord med versaler, som flera taggnamn börjar med, räknas som en station. Taggen får då inget namn av regeln. (LÄS_MIG 6.3.4, 14)
- Stationen följer namnet (6.3.4). Blir stationen i namnet fel hamnar taggen också under fel station i filtret Station och i Forge-urvalet. Granska urvalet före export. (LÄS_MIG 14)
- Namnen och beskrivningarna enligt regeln är inte provade i Kepware, Forge eller någon annan produkt. Det gäller ett N-led i Kepwares namn (till exempel QQA.N99960.SakkretsKorgdorrA) och beskrivningar med namnet i iFIX, ett tankstreck och en kod, vinkelparenteser eller hela beskrivningen. Ett Kepware-mål som skrevs i 2.11.0 kan nu stå i listan Kepware_skrivs_inte.csv, när beskrivningen har tecken som inte finns i Windows-1252. Prova importen i en testmiljö före drift. (LÄS_MIG 8.6, 14)
- Kepware: Kepware_taggar.csv skrivs i Windows-1252 utan BOM. Kepwares dokumentation anger ingen teckenkodning för Import CSV. Filen är provad bara i Kepware Server 7.1.271, med drivrutinen Simulator och påhittade taggar. Andra versioner (till exempel KEPServerEX 6.x), drivrutinerna OPC DA Client och OPC UA Client och att taggarna får värden från iFIX är inte provade – prova importen hos er innan drift. Har Windows en annan teckentabell för äldre program (ANSI) än den västeuropeiska, eller är UTF-8 vald för hela systemet, kan å, ä och ö bli fel. Mål vars namn, iFIX-adress eller beskrivning har tecken som inte finns i Windows-1252 skrivs inte i filen; listan Kepware_skrivs_inte.csv i zip-filen anger vilka, men bara när exporten skapar en zip-fil. Får ett exporterat mål ett nytt namn som inte kan skrivas, står det gamla målet inte i listan att ta bort förrän det nya kan skrivas; har det nya målet flera källor, avgör den som exporten läser först. Med namn enligt målmodellen står ett av en källas flera mål ändå i listan att ta bort när bara dess streck flyttas till ett mål som inte kan skrivas och något av källans andra mål skrivs – ta inte bort det i Kepware förrän det nya finns där. Kontrollera efter importen några taggar med å, ä eller ö: att adressen och beskrivningen stämmer med iFIX och att taggen får värden. (LÄS_MIG 8.6, 14)
- Kepware: från 2.11.0 har ett mål med enhet (Eng Units) en skalning från 0–1 till 0–1 i filen, eftersom Kepware i provet inte sparade någon enhet för en tagg utan skalning. Import CSV med skalning är provad i Kepware Server 7.1.271 med drivrutinen Simulator och påhittade taggar. Taggar mot iFIX, andra drivrutiner och klienter, OPC DA, semikolon som avgränsare och stora filer är inte provade. I provet med en OPC UA-klient syntes enheten bara i Kepwares konfiguration. (LÄS_MIG 8.6, 14)
- Kepware via API: Testa anslutningen och Läs från Kepware är provade med Kepware Server 7.1.271 (provversion), med drivrutinen Simulator, påhittade taggar och programmet på samma dator. Andra versioner och produkter, drivrutinerna OPC UA Client och OPC DA Client, konton med begränsad rätt, nätverk mellan två datorer och mycket stora enheter är inte provade. (LÄS_MIG 8.6.2)
- Kepware: en ny import skriver över taggar med samma namn. I vårt prov i Kepware Server 7.1.271 ersatte Import CSV dem med filens värden och skapade borttagna taggar på nytt, utan fråga. Ändringar som hade gjorts i Kepware på de taggarna försvann, och det gäller också en skalning eller en enhet som ni själva har lagt in. Kepware visade inget resultat av importen och skrev ingen rad om den i händelseloggen. Ta en säkerhetskopia av Kepware-projektet före importen, och kontrollera efteråt antalet taggar och några av dem. (LÄS_MIG 8.7, 14)
- UaGateway-filen är oförändrad, i UTF-8 utan BOM. Vilken teckenkodning UaGateway kräver är inte känt, och importen med å, ä och ö är inte provad – i UaGateway eller i någon annan av produkterna utom Kepware. Kontrollera några mål med å, ä eller ö efter importen. (LÄS_MIG 8.6, 14)
- Övriga begränsningar är desamma som i 2.11.0 och står i releasetexten för 2.13.1 och i LÄS_MIG 6.2.3, 6.13, 7.27, 7.28, 8.6, 8.6.1 och 14. De gäller förhandsvisningen av namnbyten, Namnkontrollen, funktionsblocken, GVL-vyn och exporten med målmodellens namn och typer. Filerna med målmodellens typer är inte provade i edgeAggregator, Forge eller något annat målsystem. Prova importen i en testmiljö före drift.

## 2.11.0 – 2026-12-23

Funktionsversion: valbar namnregel för hissar och rulltrappor (av från början), egen lista för regeln under Inställningar, rapporten Hissar och rulltrappor – att granska och ändrad beskrivning i gateway-exporten för de taggar som regeln träffar, samt Kepware via API (testa anslutningen och läsa från Kepware) och en skalning i Kepware-filen för mål med enhet. 2.11.0 är en Uppdatering enligt villkoren avsnitt 9 och ingår i varje giltig licens. Datamappen får två nya tabeller för er egen lista för hissar och rulltrappor och nya kolumner med förval i taggtabellen och i gateway-exportens logg. Ingen omanalys behövs för att uppdatera. Agentens version är oförändrad (1.5.11).
Villkoren (1.7) och licenserna är oförändrade.

### Nytt
- Namnregel för hissar och rulltrappor: taggar vars namn är en bokstav, fem siffror, ett bindestreck och ett mönster, till exempel B99960-DI90031, kan få namnet station-objekt-signal, till exempel QQA-99960-SakkretsKorgdorrA. Stationen kommer från stationsreglerna, objektet är de fem siffrorna och signalen bildas ur taggens egen text i beskrivningen, ur den text som flest objekt har för mönstret. Bedömningen blir Rättad, och namnet kontrolleras inte mot datamodellen. En tagg som regeln inte kan namnge behåller programmets förslag. Manuellt rättade taggnamn och taggnamn med en lärd regel ändras inte. Regeln är valbar, av från början, och kan inte begränsas till servrar eller stationer. (LÄS_MIG 6.3.4)
- Egen lista: kortet Namn för hissar och rulltrappor under Inställningar läser in handnamn, specialregler, förkortningar, utgående register och stödblock från Excel eller CSV, med förhandsvisning, visning, ändring rad för rad, export och borttagning. Listan följer med i flyttfilen. Utan egen lista använder regeln en grundlista med elva vanliga förkortningar. (LÄS_MIG 8.9.5, 11)
- Rapporten Hissar och rulltrappor – att granska: per fabrikat och mönster vilken text signalnamnet bildades av, och taggarna som ska granskas eller behåller programmets förslag, med skäl. Rapporten innehåller taggnamn, beskrivningar och stationer. (LÄS_MIG 8.3.6)
- Gateway: för en tagg som regeln har träffat, och som inte är manuellt rättad, skrivs beskrivningen som namnet i iFIX, ett tankstreck och taggens egen text. Det gäller Kepware, Cogent DataHub, Matrikon OPC UA Tunneller och edgeAggregators mappningslista, också med namn enligt målmodellen. UaGateway-filen och edgeAggregators NodeSet-fil är oförändrade, beskrivningen i exporterna för NodeSet och Forge är oförändrad, och beskrivningen påverkar inte målnamnet eller källadressen. Slås regeln på (eller av) och analysen körs om, får taggar som redan är exporterade nya mål (nytt namn; de gamla målen räknas att ta bort) eller ändrade mål (ny beskrivning, också för taggar som behåller programmets förslag) vid nästa export med bara ändringar. (LÄS_MIG 8.6, 8.7)
- Kepware via API: nytt kort under Inställningar. Utgående trafik till Kepware är avstängd från början, och programmet ansluter bara när en användare ber om det. Lösenordet sparas inte – det hålls i minnet tills programmet avslutas. Programmet läser bara: det skapar, ändrar och tar inte bort något i Kepware. Läs från Kepware jämför taggarna i Kepware med exporten och exportloggen utan att ändra taggar eller grupper i Kepware. (LÄS_MIG 8.6.2)

### Ändrat
- Kepware: mål med enhet får i filen en skalning från 0–1 till 0–1, eftersom Kepware i vårt prov inte sparade någon enhet utan skalning. Import CSV läste i vårt prov (Kepware Server 7.1.271, drivrutinen Simulator, påhittade taggar) in skalningen och enheten. Enheten syntes bara i Kepwares konfiguration, inte för OPC UA-klienten. Mål med enhet som har exporterats förut räknas som ändrade vid nästa export med bara ändringar, och importen skriver över taggar med samma namn – ta en säkerhetskopia av Kepware-projektet och prova i en testmiljö före drift. (LÄS_MIG 4.5, 8.6, 8.7)

### Rättat
- Forge-batcher: importanvisningen i Importinstruktion.txt var fel för mer än en batchfil i versionerna 1.0.0–2.10.0. Den angav "Types and instances" för alla batchfiler, och i vårt prov i Prosys Forge 2026.2.2 (påhittade data, få taggar) nekade Forge då batchfilerna efter den första. Importera datamodellen med "Types and instances" och alla batchfiler med "Instances only". Formatet på batchfilerna är inte ändrat. Har ni redan importerat en batchfil: läs LÄS_MIG 8.5 före nästa import. (LÄS_MIG 4.5, 8.5, 8.6.1)

### Känt
- Forge-batcher: ändringar av noder som redan finns i Forge förs troligen inte in av importen, och Forge visade i vårt prov inget besked om det. TaggKontroll Pro räknar ändå taggarna som exporterade. Kontrollera ändrade taggar i Forge, till exempel iFIX-adressen, och för in ändringarna för hand. (LÄS_MIG 8.5, 14)
- Namnregeln för hissar och rulltrappor förutsätter en viss form på taggnamn och beskrivningar. Hos er kan fler taggar bli osäkra eller behöva granskas, och en tagg vars beskrivning har en annan form behåller programmets förslag. Namnet kontrolleras inte mot datamodellen. Bedömningen Rättad betyder bara att regeln har gett namnet; den säger inget om att namnet passar datamodellen, ett målsystem eller anläggningen. Har objekten olika texter för samma mönster kan signalnamnet bli ett annat än ni väntar – granska taggarna i rapporten och namnen innan de används i ett målsystem. (LÄS_MIG 6.3.4, 8.3.6, 14)
- Namnen och beskrivningarna enligt regeln, med ett N-led i Kepwares namn (till exempel QQA.N99960.SakkretsKorgdorrA) och med namnet i iFIX (som har bindestreck) och ett tankstreck i beskrivningen, är inte provade i Kepware eller i någon annan av gateway-produkterna. Prova importen i en testmiljö före drift. (LÄS_MIG 8.6, 14)
- Namn för hissar och rulltrappor, Visa listan…: väljer du Ta bort på en rad och sedan avbryter frågan stängs hela listan, och raden står kvar. Trycker du på Esc när en rad är öppen för ändring stängs också hela listan. Det du har skrivit men inte sparat går då förlorat; sparade rader påverkas inte. Välj Spara raden innan du trycker på Esc eller väljer Ta bort på en annan rad. Listan öppnas igen med Visa listan….
- Gå tillbaka till 2.10.0: 2.10.0 känner inte till namnregeln, listan eller kolumnerna. I vårt prov med påhittade taggar fanns listan kvar både när en flyttfil fördes till 2.10.0 och tillbaka och när datamappen öppnades direkt i 2.10.0 och sedan i 2.11.0 igen. Hur 2.10.0 i övrigt visar och använder taggar som har fått namn av regeln är inte provat. En analys i 2.10.0 görs utan regeln, och 2.10.0 kan ta bort regeln ur de påslagna namnreglerna – kontrollera regeln under Inställningar → Namnregler när datamappen öppnas i 2.11.0 igen. Gör en säkerhetskopia (Mer → System → Exportera allt…) innan datamappen öppnas i en äldre version. (LÄS_MIG 11)
- Kepware: Kepware_taggar.csv skrivs i Windows-1252 utan BOM. Kepwares dokumentation anger ingen teckenkodning för Import CSV. Filen är provad bara i Kepware Server 7.1.271, med drivrutinen Simulator och påhittade taggar. Andra versioner (till exempel KEPServerEX 6.x), drivrutinerna OPC DA Client och OPC UA Client och att taggarna får värden från iFIX är inte provade – prova importen hos er innan drift. Har Windows en annan teckentabell för äldre program (ANSI) än den västeuropeiska, eller är UTF-8 vald för hela systemet, kan å, ä och ö bli fel. Mål vars namn, iFIX-adress eller beskrivning har tecken som inte finns i Windows-1252 skrivs inte i filen; listan Kepware_skrivs_inte.csv i zip-filen anger vilka, men bara när exporten skapar en zip-fil. Får ett exporterat mål ett nytt namn som inte kan skrivas, står det gamla målet inte i listan att ta bort förrän det nya kan skrivas; har det nya målet flera källor, avgör den som exporten läser först. Med namn enligt målmodellen står ett av en källas flera mål ändå i listan att ta bort när bara dess streck flyttas till ett mål som inte kan skrivas och något av källans andra mål skrivs – ta inte bort det i Kepware förrän det nya finns där. Kontrollera efter importen några taggar med å, ä eller ö: att adressen och beskrivningen stämmer med iFIX och att taggen får värden. (LÄS_MIG 8.6, 14)
- Kepware via API: Testa anslutningen och Läs från Kepware är provade med Kepware Server 7.1.271 (provversion), med drivrutinen Simulator, påhittade taggar och programmet på samma dator. Andra versioner och produkter, drivrutinerna OPC UA Client och OPC DA Client, konton med begränsad rätt, nätverk mellan två datorer och mycket stora enheter är inte provade. (LÄS_MIG 8.6.2)
- Läs från Kepware jämför bara de mål som ingår i exporten med valet under Vilka taggar. Era egna taggar, och hela stationer, som inte ingår kan därför stå som "Finns bara i Kepware", till exempel när de ligger utanför ett aktivt filter, hör till en inaktiv datakälla eller är undantagna från export. En undantagen tagg som har exporterats till målsystemet förut står i regel i stället som "I borttagningslistan men finns kvar i Kepware". Ta inte bort taggar eller grupper i Kepware med stöd av listan utan att ha kontrollerat dem.
- Kepware: en ny import skriver över taggar med samma namn. I vårt prov i Kepware Server 7.1.271 ersatte Import CSV dem med filens värden och skapade borttagna taggar på nytt, utan fråga. Ändringar som hade gjorts i Kepware på de taggarna försvann, och det gäller också en skalning eller en enhet som ni själva har lagt in. Kepware visade inget resultat av importen och skrev ingen rad om den i händelseloggen. Ta en säkerhetskopia av Kepware-projektet före importen, och kontrollera efteråt antalet taggar och några av dem. (LÄS_MIG 8.7, 14)
- UaGateway-filen är oförändrad, i UTF-8 utan BOM. Vilken teckenkodning UaGateway kräver är inte känt, och importen med å, ä och ö är inte provad – i UaGateway eller i någon annan av produkterna utom Kepware. Kontrollera några mål med å, ä eller ö efter importen. (LÄS_MIG 8.6, 14)
- Förhandsvisningen av namnbyten: för ett målsystem med namn enligt målmodellen räknas namnbytena mot målnamnen enligt målmodellen. Får en instans ett nytt namn med den nya analysen, antar förhandsvisningen att instansen behåller sin källtyp. En krock med en tagg som inte får nytt namn räknas inte när taggens station eller system bara skiljer sig i tecken som exporten byter ut (till exempel å mot a). Antalet kan därför skilja sig från kontrollfrågan vid nästa export. (LÄS_MIG 6.13)
- Namnkontrollen i vyn Manuella rättningar prövar bara det rättade namnets form. Station och system prövas inte. Stämmer betyder inte att namnet är rätt för taggen, och Avviker betyder inte att rättningen är fel – det kan till exempel bero på att datamodellen saknar signalen. (LÄS_MIG 6.2.3)
- Minnet för Ångra av funktionsblock delas av alla som använder programmet med den här datamappen. Tas många eller stora funktionsblock bort efteråt, i något fönster, kan ett tidigare borttaget block inte längre läggas tillbaka. (LÄS_MIG 7.28)
- Gateway-export med namn enligt målmodellen: krockar mellan olika kopplingar eller mellan instanser syns bara i exportens kvitto, inte i Att åtgärda. Under Inställningar går det att skriva in namnet på ett målsystem med målmodellens namn som förval; gör inte det: gör ni det ändå, får exporten datamodellens namn och en egen exportlogg, fast målsystemet heter som exporten med målmodellens namn; Inställningar varnar, men hindrar det inte. Bara körningar med målmodellens namn märks i Exporthistoriken och får raden "Namn enligt målmodellen …" i Importinstruktion.txt. Versionen 2.8.0 har inte valet; exporter som görs där har datamodellens namn (LÄS_MIG 8.6.1, 11).
- Gateway-export med namn enligt målmodellen: får ett mål som är kopplat till ett funktionsblock samma namn som ett mål med källa i samma instans (till exempel Läge och Lage), står namnet i filen med det andra målets källa, men kvittot nämner namnet bland mål kopplade till funktionsblock som inte står i filen. Kontrollera källan för namnet i filen innan värdet för det blockkopplade målet ordnas i målsystemet. (LÄS_MIG 8.6.1)
- Gatewayfilerna är avsedda för import i målsystemet, inte för att öppnas i Excel. Valet Skydda beskrivningar mot formler är av från början; då kan en beskrivning eller enhet som börjar med =, +, -, @, tabb eller vagnretur tolkas som en formel om filen öppnas i Excel eller ett annat kalkylprogram. Med valet på får sådana texter ett ' först – räkna med att tecknet följer med in i målsystemet. (LÄS_MIG 8.6)
- Filerna med namn enligt målmodellen har fler nivåer i namnen (ett led per delobjekt) än filerna med datamodellens namn, och UaGateway-filen har O-rader för delobjekten. Hur produkterna tar emot dem är inte provat – prova importen i en testmiljö före drift (8.7). (LÄS_MIG 14)
- Typer och namn enligt målmodellen (edgeAggregator, NodeSet och Forge): obligatoriska mål utan källa, mål som är kopplade till ett funktionsblock och obligatoriska mål vars iFIX-tagg inte är med i exporten står i filen som variabler utan källa, utom när ett annat mål med samma NodeId står där (se nedan). De får inget värde från iFIX genom filen – se till att ingen klient eller funktion i målsystemet använder dem som värden från anläggningen förrän de har en källa. (LÄS_MIG 8.6.1)
- edgeAggregator och Forge med målmodellens typer: ett mål som står kvar i instansen utan källa har i listan att ta bort orsaken "Står kvar utan källa i instansen – ta bara bort kopplingen till iFIX-källan" – eller, när ett mål med samma NodeId är kopplat till ett funktionsblock, "Målet är nu kopplat till ett funktionsblock i TaggKontroll Pro". Ta bara bort kopplingen till iFIX-källan, inte variabeln. Instanser och variabler utan källa som inte står i en ny export finns inte i listan – jämför med den senaste fullständiga exporten. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: får två instanser samma NodeId när leden anpassas, står den senare inte som eget objekt. Av två objekt eller mål med samma NodeId står bara det ena i filen; det andra står varken i filen eller i mappningslistan. Blir två mål i samma instans lika (till exempel Läge och Lage) och har båda streck från källvariabler, gäller målet för den källvariabel som får namnet i gateway-exporten; är den källvariabelns tagg inte med i exporten (till exempel utanför urvalet), står det målet utan källa, eller inte alls om det är valfritt, och det andra målet står inte i filen. Har bara det ena en källa, står det målet; har inget av dem en källa, står ett av dem; vilket beror inte på ordningen i målmodellen (av Lage och Läge står Lage). Kvittot räknar krockarna och nämner de första – kontrollera dem innan filen används. För edgeAggregator står ett sådant mål som har exporterats förut inte heller i listan att ta bort, och det kan finnas kvar i målsystemet – kontrollera det där. I en export med bara ändringar räknar kvittot ett mål med krock bara när det har exporterats förut; förhandsvisningen av en fullständig export räknar alla. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: blir två delobjekt i en måltyp lika när leden anpassas (till exempel Motor och Mötor) och har båda något i filen, står bara ett av dem där; vilket beror inte på ordningen i målmodellen (av Motor och Mötor står Motor). Ett mål med källa under det andra kan då saknas i filen fast namnet står i gateway-exportens filer med namn enligt målmodellen; kvittot räknar det. Kontrollera måltyper med sådana delobjekt innan filen används. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: har en instans ingen tagg med i exporten och står en annan instans under den, står den bara som objekt ovanför den andra instansen, utan sina variabler, också de obligatoriska – med sin måltyp, eller utan målmodellens typ när den inte finns i Modellkopplingens instanslista (till exempel när alla dess taggar är undantagna från export eller ligger i inaktiva datakällor). Kontrollera sådana instanser innan filen används. (LÄS_MIG 8.6.1)
- Filerna med målmodellens typer är inte provade i edgeAggregator, Forge eller något annat målsystem. Prova importen i en testmiljö före drift. (LÄS_MIG 14)
- edgeAggregator och Forge med målmodellens typer: får en instans en annan måltyp utan att något av dess mål med källa blir nytt eller ändrat, räknas det inte som en ändring – en export med bara ändringar tar inte med instansen för den nya typens skull. Gör en fullständig export när en instans har fått en annan måltyp. Hur ett målsystem tar emot ett NodeId som byter typ är inte provat. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: alla variabler i filen, också de utan källa, är märkta som läsbara och skrivbara (AccessLevel 3), som i exporterna med datamodellens typer. Hur målsystemet använder märkningen är inte provat; ska variablerna utan källa bara gå att läsa, ordna det i målsystemet. (LÄS_MIG 8.6.1)
- GVL-vyn: i ett mycket smalt fönster (omkring 600 px brett) hamnar vyns ⋮ delvis utanför fönstret och under rälsen till vänster, och menyn går då inte att nå med musen. På den bredden finns Vad kontrolleras…, Läs in GVL-filer…, Källor… och Systemtyper… bara i den menyn. Gör fönstret bredare. (LÄS_MIG 7.27, 14)
- Programmet kör aldrig funktionsblocken mot värden i drift, skriver inte om dem i något målsystems språk och för inte över dem till något målsystem. Provkörningen och Alla kombinationer visar hur programmet räknar, inte hur målsystemet gör. (LÄS_MIG 7.28)
- Ett block är en funktion av aktuella värden: det har inget tillstånd, inga slingor och inga saknade värden. (LÄS_MIG 7.28)
- Har databasen fler eller större funktionsblock än programmets tak (till exempel efter en ändrad flyttfil) läses inga block, och kopplingstabellen är då inte komplett: ett mål som är kopplat till ett funktionsblock står som utan källa. Exportfrågan säger det. Ett enskilt block går då inte att ta bort i fönstret; ta bort kopplingen eller målmodellen med blocket. (LÄS_MIG 7.28)
- Provfallen och ett streck som ett funktionsblock har ersatt kommer inte tillbaka med Ångra. (LÄS_MIG 7.28)
- Ett uttryck som inte ryms i en cell i Excel står som en markering i cellen i stället för texten; i CSV-filen står texten hel. Excelfilerna och CSV-filerna med funktionsblock har inte öppnats i Excel eller LibreOffice, och hur de programmen visar en cell som är längre än en cell i Excel rymmer är inte provat – läs sådana filer i en textredigerare. (LÄS_MIG 7.28)
- En äldre version än 2.8.0 känner inte funktionsblocken, och 2.8.0 har inte valen med målmodellens namn och typer (LÄS_MIG 11).
- Forge med målmodellens typer: importen i Forge, ordningen och importvalen är inte provade – prova i en testmiljö före drift. Taggarna står kvar som ej exporterade i Exportstatus (Forge), och en Forge-export med namn enligt datamodellen tar med dem. Stations-, system- och instansobjekten har samma NodeId som i Forge-exporten med namn enligt datamodellen, men målmodellens typer – importera inte båda exporterna i samma Forge utan prov i en testmiljö. (LÄS_MIG 8.6.1, 14)

## 2.10.0 – 2026-12-21

Funktionsversion i gateway- och Forge-exporten: Forge-batcher med målmodellens typer, lista över Kepware-mål som inte skrivs, valet Skydda beskrivningar mot formler, varning under Inställningar, förhandsvisning av namnbyten också för målsystem med namn enligt målmodellen, Importinstruktion.txt med BOM och rättningar i exporterna med namn enligt målmodellen. Villkoren (1.7) och licenserna är oförändrade. 2.10.0 är en Uppdatering enligt villkoren avsnitt 9 och ingår i varje giltig licens. Inga nya tabeller eller kolumner, och ingen omanalys. Agentens version är oförändrad (1.5.11).

### Nytt
- Kepware: ett mål med tecken som inte finns i Windows-1252 skrivs inte i Kepware_taggar.csv. Från 2.10.0 står de målen i listan Kepware_skrivs_inte.csv i zip-filen, med målnamn, nod, tagg, fältet och det första tecknet som hindrar, och en anmärkning. Listan finns bara när minst ett mål inte skrivs och exporten skapar en zip-fil; den är ett underlag och ingen importfil. Läser ni zip-filen med ett eget skript kan den ha en fil till. (LÄS_MIG 4.5, 8.6)
- Gateway: valet Skydda beskrivningar mot formler (Inställningar, avsnitt 3) är nytt och av från början. Med valet på får en beskrivning, och enheten i Kepwares fil, som börjar med =, +, -, @, tabb eller vagnretur ett ' först i filen – räkna med att tecknet följer med in i målsystemet. Förhandsvisningen och Importinstruktion.txt har en ny rad när en sådan text finns. Valet räknas inte som en ändring av målen. (LÄS_MIG 4.5, 8.6)
- Varning under Inställningar när ett målsystem som skrivs in som förval har fått exporter med namn enligt målmodellen; varningen hindrar inte att inställningen sparas. (LÄS_MIG 8.6.1)
- Förhandsvisningen av namnförslag enligt beteckningslistan och av ändrade namnregler räknar namnbyten också för målsystem med namn enligt målmodellen, och räknar inte namnbyten till Kepware-mål som inte skrivs. (LÄS_MIG 6.13, 8.9.1)
- Importinstruktion.txt i gateway- och Forge-exportens zip-filer skrivs i UTF-8 med BOM (tidigare utan BOM), skriver talet 1 i singular, och punkt 5 för Kepware är ändrad efter provet i Kepware Server 7.1.271. Läser ni texterna med ett eget skript, kontrollera det. (LÄS_MIG 4.5)
- Ångra av funktionsblock efter namnbyte på källtypen: har källtypen bytt namn i datamodellen sedan blocket togs bort, följer Ångra typen under det nya namnet och lägger tillbaka blocket när det går att kontrollera utan fel med samma typer som förut. Annars läggs blocket inte tillbaka, programmet säger varför, och ingenting ändras. (LÄS_MIG 7.28)
- Forge-batcher: valet "Typer och namn enligt målmodellen" (när Modellkopplingen har en målmodell med minst ett typpar) ger batchfiler med målmodellens typer och namn. Exporten loggas som en gateway-export till målsystemet "Forge – målmodell <namn>" (bara ändringar, lista att ta bort, Ångra i exporthistoriken) och räknas inte i Exportstatus (Forge). Utan valet är Forge-exporten som förut. (LÄS_MIG 8.5, 8.6.1)

### Rättat
- Gateway-export med namn enligt målmodellen: när urvalet bara har taggar som hör till funktionsblock säger beskedet det och att blockens logik inte ingår i filen. Förut: "urvalet innehåller inga analyserade taggar att exportera" eller "N taggar saknar koppling". (LÄS_MIG 8.6.1)
- Kepware: det gamla målet står kvar, i stället för att stå i listan att ta bort och räknas som borttaget i exportloggen, i två fall där det nya målet inte skrivs: ett urval där en inaktiv, skrivbar källa står före den första aktiva som inte kan skrivas, och namn enligt målmodellen när alla streck från en källa flyttas till mål som inte kan skrivas. (LÄS_MIG 8.6, 14)
- Kontrollfrågan om tidigare exporterade namn väljer taggens tidigare namn bestämt när en källa har flera mål ur samma körning (gateway med namn enligt målmodellen); förut kunde valet variera och bekräftelsen ibland nekas.
- NodeSet: namnen i kvittoraden om NodeId-krockar står i namnordning, högst 20, varje namn en gång. (LÄS_MIG 8.6.1)
- Borttagningslistan: orsaken när namnet hör i instansen till en annan källvariabel vars tagg inte är med är "Ingår inte i exporten – namnet hör i instansen till en annan källvariabel, vars tagg inte är med" (förut "Ingår inte i exporten"). (LÄS_MIG 8.8)
- Forge: i Batchlogg.csv (båda Forge-exporterna) får en cell som börjar med =, +, -, @, tabb eller vagnretur ett ' först, alltid och oberoende av valet Skydda beskrivningar mot formler. (LÄS_MIG 8.5, 4.5)

### Känt
- Kepware: Kepware_taggar.csv skrivs i Windows-1252 utan BOM. Kepwares dokumentation anger ingen teckenkodning för Import CSV. Filen är provad bara i Kepware Server 7.1.271, med drivrutinen Simulator och påhittade taggar. Andra versioner (till exempel KEPServerEX 6.x), drivrutinerna OPC DA Client och OPC UA Client och att taggarna får värden från iFIX är inte provade – prova importen hos er innan drift. Har Windows en annan teckentabell för äldre program (ANSI) än den västeuropeiska, eller är UTF-8 vald för hela systemet, kan å, ä och ö bli fel. Mål med tecken som inte finns i Windows-1252 skrivs inte i filen; listan Kepware_skrivs_inte.csv i zip-filen anger vilka, men bara när exporten skapar en zip-fil. Får ett exporterat mål ett nytt namn som inte kan skrivas, står det gamla målet inte i listan att ta bort förrän det nya kan skrivas; har det nya målet flera källor, avgör den som exporten läser först. Med namn enligt målmodellen står ett av en källas flera mål ändå i listan att ta bort när bara dess streck flyttas till ett mål som inte kan skrivas och något av källans andra mål skrivs – ta inte bort det i Kepware förrän det nya finns där. Kontrollera efter importen några taggar med å, ä eller ö: att adressen och beskrivningen stämmer med iFIX och att taggen får värden. (LÄS_MIG 8.6, 14)
- Kepware: enheten (kolumnen Eng Units i Kepware_taggar.csv) följde inte med till Kepware i vårt prov i Kepware Server 7.1.271. Kepware sparade där ingen enhet för en tagg utan skalning, och filen anger ingen skalning. Räkna inte med att enheten finns i Kepware efter importen. (LÄS_MIG 8.6, 14)
- Kepware: om en ny import ersätter taggar som redan finns i Kepware är inte avgjort. I vårt prov gav en ny import av samma fil inga dubbletter, men om taggarna ersattes eller hoppades över gick inte att avgöra. Kontrollera adresserna efter importen. (LÄS_MIG 8.7, 14)
- UaGateway-filen är oförändrad, i UTF-8 utan BOM. Vilken teckenkodning UaGateway kräver är inte känt, och importen med å, ä och ö är inte provad – i UaGateway eller i någon annan av produkterna utom Kepware. Kontrollera några mål med å, ä eller ö efter importen. (LÄS_MIG 8.6, 14)
- Förhandsvisningen av namnbyten: för ett målsystem med namn enligt målmodellen räknas namnbytena mot målnamnen enligt målmodellen. Får en instans ett nytt namn med den nya analysen, antar förhandsvisningen att instansen behåller sin källtyp. En krock med en tagg som inte får nytt namn räknas inte när taggens station eller system bara skiljer sig i tecken som exporten byter ut (till exempel å mot a). Antalet kan därför skilja sig från kontrollfrågan vid nästa export. (LÄS_MIG 6.13)
- Namnkontrollen i vyn Manuella rättningar prövar bara det rättade namnets form. Station och system prövas inte. Stämmer betyder inte att namnet är rätt för taggen, och Avviker betyder inte att rättningen är fel – det kan till exempel bero på att datamodellen saknar signalen. (LÄS_MIG 6.2.3)
- Minnet för Ångra av funktionsblock delas av alla som använder programmet med den här datamappen. Tas många eller stora funktionsblock bort efteråt, i något fönster, kan ett tidigare borttaget block inte längre läggas tillbaka. (LÄS_MIG 7.28)
- Gateway-export med namn enligt målmodellen: krockar mellan olika kopplingar eller mellan instanser syns bara i exportens kvitto, inte i Att åtgärda. Under Inställningar går det att skriva in namnet på ett målsystem med målmodellens namn som förval; gör inte det: gör ni det ändå, får exporten datamodellens namn och en egen exportlogg, fast målsystemet heter som exporten med målmodellens namn; Inställningar varnar, men hindrar det inte. Bara körningar med målmodellens namn märks i Exporthistoriken och får raden "Namn enligt målmodellen …" i Importinstruktion.txt. Versionen 2.8.0 har inte valet; exporter som görs där har datamodellens namn (LÄS_MIG 8.6.1, 11).
- Gateway-export med namn enligt målmodellen: får ett mål som är kopplat till ett funktionsblock samma namn som ett mål med källa i samma instans (till exempel Läge och Lage), står namnet i filen med det andra målets källa, men kvittot nämner namnet bland mål kopplade till funktionsblock som inte står i filen. Kontrollera källan för namnet i filen innan värdet för det blockkopplade målet ordnas i målsystemet. (LÄS_MIG 8.6.1)
- Gatewayfilerna är avsedda för import i målsystemet, inte för att öppnas i Excel. Valet Skydda beskrivningar mot formler är av från början; då kan en beskrivning eller enhet som börjar med =, +, -, @, tabb eller vagnretur tolkas som en formel om filen öppnas i Excel eller ett annat kalkylprogram. Med valet på får sådana texter ett ' först – räkna med att tecknet följer med in i målsystemet. (LÄS_MIG 8.6)
- Filerna med namn enligt målmodellen har fler nivåer i namnen (ett led per delobjekt) än filerna med datamodellens namn, och UaGateway-filen har O-rader för delobjekten. Hur produkterna tar emot dem är inte provat – prova importen i en testmiljö före drift (8.7). (LÄS_MIG 14)
- Typer och namn enligt målmodellen (edgeAggregator, NodeSet och Forge): obligatoriska mål utan källa, mål som är kopplade till ett funktionsblock och obligatoriska mål vars iFIX-tagg inte är med i exporten står i filen som variabler utan källa, utom när ett annat mål med samma NodeId står där (se nedan). De får inget värde från iFIX genom filen – se till att ingen klient eller funktion i målsystemet använder dem som värden från anläggningen förrän de har en källa. (LÄS_MIG 8.6.1)
- edgeAggregator och Forge med målmodellens typer: ett mål som står kvar i instansen utan källa har i listan att ta bort orsaken "Står kvar utan källa i instansen – ta bara bort kopplingen till iFIX-källan" – eller, när ett mål med samma NodeId är kopplat till ett funktionsblock, "Målet är nu kopplat till ett funktionsblock i TaggKontroll Pro". Ta bara bort kopplingen till iFIX-källan, inte variabeln. Instanser och variabler utan källa som inte står i en ny export finns inte i listan – jämför med den senaste fullständiga exporten. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: får två instanser samma NodeId när leden anpassas, står den senare inte som eget objekt. Av två objekt eller mål med samma NodeId står bara det ena i filen; det andra står varken i filen eller i mappningslistan. Blir två mål i samma instans lika (till exempel Läge och Lage) och har båda streck från källvariabler, gäller målet för den källvariabel som får namnet i gateway-exporten; är den källvariabelns tagg inte med i exporten (till exempel utanför urvalet), står det målet utan källa, eller inte alls om det är valfritt, och det andra målet står inte i filen. Har bara det ena en källa, står det målet; har inget av dem en källa, står ett av dem; vilket beror inte på ordningen i målmodellen (av Lage och Läge står Lage). Kvittot räknar krockarna och nämner de första – kontrollera dem innan filen används. För edgeAggregator står ett sådant mål som har exporterats förut inte heller i listan att ta bort, och det kan finnas kvar i målsystemet – kontrollera det där. I en export med bara ändringar räknar kvittot ett mål med krock bara när det har exporterats förut; förhandsvisningen av en fullständig export räknar alla. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: blir två delobjekt i en måltyp lika när leden anpassas (till exempel Motor och Mötor) och har båda något i filen, står bara ett av dem där; vilket beror inte på ordningen i målmodellen (av Motor och Mötor står Motor). Ett mål med källa under det andra kan då saknas i filen fast namnet står i gateway-exportens filer med namn enligt målmodellen; kvittot räknar det. Kontrollera måltyper med sådana delobjekt innan filen används. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: har en instans ingen tagg med i exporten och står en annan instans under den, står den bara som objekt ovanför den andra instansen, utan sina variabler, också de obligatoriska – med sin måltyp, eller utan målmodellens typ när den inte finns i Modellkopplingens instanslista (till exempel när alla dess taggar är undantagna från export eller ligger i inaktiva datakällor). Kontrollera sådana instanser innan filen används. (LÄS_MIG 8.6.1)
- Filerna med målmodellens typer är inte provade i edgeAggregator, Forge eller något annat målsystem. Prova importen i en testmiljö före drift. (LÄS_MIG 14)
- edgeAggregator och Forge med målmodellens typer: får en instans en annan måltyp utan att något av dess mål med källa blir nytt eller ändrat, räknas det inte som en ändring – en export med bara ändringar tar inte med instansen för den nya typens skull. Gör en fullständig export när en instans har fått en annan måltyp. Hur ett målsystem tar emot ett NodeId som byter typ är inte provat. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: alla variabler i filen, också de utan källa, är märkta som läsbara och skrivbara (AccessLevel 3), som i exporterna med datamodellens typer. Hur målsystemet använder märkningen är inte provat; ska variablerna utan källa bara gå att läsa, ordna det i målsystemet. (LÄS_MIG 8.6.1)
- GVL-vyn: i ett mycket smalt fönster (omkring 600 px brett) hamnar vyns ⋮ delvis utanför fönstret och under rälsen till vänster, och menyn går då inte att nå med musen. På den bredden finns Vad kontrolleras…, Läs in GVL-filer…, Källor… och Systemtyper… bara i den menyn. Gör fönstret bredare. (LÄS_MIG 7.27, 14)
- Programmet kör aldrig funktionsblocken mot värden i drift, skriver inte om dem i något målsystems språk och för inte över dem till något målsystem. Provkörningen och Alla kombinationer visar hur programmet räknar, inte hur målsystemet gör. (LÄS_MIG 7.28)
- Ett block är en funktion av aktuella värden: det har inget tillstånd, inga slingor och inga saknade värden. (LÄS_MIG 7.28)
- Har databasen fler eller större funktionsblock än programmets tak (till exempel efter en ändrad flyttfil) läses inga block, och kopplingstabellen är då inte komplett: ett mål som är kopplat till ett funktionsblock står som utan källa. Exportfrågan säger det. Ett enskilt block går då inte att ta bort i fönstret; ta bort kopplingen eller målmodellen med blocket. (LÄS_MIG 7.28)
- Provfallen och ett streck som ett funktionsblock har ersatt kommer inte tillbaka med Ångra. (LÄS_MIG 7.28)
- Ett uttryck som inte ryms i en cell i Excel står som en markering i cellen i stället för texten; i CSV-filen står texten hel. Excelfilerna och CSV-filerna med funktionsblock har inte öppnats i Excel eller LibreOffice, och hur de programmen visar en cell som är längre än en cell i Excel rymmer är inte provat – läs sådana filer i en textredigerare. (LÄS_MIG 7.28)
- En äldre version än 2.8.0 känner inte funktionsblocken, och 2.8.0 har inte valen med målmodellens namn och typer (LÄS_MIG 11).
- Forge med målmodellens typer: importen i Forge och ordningen är inte provade – prova i en testmiljö före drift. Taggarna står kvar som ej exporterade i Exportstatus (Forge), och en Forge-export med namn enligt datamodellen tar med dem. Stations-, system- och instansobjekten har samma NodeId som i Forge-exporten med namn enligt datamodellen, men målmodellens typer – importera inte båda exporterna i samma Forge utan prov i en testmiljö. (LÄS_MIG 8.6.1, 14)

## 2.9.1 – 2026-12-21

Rättningsversion: Kepware-exporten (å, ä och ö), besked och tak i exporterna med målmodellens namn och typer. Inga data tas bort, ingen omanalys behövs, och datamappen får inga nya tabeller eller kolumner. Villkoren (1.7) och licenserna är oförändrade, och 2.9.1 ingår i varje giltig licens. Agenten 1.5.11 har samma kod som i 2.9.0. Har ni importerat en Kepware-fil från en tidigare version: exportera på nytt till Kepware med 2.9.1, importera filen igen och kontrollera adresserna (se Rättat och LÄS_MIG 4.5).

### Rättat
- Kepware-exporten skrev filen i UTF-8 utan BOM, och KEPServerEX läste den som Windows-1252 – å, ä och ö blev fel i adress och beskrivning (felet gick att återskapa i vårt prov i Kepware Server 7.1.271). Har du importerat en Kepware-fil från en tidigare version: räkna med att taggar med å, ä eller ö i nodens eller taggens namn har fått en felaktig adress i Kepware och inte får några värden. Exportera på nytt med 2.9.1, importera filen igen och kontrollera adresserna; står en felaktig adress kvar, ta bort de taggarna i Kepware och importera filen igen. Från 2.9.1 skrivs filen i Windows-1252. I vårt prov i Kepware Server 7.1.271 lästes å, ä och ö i adress och beskrivning rätt ur den nya filen; andra versioner är inte provade, och enheten följde inte med (se Känt). Ett mål med tecken som inte finns i Windows-1252 skrivs inte i filen; programmet anger antalet och byter inte ut tecknen. Kepware-mål med tecken utanför ASCII räknas som ändrade en gång efter uppdateringen. (LÄS_MIG 4.5, 8.6, 8.7, 14)
- Gateway-export med namn eller typer enligt målmodellen: nekas exporten för att urvalet inte ger några mål, räknar beskedet nu också taggarna som har streck men inte blir källa till något mål i filen på grund av en krock (om målnamnet eller, med målmodellens typer, om NodeId), skilda från taggarna utan koppling, och säger vad du kan göra. Förut gav ett sådant urval beskedet "urvalet innehåller inga analyserade taggar att exportera" eller räknade bara taggarna utan koppling. (LÄS_MIG 8.6.1)
- Export med målmodellens typer (edgeAggregator och NodeSet): ett mycket stort urval eller en mycket stor måltyp kunde ge ett programfel eller kräva mycket arbetsminne. Nu nekas exporten när instanserna i urvalet tillsammans har fler än 50 000 000 noder enligt sina måltyper, med ett felmeddelande och ett fel-id. (LÄS_MIG 8.6.1)

### Känt
- Kepware: Kepware_taggar.csv skrivs i Windows-1252 utan BOM. Kepwares dokumentation anger ingen teckenkodning för Import CSV. Den nya filen är provad bara i Kepware Server 7.1.271, med drivrutinen Simulator och påhittade taggar. Andra versioner (till exempel KEPServerEX 6.x), drivrutinerna OPC DA Client och OPC UA Client och att taggarna får värden från iFIX är inte provade – prova importen hos er innan drift. Har Windows en annan teckentabell för äldre program (ANSI) än den västeuropeiska, eller är UTF-8 vald för hela systemet, kan å, ä och ö bli fel. Mål med tecken som inte finns i Windows-1252 skrivs inte i filen, och programmet anger bara antalet, inte vilka mål det gäller. Får ett exporterat mål ett nytt namn som inte kan skrivas, står det gamla målet inte i listan att ta bort förrän det nya kan skrivas; har det nya målet flera källor, avgör den som exporten läser först. Med namn enligt målmodellen står däremot ett av en källas flera mål i listan att ta bort när dess streck flyttas till ett mål som inte kan skrivas – ta inte bort det i Kepware förrän det nya finns där. Förhandsvisningen av namnförslag enligt beteckningslistan kan ändå räkna namnbytet. Kontrollera efter importen några taggar med å, ä eller ö: att adressen och beskrivningen stämmer med iFIX och att taggen får värden. (LÄS_MIG 8.6, 14)
- Kepware: enheten (kolumnen Eng Units i Kepware_taggar.csv) följde inte med till Kepware i vårt prov i Kepware Server 7.1.271 – den var tom efter importen, också med filen så som tidigare versioner skrev den. Orsaken är inte utredd. Räkna inte med att enheten finns i Kepware efter importen. (LÄS_MIG 8.6, 14)
- Kepware: om en ny import ersätter taggar som redan finns i Kepware är inte avgjort. I vårt prov gav en ny import av samma fil inga dubbletter, men om taggarna ersattes eller hoppades över gick inte att avgöra. Kontrollera adresserna efter importen. (LÄS_MIG 8.7, 14)
- UaGateway-filen är oförändrad, i UTF-8 utan BOM. Vilken teckenkodning UaGateway kräver är inte känt, och importen med å, ä och ö är inte provad – i UaGateway eller i någon annan av produkterna utom Kepware. Kontrollera några mål med å, ä eller ö efter importen. (LÄS_MIG 8.6, 14)
- 2.9.0 skriver Kepware-filen med felet som beskrivs under Rättat – går ni tillbaka till 2.9.0, exportera inte till Kepware där. Gör en säkerhetskopia (Mer → System → Exportera allt…) innan datamappen öppnas i en äldre version. (LÄS_MIG 11)
- Namnkontrollen i vyn Manuella rättningar prövar bara det rättade namnets form. Station och system prövas inte. Stämmer betyder inte att namnet är rätt för taggen, och Avviker betyder inte att rättningen är fel – det kan till exempel bero på att datamodellen saknar signalen. (LÄS_MIG 6.2.3)
- Minnet för Ångra av funktionsblock delas av alla som använder programmet med den här datamappen. Tas många eller stora funktionsblock bort efteråt, i något fönster, kan ett tidigare borttaget block inte längre läggas tillbaka. (LÄS_MIG 7.28)
- Gateway-export med namn enligt målmodellen: krockar mellan olika kopplingar eller mellan instanser syns bara i exportens kvitto, inte i Att åtgärda. Under Inställningar går det att skriva in namnet på ett målsystem med målmodellens namn som förval; gör inte det: exporten får då datamodellens namn och en egen exportlogg, och bara körningar med målmodellens namn märks i Exporthistoriken och får raden "Namn enligt målmodellen …" i Importinstruktion.txt. Versionen 2.8.0 har inte valet; exporter som görs där har datamodellens namn (LÄS_MIG 8.6.1, 11).
- Gateway-export med namn enligt målmodellen: får ett mål som är kopplat till ett funktionsblock samma namn som ett mål med källa i samma instans (till exempel Läge och Lage), står namnet i filen med det andra målets källa, men kvittot nämner namnet bland mål kopplade till funktionsblock som inte står i filen. Kontrollera källan för namnet i filen innan värdet för det blockkopplade målet ordnas i målsystemet. (LÄS_MIG 8.6.1)
- Gatewayfilerna är avsedda för import i målsystemet, inte för att öppnas i Excel. Beskrivningarna skrivs med texten ur underlaget och utan skydd mot formler. En beskrivning som börjar med =, +, - eller @ kan därför tolkas som en formel om filen öppnas i Excel eller ett annat kalkylprogram, och sparas filen därifrån kan innehållet ha ändrats. Det gäller också filer från tidigare versioner. (LÄS_MIG 8.6)
- Filerna med namn enligt målmodellen har fler nivåer i namnen (ett led per delobjekt) än filerna med datamodellens namn, och UaGateway-filen har O-rader för delobjekten. Hur produkterna tar emot dem är inte provat – prova importen i en testmiljö före drift (8.7). (LÄS_MIG 14)
- Typer och namn enligt målmodellen (edgeAggregator och NodeSet): obligatoriska mål utan källa, mål som är kopplade till ett funktionsblock och obligatoriska mål vars iFIX-tagg inte är med i exporten står i filen som variabler utan källa, utom när ett annat mål med samma NodeId står där (se nedan). De får inget värde från iFIX genom filen – se till att ingen klient eller funktion i målsystemet använder dem som värden från anläggningen förrän de har en källa. (LÄS_MIG 8.6.1)
- edgeAggregator med målmodellens typer: ett mål som står kvar i instansen utan källa har i listan att ta bort orsaken "Står kvar utan källa i instansen – ta bara bort kopplingen till iFIX-källan" – eller, när ett mål med samma NodeId är kopplat till ett funktionsblock, "Målet är nu kopplat till ett funktionsblock i TaggKontroll Pro". Ta bara bort kopplingen till iFIX-källan, inte variabeln. Instanser och variabler utan källa som inte står i en ny export finns inte i listan – jämför med den senaste fullständiga exporten. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: får två instanser samma NodeId när leden anpassas, står den senare inte som eget objekt. Av två objekt eller mål med samma NodeId står bara det ena i filen; det andra står varken i filen eller i mappningslistan. Blir två mål i samma instans lika (till exempel Läge och Lage) och har båda streck från källvariabler, gäller målet för den källvariabel som får namnet i gateway-exporten; är den källvariabelns tagg inte med i exporten (till exempel utanför urvalet), står det målet utan källa, eller inte alls om det är valfritt, och det andra målet står inte i filen. Har bara det ena en källa, står det målet; har inget av dem en källa, står ett av dem; vilket beror inte på ordningen i målmodellen (av Lage och Läge står Lage). Kvittot räknar krockarna och nämner de första – kontrollera dem innan filen används. För edgeAggregator står ett sådant mål som har exporterats förut inte heller i listan att ta bort, och det kan finnas kvar i målsystemet – kontrollera det där. I en export med bara ändringar räknar kvittot ett mål med krock bara när det har exporterats förut; förhandsvisningen av en fullständig export räknar alla. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: blir två delobjekt i en måltyp lika när leden anpassas (till exempel Motor och Mötor) och har båda något i filen, står bara ett av dem där; vilket beror inte på ordningen i målmodellen (av Motor och Mötor står Motor). Ett mål med källa under det andra kan då saknas i filen fast namnet står i gateway-exportens filer med namn enligt målmodellen; kvittot räknar det. Kontrollera måltyper med sådana delobjekt innan filen används. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: har en instans ingen tagg med i exporten och står en annan instans under den, står den bara som objekt ovanför den andra instansen, utan sina variabler, också de obligatoriska – med sin måltyp, eller utan målmodellens typ när den inte finns i Modellkopplingens instanslista (till exempel när alla dess taggar är undantagna från export eller ligger i inaktiva datakällor). Kontrollera sådana instanser innan filen används. (LÄS_MIG 8.6.1)
- Filerna med målmodellens typer är inte provade i edgeAggregator eller något annat målsystem. Prova importen i en testmiljö före drift. (LÄS_MIG 14)
- edgeAggregator med målmodellens typer: får en instans en annan måltyp utan att något av dess mål med källa blir nytt eller ändrat, räknas det inte som en ändring – en export med bara ändringar tar inte med instansen för den nya typens skull. Gör en fullständig export när en instans har fått en annan måltyp. Hur ett målsystem tar emot ett NodeId som byter typ är inte provat. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: alla variabler i filen, också de utan källa, är märkta som läsbara och skrivbara (AccessLevel 3), som i exporterna med datamodellens typer. Hur målsystemet använder märkningen är inte provat; ska variablerna utan källa bara gå att läsa, ordna det i målsystemet. (LÄS_MIG 8.6.1)
- GVL-vyn: i ett mycket smalt fönster (omkring 600 px brett) hamnar vyns ⋮ delvis utanför fönstret och under rälsen till vänster, och menyn går då inte att nå med musen. På den bredden finns Vad kontrolleras…, Läs in GVL-filer…, Källor… och Systemtyper… bara i den menyn. Gör fönstret bredare. (LÄS_MIG 7.27, 14)
- Programmet kör aldrig funktionsblocken mot värden i drift, skriver inte om dem i något målsystems språk och för inte över dem till något målsystem. Provkörningen och Alla kombinationer visar hur programmet räknar, inte hur målsystemet gör. (LÄS_MIG 7.28)
- Ett block är en funktion av aktuella värden: det har inget tillstånd, inga slingor och inga saknade värden. (LÄS_MIG 7.28)
- Har databasen fler eller större funktionsblock än programmets tak (till exempel efter en ändrad flyttfil) läses inga block, och kopplingstabellen är då inte komplett: ett mål som är kopplat till ett funktionsblock står som utan källa. Exportfrågan säger det. Ett enskilt block går då inte att ta bort i fönstret; ta bort kopplingen eller målmodellen med blocket. (LÄS_MIG 7.28)
- Provfallen och ett streck som ett funktionsblock har ersatt kommer inte tillbaka med Ångra. (LÄS_MIG 7.28)
- Ett uttryck som inte ryms i en cell i Excel står som en markering i cellen i stället för texten; i CSV-filen står texten hel. Excelfilerna och CSV-filerna med funktionsblock har inte öppnats i Excel eller LibreOffice, och hur de programmen visar en cell som är längre än en cell i Excel rymmer är inte provat – läs sådana filer i en textredigerare. (LÄS_MIG 7.28)
- En äldre version än 2.8.0 känner inte funktionsblocken, och 2.8.0 har inte valen med målmodellens namn och typer (LÄS_MIG 11).

## 2.9.0 – 2026-12-16

Funktionsversion: målmodellens namn och typer i gateway- och NodeSet-exporterna, namnkontroll i vyn Manuella rättningar och märkta tecken i Excelexporterna. Inga data tas bort, ingen omanalys behövs, och datamappen får inga nya tabeller eller kolumner. Villkoren (1.7) och licenserna är oförändrade, och 2.9.0 ingår i varje giltig licens. Agenten 1.5.11 har samma kod som i 2.8.0. Programmen är byggda med samma Go-version (1.27.5) och samma bibliotek som 2.8.0.

### Nytt
- Namnkontroll i vyn Manuella rättningar: kolumnen och filtret Namnkontroll. Det rättade namnet prövas mot den aktiva datamodellen och får utfallet Stämmer, Avviker eller Kan inte prövas, som i Samma rättning. Kontrollen prövar bara namnets form, inte om namnet är rätt för taggen. Byts datamodellen eller beteckningslistan görs namnkontrollen om, och en upplysning vid filtret säger det; rättningarna ändras inte. "Markera alla i urvalet" markerar ingenting och hämtar om listan, med ett besked, när datamodellen eller beteckningslistan har ändrats sedan listan hämtades. I ett smalt fönster döljs kolumnen sist av alla. "Exportera listan" har kolumnen sist. "Exportera egna rättningar" är oförändrad. (LÄS_MIG 6.2.3, 6.2.5)
- Gateway-export med namn enligt målmodellen: för Kepware, UaGateway, Cogent DataHub och Matrikon OPC UA Tunneller kan du välja Namn enligt målmodellen i stället för Namn enligt datamodellen (förvalt, samma filer som i 2.8.0). Ett mål för varje streck i Modellkopplingen; namnet är instansens station, system och komponent enligt datamodellen följt av målvariabelns sökväg i målmodellen, med varje led anpassat för sig (å, ä och ö blir a, a och o, varje följd av andra tecken än A–Z, a–z, 0–9 och _ blir ett understreck, understreck först och sist tas bort, ett led som börjar med en siffra får ett N först och ett led utan kvarvarande tecken heter X). Egna målsystem och en egen exportlogg, märkta "Namn enligt målmodellen" i Exporthistoriken; ändringar och borttagningslista räknas per målsystem. Kvittot och Importinstruktion.txt redovisar mål i filen, ihopslagna taggar, namnkrockar (ger två källvariabler i samma instans samma namn får det streck som skapades först namnet, och en undantagen tagg är aldrig källa till ett namn), mål som är kopplade till ett funktionsblock i TaggKontroll Pro (blockens logik ingår inte i filen), mål med två källor (konflikt) och obligatoriska mål utan källa. Listan Att åtgärda i Modellkopplingen har rader för mål i samma koppling som får samma namn och för mål som är kopplade till ett funktionsblock i TaggKontroll Pro. Krockarna är ett eget slag av varning som räknas på knappen Att åtgärda och på bladet Varningar i exporten av kopplingstabellen. För edgeAggregator finns i stället valet "Typer och namn enligt målmodellen" (nästa punkt). (LÄS_MIG 8.6.1, 7.19)
- edgeAggregator och NodeSet med målmodellens typer: i gateway-exporten för edgeAggregator och i kortet NodeSet kan du välja "Typer och namn enligt målmodellen". Varje instans blir ett objekt av kopplingens måltyp i målmodellen, och variablerna får målmodellens namn, datatyper och typer; målmodellen ingår inte i filen, filen hänvisar till den. Obligatoriska mål utan källa och mål som är kopplade till ett funktionsblock i TaggKontroll Pro står i filen som variabler utan källa, med en beskrivning som säger varför (blockens logik ingår inte i filen); valfria mål utan källa står där bara när en variabel under dem står i filen. Kvittot räknar målen utan källa och NodeId-krockarna (edgeAggregator: förhandsvisningen och Importinstruktion.txt; NodeSet: en kommentar först i filen). Exporten till edgeAggregator loggas med ett eget målsystem (exporthistorik, bara ändringar, lista att ta bort med orsaken "Står kvar utan källa i instansen – ta bara bort kopplingen till iFIX-källan"); NodeSet-exporten loggas inte. Valet visas när Modellkopplingen har en målmodell och minst ett typpar; förvalt är namn enligt datamodellen, valet sparas inte, och utan valet är exporterna till edgeAggregator och NodeSet oförändrade. Har målmodellen tillägg eller ändringar som är gjorda i TaggKontroll Pro går valet inte att göra, och exporten nekas med ett besked. Exporten kräver en licens, som övrig export. Filerna med målmodellens typer är inte provade i edgeAggregator eller något annat målsystem (se Känt). (LÄS_MIG 8.6.1)

### Ändrat
- Excelexporterna märker nu tecken som en Excelfil inte kan återge exakt. Det gäller styrtecken och följder som _x0041_. I cellen står tecknet �, och bladet Info får raden "Celler med utbytta tecken" med antalet. En text som är för lång för en cell ersätts med en markering och räknas på raden "Celler som inte ryms i Excel". Det gäller alla Excelexporter, inte bara kopplingstabellen. Saknar filen ett blad Info läggs ett till sist, bara när något har märkts. Filer utan sådana texter är oförändrade, och CSV berörs inte. I tidigare versioner kunde sådana tecken ändras i Excelfilen utan att det syntes, till exempel QQ_x0041_B till QQAB, och för långa texter kunde kortas. Har ni exporterat namn med sådana tecken till Excel och fört in dem i ett annat system, jämför dem med namnen i programmet. Filer med märkta celler kan ha ett blad mer än förut, sist: Info, eller "Info om cellerna" när filen redan har ett blad som heter Info. (LÄS_MIG 8.9.4)
- Funktionsblock: beskedet efter Byt måltyp står i singular när antalet är 1; beskedet efter Ångra har inget led om funktionsblock när inget block kom tillbaka; kopplingstabellens CSV-fil säger också när TaggKontroll Pro har satt en apostrof först i en cell i övriga kolumner; notisen om funktionsblock som programmet har tagit bort börjar "N funktionsblock har tagits bort automatiskt …" och räknar också block som tas bort när en ny koppling skapas (bara block som inte redan har tagits bort när programmet startade); frågan vid Ta bort kopplingen står i singular vid ett streck ("sitt streck", "dess streck"); Info-raden "Funktionsblock med utbytta tecken" i Excelfilen lyder "N – se Anmärkning på bladet Funktionsblock" (CSV-filens rad är oförändrad); receptets kolumn "Då blir värdet" ligger fast till höger i smala rutor; beskedet när ett block inte kan läggas tillbaka med Ångra slutar nu "Lägg till blocket på nytt om det behövs." (efter Ångra av en koppling eller ett byte "Lägg till det på nytt om det behövs." eller "Lägg till dem på nytt om det behövs.") i stället för att säga att texten inte finns kvar i programmet. (LÄS_MIG 7.28)
- Manuella rättningar: i vårt prov rymdes tabellen utan vågrät rullning i ett fönster som var 1 024 bildpunkter brett. (LÄS_MIG 6.2.3)

### Rättat
- GVL-kontrollen: sparas valet av slag eller valet för projektets egna systemtyper medan en annan körning pågår, säger beskedet nu att valet är sparat men att kontrollen inte kunde startas. Tidigare sade dialogen Vad kontrolleras… att valet av slag inte kunde sparas, fast det var sparat. (LÄS_MIG 7.27)

### Känt
- Namnkontrollen i vyn Manuella rättningar prövar bara det rättade namnets form. Station och system prövas inte. Stämmer betyder inte att namnet är rätt för taggen, och Avviker betyder inte att rättningen är fel – det kan till exempel bero på att datamodellen saknar signalen. (LÄS_MIG 6.2.3)
- Minnet för Ångra av funktionsblock delas av alla som använder programmet med den här datamappen. Tas många eller stora funktionsblock bort efteråt, i något fönster, kan ett tidigare borttaget block inte längre läggas tillbaka. (LÄS_MIG 7.28)
- Gateway-export med namn enligt målmodellen: krockar mellan olika kopplingar eller mellan instanser syns bara i exportens kvitto, inte i Att åtgärda. Under Inställningar går det att skriva in namnet på ett målsystem med målmodellens namn som förval; gör inte det: exporten får då datamodellens namn och en egen exportlogg, och bara körningar med målmodellens namn märks i Exporthistoriken och får raden "Namn enligt målmodellen …" i Importinstruktion.txt. Versionen 2.8.0 har inte valet; exporter som görs där har datamodellens namn (LÄS_MIG 8.6.1, 11).
- Gateway-export med namn enligt målmodellen: får ett mål som är kopplat till ett funktionsblock samma namn som ett mål med källa i samma instans (till exempel Läge och Lage), står namnet i filen med det andra målets källa, men kvittot nämner namnet bland mål kopplade till funktionsblock som inte står i filen. Kontrollera källan för namnet i filen innan värdet för det blockkopplade målet ordnas i målsystemet. (LÄS_MIG 8.6.1)
- Gatewayfilerna är avsedda för import i målsystemet, inte för att öppnas i Excel. Beskrivningarna skrivs med texten ur underlaget och utan skydd mot formler. En beskrivning som börjar med =, +, - eller @ kan därför tolkas som en formel om filen öppnas i Excel eller ett annat kalkylprogram, och sparas filen därifrån kan innehållet ha ändrats. Det gäller också filer från tidigare versioner. (LÄS_MIG 8.6)
- Filerna med namn enligt målmodellen har fler nivåer i namnen (ett led per delobjekt) än filerna med datamodellens namn, och UaGateway-filen har O-rader för delobjekten. Hur produkterna tar emot dem är inte provat – prova importen i en testmiljö före drift (8.7). (LÄS_MIG 14)
- Typer och namn enligt målmodellen (edgeAggregator och NodeSet): obligatoriska mål utan källa, mål som är kopplade till ett funktionsblock och obligatoriska mål vars iFIX-tagg inte är med i exporten står i filen som variabler utan källa, utom när ett annat mål med samma NodeId står där (se nedan). De får inget värde från iFIX genom filen – se till att ingen klient eller funktion i målsystemet använder dem som värden från anläggningen förrän de har en källa. (LÄS_MIG 8.6.1)
- edgeAggregator med målmodellens typer: ett mål som står kvar i instansen utan källa har i listan att ta bort orsaken "Står kvar utan källa i instansen – ta bara bort kopplingen till iFIX-källan" – eller, när ett mål med samma NodeId är kopplat till ett funktionsblock, "Målet är nu kopplat till ett funktionsblock i TaggKontroll Pro". Ta bara bort kopplingen till iFIX-källan, inte variabeln. Instanser och variabler utan källa som inte står i en ny export finns inte i listan – jämför med den senaste fullständiga exporten. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: får två instanser samma NodeId när leden anpassas, står den senare inte som eget objekt. Av två objekt eller mål med samma NodeId står bara det ena i filen; det andra står varken i filen eller i mappningslistan. Blir två mål i samma instans lika (till exempel Läge och Lage) och har båda streck från källvariabler, gäller målet för den källvariabel som får namnet i gateway-exporten; är den källvariabelns tagg inte med i exporten (till exempel utanför urvalet), står det målet utan källa, eller inte alls om det är valfritt, och det andra målet står inte i filen. Har bara det ena en källa, står det målet; har inget av dem en källa, står ett av dem; vilket beror inte på ordningen i målmodellen (av Lage och Läge står Lage). Kvittot räknar krockarna och nämner de första – kontrollera dem innan filen används. För edgeAggregator står ett sådant mål som har exporterats förut inte heller i listan att ta bort, och det kan finnas kvar i målsystemet – kontrollera det där. I en export med bara ändringar räknar kvittot ett mål med krock bara när det har exporterats förut; förhandsvisningen av en fullständig export räknar alla. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: blir två delobjekt i en måltyp lika när leden anpassas (till exempel Motor och Mötor) och har båda något i filen, står bara ett av dem där; vilket beror inte på ordningen i målmodellen (av Motor och Mötor står Motor). Ett mål med källa under det andra kan då saknas i filen fast namnet står i gateway-exportens filer med namn enligt målmodellen; kvittot räknar det. Kontrollera måltyper med sådana delobjekt innan filen används. (LÄS_MIG 8.6.1)
- Typer och namn enligt målmodellen: har en instans ingen tagg med i exporten och står en annan instans under den, står den bara som objekt ovanför den andra instansen, utan sina variabler, också de obligatoriska – med sin måltyp, eller utan målmodellens typ när den inte finns i Modellkopplingens instanslista (till exempel när alla dess taggar är undantagna från export eller ligger i inaktiva datakällor). Kontrollera sådana instanser innan filen används. (LÄS_MIG 8.6.1)
- Filerna med målmodellens typer är inte provade i edgeAggregator eller något annat målsystem. Prova importen i en testmiljö före drift. (LÄS_MIG 14)
- edgeAggregator med målmodellens typer: får en instans en annan måltyp utan att något av dess mål med källa blir nytt eller ändrat, räknas det inte som en ändring – en export med bara ändringar tar inte med instansen för den nya typens skull. Gör en fullständig export när en instans har fått en annan måltyp. Hur ett målsystem tar emot ett NodeId som byter typ är inte provat. (LÄS_MIG 8.6.1)
- Gateway-export med namn eller typer enligt målmodellen: har urvalet bara taggar vars alla streck går till mål som inte kommer med i filen på grund av en krock (om målnamnet eller, med målmodellens typer, om NodeId), nekas exporten med beskedet "urvalet innehåller inga analyserade taggar att exportera". Har urvalet också taggar utan koppling, lyder beskedet "Urvalet ger inga mål enligt målmodellen – N taggar saknar koppling till målmodellen", och talet räknar bara taggarna utan koppling. Beskedet nämner inte krocken. NodeSet-exporten skrivs ändå. Vid en krock mellan mål i samma instans kommer taggens mål inte i filen med ett annat urval heller, så länge den andra källvariabeln får namnet – kontrollera krocken, eller välj namn enligt datamodellen. (LÄS_MIG 8.6.1, 14)
- Typer och namn enligt målmodellen: alla variabler i filen, också de utan källa, är märkta som läsbara och skrivbara (AccessLevel 3), som i exporterna med datamodellens typer. Hur målsystemet använder märkningen är inte provat; ska variablerna utan källa bara gå att läsa, ordna det i målsystemet. (LÄS_MIG 8.6.1)
- GVL-vyn: i ett mycket smalt fönster (omkring 600 px brett) hamnar vyns ⋮ delvis utanför fönstret och under rälsen till vänster, och menyn går då inte att nå med musen. På den bredden finns Vad kontrolleras…, Läs in GVL-filer…, Källor… och Systemtyper… bara i den menyn. Gör fönstret bredare. (LÄS_MIG 7.27, 14)
- Programmet kör aldrig funktionsblocken mot värden i drift, skriver inte om dem i något målsystems språk och för inte över dem till något målsystem. Provkörningen och Alla kombinationer visar hur programmet räknar, inte hur målsystemet gör. (LÄS_MIG 7.28)
- Ett block är en funktion av aktuella värden: det har inget tillstånd, inga slingor och inga saknade värden. (LÄS_MIG 7.28)
- Har databasen fler eller större funktionsblock än programmets tak (till exempel efter en ändrad flyttfil) läses inga block, och kopplingstabellen är då inte komplett: ett mål som är kopplat till ett funktionsblock står som utan källa. Exportfrågan säger det. Ett enskilt block går då inte att ta bort i fönstret; ta bort kopplingen eller målmodellen med blocket. (LÄS_MIG 7.28)
- Provfallen och ett streck som ett funktionsblock har ersatt kommer inte tillbaka med Ångra. (LÄS_MIG 7.28)
- Ett uttryck som inte ryms i en cell i Excel står som en markering i cellen i stället för texten; i CSV-filen står texten hel. Excelfilerna och CSV-filerna med funktionsblock har inte öppnats i Excel eller LibreOffice, och hur de programmen visar en cell som är längre än en cell i Excel rymmer är inte provat – läs sådana filer i en textredigerare. (LÄS_MIG 7.28)
- En äldre version än 2.8.0 känner inte funktionsblocken, och 2.8.0 har inte valen med målmodellens namn och typer (LÄS_MIG 11).

## 2.8.0 – 2026-12-15

Funktionsversion för Modellkopplingen: funktionsblock mellan en källa och ett mål. Analysen, taggtabellen och exporterna av taggar ändras inte. Datamappen får två nya tabeller för funktionsblock. Villkoren (version 1.7) och licenserna är oförändrade. Agenten (1.5.11) har samma kod som i 2.7.0.

### Nytt
- Funktionsblock i Modellkopplingen: mellan källa och mål kan du lägga ett funktionsblock – ett eget uttryck eller ett recept (till exempel Invertera, Skala eller Boolean → uppräkning) – som beskriver hur målvariabelns värde räknas fram ur en eller flera källvariabler. Blocket sparas i datamappen och står som källa i kopplingstabellen. TaggKontroll Pro kör aldrig blocken mot värden i drift, skriver inte om dem i något målsystems språk och för inte över dem till något målsystem. (LÄS_MIG 7.28)
- Kontrollen mot modellerna ger fem statusar: Inga fel vid kontrollen, Ofullständigt, Fel i blocket, Trasigt (ändrad databas) och Måltypen har bytts. Inga fel vid kontrollen säger inget om vilka värden blocket ger i målsystemet, och bara ett sådant block är källa till sina mål, och bara när målet inte också har ett streck eller ett annat block (konflikt). (LÄS_MIG 7.28)
- Provkörning med egna exempelvärden. Provkörningen visar hur programmet räknar, inte hur målsystemet gör – pröva logiken i målsystemet innan den används i drift. För block vars ingångar är Boolean eller uppräkningar visar Alla kombinationer vilket värde blocket ger för varje kombination av ingångarnas värden, så som programmet räknar – inte en ingång som saknar värde, inte vilka kombinationer som förekommer i anläggningen och inte hur målsystemet räknar. (LÄS_MIG 7.28)
- Ett borttaget funktionsblock som gick att kontrollera utan fel kan läggas tillbaka med Ångra i samma fönster i upp till 30 minuter, men inte efter omstart eller inläst flyttfil. (LÄS_MIG 7.28)
- Kopplingstabellens export tar med blockens uttryck som text i programmets eget språk (kolumnen Blockets uttryck och, i Excel, bladet Funktionsblock) – en beskrivning för den som för in logiken i målsystemet. (LÄS_MIG 7.19, 7.28)
- Har en koppling fått en annan måltyp sedan blocket sparades, till exempel i en äldre version, står blocket som Måltypen har bytts och är inte källa till målen förrän det har sparats igen. (LÄS_MIG 7.28)

### Ändrat
- Kopplingstabellen har fyra kolumner till, ett blad och en rad i Info när någon koppling har funktionsblock; utan block är filen som i 2.7.0. (LÄS_MIG 7.19)
- Byter du måltyp för en koppling med funktionsblock, eller tar bort kopplingen, tas blocken bort, och frågan anger antalet streck och funktionsblock och hur många av dem som kan läggas tillbaka med Ångra; texten i de övriga försvinner. Ångra lägger tillbaka blocken med kopplingen eller måltypen bara i samma fönster och i upp till 30 minuter, om deras mål inte har fått någon annan källa och de fortfarande går att kontrollera utan fel mot modellerna med samma typer – inte efter omstart, inläst flyttfil eller omladdat fönster, inte om kopplingen har ändrats i ett annat fönster och inte om många andra funktionsblock har tagits bort efter det. Ta bort målmodellen tar bort blocken och går inte att ångra. En ny fil för målmodellen tar inte bort block: utgångar vars mål försvinner får Mål saknas. Byter måltypen namn eller namnrymd följer blocken med. (LÄS_MIG 7.18, 7.28)
- Redigeraren för funktionsblock: Spara, Kör och Alla kombinationer väntar in kontrollen, stängs redigeraren med osparade ändringar ställs en fråga (Kasta ändringarna kastar dem, också en text som du har lagt undan), och ett borttaget block som inte går att kontrollera utan fel kan inte läggas tillbaka med Ångra (frågan säger det). (LÄS_MIG 7.28)
- Kopplingstabellens Excelfil med funktionsblock byter tecken som Excel inte kan återge exakt mot tecknet � i alla celler, också i blockens namn och portar; blockens celler märks och räknas, övriga räknas på Info-raden "Andra celler med utbytta tecken". CSV-filen byter inga tecken utanför blocken. Ett mål med både ett funktionsblock och ett streck, eller flera funktionsblock, står som konflikt (två källor) oavsett blockens status, och inget av dem är källa förrän konflikten är löst i TaggKontroll Pro. (LÄS_MIG 7.28)
- Läsläget och demoläget: kontrollen, provkörningen och Alla kombinationer för ett funktionsblock ändrar ingenting och går att använda. I läsläget går det inte att spara, ta bort eller lägga tillbaka block med Ångra. I demoläget (högst 200 taggar utan licens) går det, men exporten av kopplingstabellen nekas. Att det går i läsläget eller demoläget ger ingen rätt att använda produktionsdata utan licens; demoläget får bara användas för utvärdering med testdata (villkoren punkterna 3.3 och 4.1). (LÄS_MIG 10)
- Blocken följer med i flyttfilen. De körs inte när flyttfilen läses in; kommer flyttfilen från någon annan, granska blocken innan ni använder dem. (LÄS_MIG 11)

### Känt
- Äldre versioner (2.7.0 och tidigare) visar inte blocken och varnar inte för dem: där står ett mål som styrs av ett block som utan källa, och kopplingstabellen som exporteras där nämner inga block. Tar en äldre version bort en koppling eller en målmodell med funktionsblock, tar 2.8.0 bort blocken – med texten i dem – när programmet startar nästa gång. Gör därför en säkerhetskopia innan datamappen öppnas i en äldre version. En äldre version hindrar inte att kopplingar och streck som rör blocken ändras; ett streck som läggs på ett mål som ett block styr ger Konflikt (två källor) när datamappen öppnas i 2.8.0 igen, en koppling med annan måltyp ger Måltypen har bytts, och Modellkoppling visar antalet borttagna block i en notis som står kvar tills du stänger den. Texten i de borttagna blocken går inte att få tillbaka i programmet; den finns bara kvar i en säkerhetskopia som togs innan. (LÄS_MIG 11)
- Provkörningen och Alla kombinationer visar hur programmet räknar, inte hur målsystemet gör.
- Har databasen fler eller större block än programmets tak läses inga block, och kopplingstabellen är då inte komplett. (LÄS_MIG 7.28)
- Ett uttryck som inte ryms i en cell i Excel står som en markering i cellen; i CSV-filen står texten hel och ska läsas i en textredigerare, eftersom Excel kan korta den. (LÄS_MIG 7.19, 7.28)
- Provfallen och ett streck som ett block har ersatt kommer inte tillbaka med Ångra. Tas många andra block bort efter ditt kan Ångra inte längre lägga tillbaka det, och texten i det finns då inte kvar i programmet; frågan nämner det allmänt, och beskedet efter Ångra säger det.
- Excelfilerna med funktionsblock har inte öppnats i Excel eller LibreOffice, bara lästs tillbaka med programmets eget bibliotek, och prövningen där har inte hittat någon text som ändrats utan att vara märkt. En fil utan funktionsblock och övriga Excelexporter avkodar fortfarande följder som `_x0041_` i namn. Hur Excel eller LibreOffice visar en cell i CSV-filen som är längre än en cell i Excel rymmer är inte heller provat – läs sådana filer i en textredigerare.

## 2.7.0 – 2026-12-15

Funktionsversion för GVL-kontrollen: valet att ta med eller dölja projektets egna systemtyper, och en lista över systemtyperna i GVL-filerna. Analysen, taggtabellen och exporterna av taggar ändras inte. Dessutom ändras beteckningslistan i läsläget, två notiser om fönstrets val utan giltig licens läggs till, och GVL-kontrollen blir snabbare med många komponenttyper. Villkoren (version 1.7) och licenserna är oförändrade. Agenten 1.5.11 har samma kod som i 2.6.0 (byggd och signerad på nytt).

### Nytt
- GVL-kontrollen: under Vad kontrolleras… väljer du om rader i projektets egna systemtyper ska tas med eller döljas, för hela vyn eller per fil. Avvikelserna i dolda rader – också fel – redovisas inte, bara antalet; skåp med dolda rader får ◐, aldrig ✓, och antalet dolda fel står i vyn, exporten och rapporten. Valet gäller alla som använder datamappen. (LÄS_MIG 7.27, 8.3.4)
- GVL-kontrollen: nya listan Systemtyper (vyns ⋮-meny → Systemtyper…) visar vilka systemtyper som står i de kontrollerade GVL-filerna och om namnet finns i datamodellen, för alla stationer, en station eller ett skåp. Listan går att söka i, sortera och exportera, och en typ med avvikelser filtrerar tabellen. Tabellen har en ny kolumn, Systemtyp. (LÄS_MIG 7.27)
- Exporten och rapporten har nya rader och kolumner om dolda rader, och exportens filnamn får _dolda-rader_ före datumet när omfånget har dolda rader. Ett skåp där bara de dolda raderna har avvikelser får en egen fil i zip-filen. (LÄS_MIG 7.27, 8.3.4)
- Supportpaketets gvlkontroll.csv har nya rader med bara antal, och bara när något avviker från förvalet. (LÄS_MIG 15.3)
- Två notiser: en visas en gång när fönstret öppnas utan giltig licens och val i Belägg eller Avstängda namnregler finns sparade ("Valen i Belägg och Avstängda namnregler används inte utan en giltig licens …"), och en visas när fönstrets val inte kan sparas utan giltig licens ("Fönstrets val … har inte sparats …"). (LÄS_MIG 6.1)

### Ändrat
- I läsläget går det inte längre att läsa in en fil till beteckningslistan (förut lästes filen in men listan kunde inte aktiveras). Läs in fil…, Använd den inbyggda listan, Slå på med valda discipliner, Spara disciplinvalet, Aktivera och Stäng av är grå i läsläget; i demoläget fungerar allt som förut. (LÄS_MIG 6.13, 10)
- Exporten av egna rättningar utelämnar ett namn som blir längre än 256 tecken i den form det skrivs i filen (styrtecken visas som kod, och ett namn som börjar med =, +, - eller @ får ett skyddstecken); inget namn kortas, och antalet står på raden Utelämnade. I 2.6.0 kunde ett sådant namn i stället kortas med … i filen. (LÄS_MIG 6.2.3)
- GVL-kontrollen är snabbare med en datamodell som har många komponenttyper: i vårt prov med 4 000 komponenttyper och 20 000 signalrader tog den ca 0,1–0,2 s mot 12–18 s i 2.6.0, med samma resultat. Det nya arbetssättet har ett tak för minnet; när taket nås, till exempel i en datamodell som är byggd för att belasta kontrollen, kan kontrollen ta ungefär lika lång tid som i 2.6.0. (LÄS_MIG 7.27)
- GVL-kontrollen: förklaringen av slaget Projekttyp har fått en mening om dolda rader, och brytaren Visa projekttyper som upplysning säger att den bara gäller upplysningen. Meningen "inga fel eller varningar" blir "inga fel eller varningar bland raderna som visas" när dolda rader har fel eller varningar.
- Valet av projektets egna systemtyper kan ändras med giltig licens och i demoläget, men inte i läsläget.
- Med förvalet Ta med raderna och utan eget val per fil är resultatet, exporten och rapporten som i 2.6.0, bortsett från texterna ovan.

### Känt
- Valet och listan Systemtyper är inte provade mot verkliga GVL-filer.
- Har datamodellen inget gemensamt prefix räknas varje typ som inte finns i datamodellen som projektets egen – också en felstavad – och Dölj döljer då också deras fel. Granska typerna i listan innan raderna döljs.
- Ett val för en enskild fil kör om kontrollen för alla filer, och filens val följs inte när filen flyttas i källan.
- Är det som redan är sparat av fönstrets val så stort att det inte kan sparas utan giltig licens, sparas inga ändringar av valen förrän en giltig licens har lästs in, och notisen om att valen inte sparats visas då varje gång fönstret öppnas. (LÄS_MIG 6.1)
- En äldre version (2.6.0 och 2.5.0) känner inte valet: en kontroll med dolda rader visas där med raden att kontrollens regler har ändrats och med ◐, aldrig ✓, och de dolda raderna står som inte kontrollerade. Flyttfiler går att läsa in åt båda hållen. (LÄS_MIG 11)
- En äldre version som öppnar datamappen skriver en varningsrad i sin logg om att datamappen har öppnats av en nyare version, och den skriver om viss intern bokföring i databasen. Inga användardata ändras. (LÄS_MIG 11)
- Ändras valet för projektets egna systemtyper medan en kontroll pågår, sparas valet men kontrollen startas inte om; vyn säger då att valet har ändrats sedan kontrollen, och du väljer Kontrollera igen. (LÄS_MIG 7.27)
- I ett mycket smalt fönster (omkring 600 px brett) går menyn ⋮ i vyn GVL-kontroll inte att nå med musen, och på den bredden finns Vad kontrolleras…, Läs in GVL-filer…, Källor… och Systemtyper… bara i den menyn. Gör fönstret bredare. Menyns placering är densamma som i 2.6.0. (LÄS_MIG 7.27)

## 2.6.0 – 2026-12-15

Motiveringen till de föreslagna namnen visas bara med en giltig licens, egna rättningar kan alltid exporteras, och licens- och användarvillkoren har ny version, 1.7, som ska godkännas när programmet startas första gången efter uppdateringen. Dessutom två rättningar i GVL-kontrollen. Ändringen om motiveringen gäller också den som har eller har haft en licens: när en licens har gått ut eller spärrats, och i demoläget, visas förslaget och bedömningen men inte motiveringen, inte heller för taggar som analyserades medan licensen gällde. Inget tas bort, och med en giltig licens ändras ingenting. Datamappen får inga nya tabeller eller kolumner, och ingen omanalys behövs. Agenten 1.5.11 har samma kod som 1.5.10 i 2.5.0 (byggd och signerad på nytt, med de nya villkoren): startar ni den nya filen som tjänst måste villkoren godkännas med `-godkann-villkor` först.

### Nytt
- Egna rättningar kan exporteras i alla licenslägen (Manuella rättningar → Exportera egna rättningar), också i demoläget och när licensen har gått ut. Filen innehåller bara rättningar som användarna själva har gjort. Rättningar som är lika med programmets förslag, rättningar som behåller ett bekräftat förslag, rättningar som inte kunde jämföras och rättningar med för långa namn följer inte med; antalet anges i filen. (LÄS_MIG 6.2.3)
- Villkor, version 1.7 (VILLKOR.md): ändringarna gäller vad programmet visar när ingen licens gäller (regelverket, avsnitt 2 och punkt 12.7) och export av egna rättningar i läsläget (punkterna 3.3, 5.3 och 15.6), med följdändringar i punkterna 12.2 och 14.1. Varje användare godkänner villkoren första gången programmet startas efter uppdateringen. (LÄS_MIG 4.5)
- Varningen före en licens utgång nämner att motiveringen inte visas och de flesta exporter är spärrade efter utgången, och uppmanar att exportera det som behövs medan licensen gäller. (LÄS_MIG 10)

### Ändrat
- Utan giltig licens (demoläget, och när en licens har gått ut eller spärrats) visas inte motiveringen, Förklaringen av namnets delar, Belägg, regelkatalogen, reglernas id och namn eller vilka namnregler som är avstängda. I rapporter och supportpaket som skapas utan giltig licens står en upplysning i stället. Val i filtren Belägg och Avstängda namnregler, i filtret och i Sparade filter, används inte utan giltig licens; de sätts tillbaka med en giltig licens i de filter som inte har ändrats under tiden (LÄS_MIG 6.1). Förslaget och bedömningen visas som förut. Läser ni in en giltig licens visas allt igen utan ny analys. (LÄS_MIG 6.12 och 10)
- Programmets förslag för ett namn som skrivs in fritt i namnkontrollen visas bara med en giltig licens. Kontrollen mot datamodellen visas som förut. (LÄS_MIG 6.2)
- Samma rättning: utan giltig licens visas inte rutan Samma namnregel för ledet. (LÄS_MIG 6.2.5)
- Lärda regler: utan giltig licens visas bytet utan programmets namnregel ("samma namnregel som i rättningarna" i stället för regelns namn), och rutan om regeln i detaljpanelen visas inte. Regeln avgränsas och tillämpas som förut. (LÄS_MIG 6.2.7)
- Exporthistoriken visar inte filtren Belägg och Avstängda namnregler utan giltig licens. (LÄS_MIG 8.1)
- Supportpaketet: läses en licens in, eller går en licens ut eller spärras, mellan förhandsvisningen och Skapa och spara skapas inget paket, och förhandsvisningen görs om i det nya läget. (LÄS_MIG 15.3)
- GVL-kontroll: tiden för Kontrollera igen växer inte längre med antalet rader i bladet Komponenter som har samma systemtyp och komponenttyp. Fält som en datatyp ärver från sin bastyp har ett tak; över taket prövas inga fältled i datatypen, och raderna står under Kunde inte tolkas. Taket nås bara med ovanligt stora datamodeller. (LÄS_MIG 7.27)

### Känt
- Utan giltig licens delas listan Byten som passar fler taggar inte upp efter namnregel, så en rad kan gälla fler taggar.
- Utan giltig licens sparas inte fönstrets val (bland annat filtret och Sparade filter) när de är mycket stora, och ingen notis visas; det som redan var sparat är oförändrat. (LÄS_MIG 6.1)
- Regeln för komponenter med flera led, komponenttyper hämtade ur bladet Komponenter och tolkningen av en komponenttyp som den yttre komponentens typ är inte provade mot verkliga GVL-filer. Granska avvikelserna med ⇡ innan något ändras i GVL-filen eller i PLC-programmet (villkoren avsnitt 10.1).

## 2.5.0 – 2026-12-14

Funktionsversion för GVL-kontrollen: rader i system med projektets egna systemtyper prövas mot komponentens typ, och kontrollen räknar med fält som en datatyp ärver från sin bastyp i datamodellen. Analysen, taggtabellen och exporterna av taggar ändras inte. Programmen är byggda med samma Go-version och samma bibliotek som 2.4.1. Villkoren (VILLKOR.md 1.6) och licenserna är oförändrade. Agenten är 1.5.10 med samma kod som i 2.4.1 (byggd och signerad på nytt) och behöver inte bytas.

### Nytt
- GVL-kontroll: rader i ett system vars systemtyp är projektets egen prövas mot radens komponenttyp också när komponenten har flera led, till exempel en underkomponent. De kan få avvikelser för variabeltyp, obligatoriska signaler, komponentens beteckning och datauppgifter – eller inga. Förut stod de under Kunde inte tolkas. Att komponenten finns i systemet kan inte kontrolleras. (LÄS_MIG 7.27)
- GVL-kontroll: anger raden den yttre komponentens typ och finns signalen i en delkomponent till den, får raden ett Fel om att Komponenttyp ska avse den innersta komponenten. Att typen avser den yttre komponenten är programmets antagande, och det står i avvikelsen. (LÄS_MIG 7.27)
- GVL-kontroll: rader som prövats mot komponentens typ räknas som kontrollerade, och datauppgifterna prövas också på dem. Skåpet får fortfarande ◐ och aldrig ✓ av de raderna. Vyn, exporten och rapporten anger hur många rader som prövats så långt komponentens typ medger. (LÄS_MIG 7.27, 8.3.4)
- GVL-kontroll: är Komponenttyp tom på en sådan rad används komponenttypen från bladet Komponenter i samma fil. Det är programmets antagande och märks med ⇡, ett tillägg i avvikelsens text, kolumnen Typer hämtade från i exporten och en egen ⓘ-rad i vyn. (LÄS_MIG 7.27)
- GVL-kontroll: samma tolkning av komponenter med flera led och samma hämtning av en tom Komponenttyp gäller rader i system vars systemtyp har datamodellens prefix men inte finns i datamodellen. Tolkningen av komponenter med flera led gäller också rader där Systemtyp är tom. (LÄS_MIG 7.27)
- Supportpaketets gvlkontroll.csv har nya rader med bara antal. (LÄS_MIG 15.3)

### Ändrat
- GVL-kontroll, Tidkanaler: typer hämtas inte längre ur ett blad Komponenter som saknar en kolumn som kontrollen kräver. Kanalrader som förut prövades med typer därifrån står då under Kunde inte tolkas. Kanalrader vars hämtade typ inte finns i datamodellen eller är projektets egen får en ny orsak som pekar på typen i stället för på indexet; antalen ändras inte. (LÄS_MIG 7.27)
- GVL-kontroll: är signalens datatyp i datamodellen en undertyp till en annan datatyp, räknar kontrollen nu också med de fält som datatypen ärver från bastypen, till exempel fälten V och Enhet. Förut kunde en rad med ett sådant fält få Fel (Fältet finns inte i datatypen) eller stå under Kunde inte tolkas. Datatyp och Enhet kan därför prövas på fler rader, så andra avvikelser kan visas där de inte visades förut. Det gäller alla system, också när systemtypen finns i datamodellen. (LÄS_MIG 7.27)
- GVL-kontroll: efter Kontrollera igen kan antalen och ✓/◐ ändras. Resultat från 2.4.1 och 2.4.0 står kvar, med raden "Kontrollens regler har ändrats", tills du väljer Kontrollera igen. Filerna behöver inte läsas in igen. (LÄS_MIG 7.27, 11)

### Känt
- Regeln för komponenter med flera led, komponenttyper hämtade ur bladet Komponenter och tolkningen av en komponenttyp som den yttre komponentens typ är inte provade mot verkliga GVL-filer. Granska avvikelserna med ⇡ och avvikelserna som säger att programmet tolkat komponenttypen som den yttre komponentens typ innan något ändras i GVL-filen eller i PLC-programmet (villkoren avsnitt 10.1).
- När systemtypen är projektets egen kan kontrollen inte se om komponenten finns i systemet. Ett skåp med sådana rader får ◐, aldrig ✓.
- Kontrollera igen tar längre tid än förut för filer med många rader i system med projektets egna systemtyper.
- I 2.4.1 visas rader med de nya orsakerna under Kunde inte tolkas med orsaken "filen kunde inte läsas", som inte stämmer för de raderna. (LÄS_MIG 11)

## 2.4.1 – 2026-12-14

Säkerhetsuppdatering utan funktionsändringar. Byt TaggKontrollPro.exe och TaggKontrollAgent.exe (agenten är 1.5.10); inga data ändras och ingen omanalys behövs. Villkoren (VILLKOR.md 1.6) och licenserna är oförändrade.

### Säkerhet
- Programmen är byggda med Go 1.27.5, som rättar sex sårbarheter i Go:s standardbibliotek (GO-2026-7037, -7038, -7039, -7049, -7051 och -7052), och biblioteket golang.org/x/net är uppdaterat till v0.64.0. Sårbarheterna offentliggjordes efter att 2.4.0 publicerades.
- Enligt vår granskning kan ingen av sårbarheterna ge någon åtkomst till programmen eller till era data.
- I 2.4.0 kan tre av dem (7037, 7038 och 7039) tillfälligt få TaggKontroll Pro att använda mycket processor och minne. Märkbart blir det bara för någon som redan har åtkomst till programmets gränssnitt på samma dator, eller för en parad iFIX-agent. Före parningen är agentkanalens första meddelande begränsat till 64 kB, och där har vi mätt effekten till millisekunder per försök. I TaggKontrollAgent 1.5.9 nås bara 7038, och bara med meddelanden från det parade huvudprogrammet.
- De övriga tre (7049, 7051 och 7052) nås inte i programmen. De gäller HTTP/2 och omvänd proxy, anslutningar via en HTTPS-proxy och omvandling av internationella domännamn.
- Rättningarna finns i 2.4.1 och agenten 1.5.10. Äldre versioner har inte rättningarna.
- Vi bedömer risken som låg och rekommenderar uppdatering i vanlig ordning.

## 2.4.0 – 2026-12-10

Funktionsrelease för GVL-kontrollen och menyn. Analysen, namnförslagen, exporterna av taggar och rapporten Signaler per typ ändras inte. Villkoren (VILLKOR.md 1.6) och licenserna är oförändrade. Agenten är 1.5.9 (bara menyvägen ändrad).

### Nytt
- GVL-vyn: filter per kolumn i tabellen (filterknapp i varje rubrik, värdelista med antal, sortering, brickor och Rensa). Programmets egna värden står sist inom parentes. Filtren sparas per användare. (LÄS_MIG 7.27)
- GVL-vyn: kolumnbredd som går att ändra (dra i kanten, dubbelklick, Skift + pil, Återställ kolumnbredder under Kolumner…). Bredderna sparas per användare. (LÄS_MIG 7.27)
- Menyn Mer har undermenyerna Data och System, som fälls ut på plats. (LÄS_MIG 1.1 och 5.6)
- GVL-kontroll: en rad som saknar både systemtyp och komponenttyp står under Kunde inte tolkas med en egen orsak, med eller utan index. (LÄS_MIG 7.27)
- GVL-kontroll: kanalrader i Tidkanaler med tomma typer kontrolleras med typerna från komponentraden ovanför eller från bladet Komponenter. Det är programmets antagande, och avvikelser som använder typerna märks med ⇡. (LÄS_MIG 7.27)
- GVL-kontroll: bannern om filer som lästes in med en äldre version säger vad som är okänt, med knappen Läs in igen… (LÄS_MIG 7.27)
- GVL-kontroll: filtret Markering väljer rader, och med filtret valt står tecknet ⚑ på de rader som visas för sin markering. (LÄS_MIG 7.27)
- Supportpaketets gvlkontroll.csv har nya rader med bara antal. (LÄS_MIG 15.3)

### Ändrat
- GVL-kontroll: efter Kontrollera igen kan antalet under Kunde inte tolkas öka (rader utan både Systemtyp och Komponenttyp räknas inte längre som kontrollerade) och minska i Tidkanaler (hämtade typer). Avvikelser i Systemtyp och Komponenttyp står bara på raden där typen står. Ett skåp kan gå från ✓ till ◐ eller omvänt. (LÄS_MIG 7.27)
- GVL-kontroll: metoder i datamodellen räknas inte som signaler. (LÄS_MIG 7.27)
- Frågan Stoppa TaggKontroll Pro för alla har ny text och Avbryt förvald. Programmet stoppas inte medan en inläsning, analys eller ett annat jobb pågår. (LÄS_MIG 4.4)
- Kör om analysen är grå i läsläget och medan ett jobb pågår. (LÄS_MIG 5.6)
- Menyvägarna i programmets texter och i handboken är ändrade till Mer → Data → … och Mer → System → … Migreringsrapporten har den nya menyvägen på tre rader; rapportens text skiljer sig från 2.3.0 på de raderna.
- Agenten 1.5.9: menyvägen i två besked och i LÄS_MIG_AGENT.txt.

### Rättat
- Rubrikraden i GVL-tabellen följer med när tabellen rullar i sidled i ett smalt fönster.

### Känt
- Hämtade typer i GVL-kontrollen är programmets antagande och är inte provade mot verkliga GVL-filer.
- Kolumnen Avvikelse saknar värdelista. I kolumnen Rad kan "hela filen, N rader" kortas med … i en smal kolumn.
- Index räknade från 0 godtas utan anmärkning.

## 2.3.0 – 2026-12-10

Rättningsrelease. Modellkopplingens instanslista, GVL-kontrollen, exporten och Obligatorisk/Valfri är rättade eller ändrade. Analysen, namnförslagen och exporterna av taggar ändras inte, utom där det står nedan. Villkoren (VILLKOR.md 1.6) och licenserna är oförändrade.

### Ändrat
- Modellkopplingens instanslista: en tagg röstar med analysens typ bara när analysen har delat taggnamnet i samma signal och komponenter som instansen. En tagg med bedömningen Saknar motsvarighet i modellen räknas som rad utan typ. Instanser kan därför få en annan källtyp, sakna källtyp eller få typ ur komponentkoden, och bladet Instanser med osäker källtyp och antalet varningar i Tabell… kan ändras. En fastställd källtyp ändras inte, men instansen kan märkas Rösterna ändrade. Granska instanserna som är märkta Rösterna ändrade. (LÄS_MIG avsnitt 7.26)
- GVL-kontrollen: orsaken för en fil som avvisas för bladets ordning eller form lyder "Filen har ett blad med celler eller rader i fel ordning eller form (eller samma cell två gånger) – spara om den i Excel och läs in den igen.", med fel-id. (LÄS_MIG avsnitt 7.27)
- En adress med ett filter som inte kan läsas ger ett felbesked med fel-id i stället för alla taggar. Det kan märkas om ni har sparat sådana adresser i bokmärken eller skript. (LÄS_MIG avsnitt 8.1)
- CSV-export: avbryts exporten efter att filen har börjat laddas ned, slutar filen med raden "Exporten avbröts – filen är ofullständig och ska inte användas." Använd inte en sådan fil. (LÄS_MIG avsnitt 8.1)
- Obligatorisk/Valfri: informationsraden fälls ihop med "Mer ▾" och "Mindre ▴"; från 700 px fönsterbredd döljs inget meddelande med ⚠ helt. Beslut som fattades i det läge som inte visas står utan ⚠, också om deras underlag har ändrats; raden säger i vilket läge de fattades, och informationsraden säger hur många de är. Rutan Om talen förklarar typ ur komponentkoden. Supportpaketets rad om beslut med ändrat underlag anger läget och antalet beslut från det andra läget. (LÄS_MIG avsnitt 7.12.1)

### Rättat
- GVL-kontrollen visar Fetstil och Röd text som Okänt i stället för Ja eller Nej när formateringen i filen har en form som Excel inte sparar. Filer som redan är inlästa får det nya utfallet först när de läses in igen – Kontrollera igen räcker inte. (LÄS_MIG avsnitt 7.27)
- Anläggningstyp och Undertyp i exporten läses ur samma läge som filens övriga kolumner, också när en omanalys blir klar medan exporten pågår. (LÄS_MIG avsnitt 8.2)

### Känt
- Avbryts en CSV-export inne i ett fält inom citattecken, kan slutraden hamna i samma cell som den avskurna texten när filen öppnas. Raden står ändå sist i filen. (LÄS_MIG avsnitt 8.1)
- Avbryts nedladdningen av zip-filen från en Forge- eller gatewayexport, är exporten ändå skapad och står i exporthistoriken. Exportera inte igen – ladda ner zip-filen där, eller ångra exporten om Ladda ner är avstängd. (LÄS_MIG avsnitt 8.1 och 8.8)

## 2.2.0 – 2026-12-10

Underlaget för vyn Obligatorisk/Valfri, rapporten Signaler per typ och Modellkopplingens instanslista räknas delvis på ett nytt sätt, och rapporten visar vilka objekt som inte räknas. Panelen för bladet System i GVL-kontrollen visar "avstängd under Inställningar" bara medan valet är av. Inga data, licenskoder eller flyttfiler påverkas vid uppgraderingen, och datamappen får inga nya tabeller eller kolumner. Agenten (TaggKontrollAgent.exe 1.5.8) är oförändrad. 2.2.0 är en Uppdatering enligt villkoren (VILLKOR.md avsnitt 9) och ingår i varje giltig licens, utan ny licenskod och utan avgift.

Byt TaggKontrollPro.exe; inga data tas bort och ingen omanalys behövs. Har ni gjort val i vyn Obligatorisk/Valfri: granska de beslut som visas med "⚠ underlaget har ändrats sedan beslutet". Programmet har inte ändrat dem.

- Nytt: i rapporten Signaler per typ visar ett klick på antalet för ett skäl i Bortfall vilka objekt (station, system och komponent) som inte räknas av det skälet, med antalet taggar och en väg till Taggar. Listan visas på skärmen. Programmet sparar den inte och har ingen export av den. Att ett objekt inte räknas gäller rapportens underlag, inte utrustningen. (LÄS_MIG avsnitt 8.3.5)
- Ändrat: talen i vyn Obligatorisk/Valfri, i rapporten och filen Signaler per typ och i Modellkopplingens instanslista kan skilja sig från 2.1.0. Har ingen tagg i en komponent typ från analysen, räknas komponenten nu på den typ som datamodellens typtilldelning anger för komponentkoden (programmets antagande, märkt "typ ur komponentkoden"; typen hämtas aldrig ur manuellt rättade namn eller namn med bedömningen Rättad – enligt BIP, men sådana namn i komponenten räknas med). Ett system vars egna signaler inte har någon typ från analysen står under ett eget skäl i Bortfall, "programmet har ingen systemtyp för systemkoden", när typtilldelningen inte ger någon systemtyp för systemkoden och ingen källtyp är fastställd för systemet. Antalen i Bortfall flyttas mellan raderna, nya skäl står sist i tabellen och i filen, och förslag kan byta. Programmet ändrar inga beslut. Beslut vars underlag har ändrats visas med "⚠ underlaget har ändrats sedan beslutet". Analysen, namnförslagen och exporterna av taggar (Excel, CSV, NodeSet, Forge och gateway) ändras inte. (LÄS_MIG avsnitt 7.12.1, 7.26 och 8.3.5)
- Rättat: satte du på ett val för bladet System under Inställningar igen, stod "avstängd under Inställningar" kvar. Nu står det bara medan valet är av; annars säger panelen och exporten att uppgifterna inte är inlästa för filen och att GVL-filerna ska läsas in igen. Panelen hanterar också ett mycket stort fil-id. (LÄS_MIG avsnitt 7.27 och 8.9)
- Känt: GVL-filer som lästes in med 2.1.0 medan ett val för bladet System var avstängt, eller som fanns när valet stängdes av, står som "inte inlästa" när valet sätts på – också om blocket Anläggning eller kolumnerna var tomma i filen. Läs in GVL-filerna igen. Skälet "programmet har ingen systemtyp för systemkoden" betyder att typtilldelningen inte gav någon systemtyp för systemkoden; det säger inget om er datamodell i övrigt. Har ni fastställt en källtyp för systemet i Modellkoppling, räknas systemet på den typen. Listan över objekt som inte räknas visas, som rapporten, inte i läsläge. (LÄS_MIG avsnitt 7.26, 7.27 och 8.3.5)
- Inte provat: licens med kort löptid och taggtak, Windows-provets långa del med Edge (ingen Windows-specifik kod är ändrad sedan 2.1.0), Edge med filvalsdialog och utskriftens innehåll som PDF.

## 2.1.0 – 2026-12-09

GVL-kontrollen läser bladet System, tolkar komponent i komponent och prövar tidkanalerna mot datamodellen. Varningen "Beteckningen hör inte till typen" jämförs nu också med datamodellen. Inga data, licenskoder eller flyttfiler påverkas vid uppgraderingen. Agenten (TaggKontrollAgent.exe 1.5.8) är oförändrad. 2.1.0 är en Uppdatering enligt villkoren (VILLKOR.md avsnitt 9) och ingår i varje giltig licens, utan ny licenskod och utan avgift.

Uppgradera om ni använder GVL-kontrollen. Byt TaggKontrollPro.exe; inga data tas bort. Välj sedan Kontrollera igen i vyn GVL, eftersom kontrollens regler är ändrade (antalen kan ändras). Läs in GVL-filerna igen för att få uppgifterna ur bladet System – för dem räcker Kontrollera igen inte.

- Nytt: GVL-kontrollen läser nu också bladet System i GVL-filerna: tiden överst i bladet, anläggningens namn, signatur, trafikslag och typ i blocket Anläggning, programversionerna i blocket Version (utan kontaktuppgifterna) och systemtabellen. Uppgifterna visas i panelen "Ur bladet System" och kan tas med i exporten. Programmet kontrollerar dem inte. Adressen, länkar, beskrivningen av senaste ändring och kontaktuppgifterna läses inte. Läsningen är inte provad mot verkliga GVL-filer. (LÄS_MIG avsnitt 7.27)
- Nytt: under Inställningar kan Byggnad, Våning, Rum, Förvaltningsobjekt, Fabrikat och Modell, och blocket Anläggning, stängas av var för sig. Båda valen är på från början. Av betyder att uppgifterna inte sparas och att redan sparade uppgifter tas bort när du sparar. (LÄS_MIG avsnitt 7.27 och 8.9)
- Nytt: exporten av GVL-kontrollen har valet "Ta med bladet System", förvalt: i Excel ett eget blad, i CSV en egen fil i zip-filen. (LÄS_MIG avsnitt 7.27)
- Nytt: variabler med fyra led (system, komponent, delkomponent, signal) tolkas. Kolumnen Komponenttyp avser den innersta komponenten. (LÄS_MIG avsnitt 7.27)
- Nytt: bladet Tidkanaler kontrolleras som de andra bladen. Ett block är en rad som namnger komponenten följd av en rad per kanal med index. Ett index i hakparentes prövas mot vektorns längd i datamodellen; index räknade från 1 till längden eller från 0 till längden minus 1 godtas, och ett index över längden ger en varning. Har samma signal i samma block både index 0 och ett index lika med längden, får de två raderna en upplysning. (LÄS_MIG avsnitt 7.27)
- Nytt: en rad med tom Systemtyp vars variabel börjar med en gemen bokstav står under Kunde inte tolkas med orsaken "Raden har ingen systemtyp och variabeln hör inte till något system". (LÄS_MIG avsnitt 7.27)
- Nytt: supportpaketets GVL-post kan nu också ta med formerna av instansnamnen ur bladet System (A, a och 9 i stället för versaler, gemener och siffror), aldrig namnen, och bara när du kryssar i rutan. (LÄS_MIG avsnitt 15.3)
- Ändrat: kontrollens regler är ändrade; vyn ber om Kontrollera igen. En hakparentes i ett annat blad än Tidkanaler gör inte längre raden till en tidkanal. Upplysningen vid Hälsokontrollens Exportera säger "En export eller förhandsvisning pågår – exportvalen har inte ändrats. Välj Hälsokontroll när den är klar." Rälsen visar en skugga när den kan rullas i små fönster, och det smala GVL-trädet ger namnen mer plats. (LÄS_MIG avsnitt 7.27 och 8.1)
- Rättat: varningen "Beteckningen hör inte till typen" jämförde bara med programmets inbyggda typlista, så rader med en typ som datamodellen använder kunde få varningen. Nu ges den bara när typen varken finns i typlistan eller används för en komponent av samma slag i datamodellen. (LÄS_MIG avsnitt 7.27)
- Känt: öppnar 2.0.0 en datamapp som 2.1.0 har använt visas notisen om "1 index som inte kommer från den här versionen" – den är ofarlig. Flyttfiler går att läsa in åt båda hållen; 2.0.0 visar inte uppgifterna ur bladet System. (LÄS_MIG avsnitt 11)
- Känt: tidkanaler som står ett led längre ned (under en komponent, ett delobjekt eller en vektor) prövas bara på kanalraderna; raden utan index står under Kunde inte tolkas. Har ett val för bladet System stängts av och satts på igen, står "avstängd under Inställningar" kvar tills GVL-filerna läses in igen. (LÄS_MIG avsnitt 7.27)
- Inte provat: licens med kort löptid och taggtak (och därmed läsläget i fönstret), och Edge med filvalsdialog.

## 2.0.0 – 2026-12-08

Nytt skal: vyerna är platser i rälsen (listen längst till vänster), Modells delvyer ligger i en sidopanel, och Mer samlar menyerna som förut låg i sidhuvudet. Inga data, licenskoder eller flyttfiler påverkas vid uppgraderingen; går ni tillbaka till 1.x gäller inte de lärda reglerna där (se releasetexten). Agenten (TaggKontrollAgent.exe 1.5.8) är oförändrad. 2.0.0 är en Uppdatering enligt villkoren (VILLKOR.md avsnitt 9) och ingår i varje giltig licens, utan ny licenskod och utan avgift.

Uppgradera när ni vill arbeta i det nya skalet. Byt TaggKontrollPro.exe; inga data tas bort. Ni behöver inte läsa in något på nytt. Öppna fönster laddas om av sig själva. Agenten är oförändrad.

- Nytt: sidhuvudet är borta. Taggar, GVL, Modell, Bilder, Data, Export och Rapport är platser i rälsen, och Licens, Mer och Villkor ligger längst ned. Modells delvyer (Modellförslag, Modellträd, Obligatorisk/Valfri, Versioner och Modellkoppling) finns i en sidopanel (LÄS_MIG avsnitt 1.1).
- Nytt: Mer innehåller Läs in…, Kör om analysen, iFIX-agenter…, Inställningar…, temat, Tillbaka och Framåt (under Fönster), Licens…, flytt, supportpaket och Om. Tabellen "Var hittar jag det som flyttat" finns i LÄS_MIG avsnitt 1.1 och i releasetexten.
- Ändrat: antalen står överst i varje vy i stället för i rälsen, utom för Modellförslag och Versioner, vars antal står i Modells sidopanel. Rälsen visar en prick när något behöver uppmärksamhet, och inkorgens antal vid Data.
- Ändrat: läslägets text säger "i vyn Data", och hänvisningarna till huvudvyerna säger "vyn" i stället för "fliken". Modells sidopanel är hopfälld i fönster smalare än 1 440 px, och copyrighttexten står i rälsens fot.
- Ändrat: vyn Export öppnas med förvalen ur Inställningar första gången i fönstret och när förvalen för export har ändrats. Dina ändrade val står kvar när du byter vy. Byts de ut mot nya förval visas en notis med Ångra. Hälsokontrollens Exportera öppnar vyn med förvalen och formatet Hälsokontroll. Pågår en export eller en förhandsvisning lämnas valen orörda och en notis säger "En export pågår – exportvalen har inte ändrats." (LÄS_MIG avsnitt 8.1)
- Rättat: GVL-kontrollens rutor Exportera… och Källor… gick inte att stänga med Avbryt, krysset, Esc eller klick utanför (fanns sedan 1.55.0). Nu stängs de som andra rutor, också medan en export skrivs. Exporten fortsätter så länge fönstret är öppet, och en notis visar när den är klar eller om den misslyckas. Öppnas rutan igen under exporten är knappen grå och raden visar "Exporten skrivs …".
- Provat: uppgradering, nedgradering och flyttfil åt båda hållen, och skalet i en skärmlös webbläsare och i Edge på Windows Server 2025.
- Inte provat: frågan vid övertagande från en äldre version med Nej eller Avbryt i ett riktigt fönster; tidsbegränsad licens och flera samtidiga licenser i skarpt läge (prövas i de automatiska testerna); läsläget med en utgången licens i ett fönster; femton dialoger som bara öppnas i ett särskilt läge; nedgradering till 1.61.0.

## 1.64.0 – 2026-12-08

Uppgradera om ni använder GVL-kontrollen eller ett anläggningsregister. Byt TaggKontrollPro.exe; inga data tas bort. Datamappen får nya kolumner men inga nya tabeller. Använder ni GVL-kontrollen: läs in GVL-filerna igen för att fetstil och röd text ska läsas – Kontrollera igen räcker inte. Agenten (TaggKontrollAgent.exe 1.5.8) är oförändrad.

- Nytt: taggtabellen har kolumnen Anläggningstyp och filtret Anläggningstyp ur anläggningsregistret, och exporten till Excel och CSV får kolumnerna Anläggningstyp och Undertyp allra sist när ett anläggningsregister är inläst. Typen ur löpnumret räknas inte i filtret. Ändrar ni registret, kör om analysen; till dess träffar ett filter på Anläggningstyp, Fabrikat eller Modell inga taggar och kolumnerna är tomma (LÄS_MIG avsnitt 6.1 och 8.2).
- Nytt: GVL-kontrollen har en nivå Markering (◆) och filtret Markering ▾ för komponenttyper utan datamodellens prefix, fetstil och röd text. Markeringar är inga avvikelser och ändrar inte bedömningen. En markering kan betyda ett tillägg som inte finns i datamodellen, men också något annat – granska raden (LÄS_MIG avsnitt 7.27).
- Nytt: exporten av GVL-kontrollen har kolumnerna Komponenttyp, Utan modellens prefix, Fetstil, Röd text och Markerad i sist, och filterknappar över alla kolumner. Har kontrollen markeringar, säger exportdialogen "avvikelser och markeringar"; raden Avvikelser i Sammanfattning räknar bara avvikelserna (LÄS_MIG avsnitt 7.27).
- Nytt: datum i GVL-filnamn godtas också som ååååmmdd och åååå-mm-dd; sex siffror läses som ååmmdd. Två varningar visar när en fil i GVL-mappen inte kunde tolkas och när en fil med lägre version har senare datum (LÄS_MIG avsnitt 7.27).
- Nytt: supportpaketets gvlkontroll.csv bär antal för markeringarna, utan former, färger eller typsnitt (LÄS_MIG avsnitt 15.3).
- Ändrat: för GVL-filer som lästes in med en äldre version är fetstil och röd text Okänt, inte Nej. Läs in filerna igen; Kontrollera igen räcker inte. Kunde formateringen i en cell inte läsas, är de Okänt i hela bladet utom där de kunde läsas; kunde den inte läsas för hela filen, i hela filen (LÄS_MIG avsnitt 7.27).
- Rättat: i förhandsvisningen av GVL-filer fungerar bortval av skåp, detaljerna och val av version för hand.
- Säkerhet: en GVL-fil vars delade strängtabell inte har den form som Excel sparar kunde förut läsas in med fel värden. Nu nekas den och visas i vyn GVL-kontroll som en fil med en form som programmet inte läser, med ett fel-id. En GVL-fil vars blad har en inre struktur som Excel inte sparar avvisas också (raden om celler eller rader i fel ordning), eftersom fetstil eller röd text där annars kunde stå som Nej (LÄS_MIG avsnitt 7.27).
- Känd begränsning: markeringarna är inte provade mot verkliga GVL-filer. De är provade med syntetiska filer. Villkorsstyrd formatering, tabellformat och fyllnadsfärg räknas inte. Inläsningen kan ta något längre tid än i 1.63.0, också utan markerade rader, och längre när datarader har fetstil eller röd text; kontrollen tar längre tid när många rader är markerade.
- Känd begränsning: blir en omanalys med ett ändrat anläggningsregister klar under en lång export, kan exportens anläggningstyper bygga på läget både före och efter omanalysen – exportera igen (LÄS_MIG avsnitt 8.2).
- Inte provat: vyerna för hand i Edge på Windows (provade i en skärmlös webbläsare), GVL-filer sparade av andra program än Excel, rapporten Larm per station med filtret Anläggningstyp på verkliga larmdata, och ett filter på Anläggningstyp som sparas med en Forge-körning eller i exportloggen. De signerade programfilerna ingår inte i det fullständiga testet; testet är gjort med program byggda ur samma källkod.

## 1.63.0 – 2026-12-07

Uppgradera. Rättningsversion utan nya funktioner. Byt TaggKontrollPro.exe; inga data tas bort. Datamappen får inga nya tabeller eller kolumner. Agenten (TaggKontrollAgent.exe 1.5.8) är oförändrad.

- Rättat: Kan databasen i datamappen eller en av systemets tillfälliga filer inte öppnas, säger beskedet vad det kan bero på: en mapp som saknas eller är skrivskyddad, kontots behörighet eller ett annat program som håller filen öppen. Förut visades beskedet om skrivskydd (LÄS_MIG avsnitt 15.2).
- Rättat: Är databasen låst av en annan åtgärd i programmet säger beskedet det (LÄS_MIG avsnitt 15.2).
- Rättat: Vyn Obligatorisk/Valfri visar osynliga tecken och formateringstecken i namn som kod, också i foten, i "Kommentar till …" och i det en skärmläsare läser upp. Knappen Stäng i rutan med objekten i en grupp fungerar också medan matrisen räknas om (LÄS_MIG avsnitt 7.12.1).
- Ändrat: Full disk, en databasfil som används av ett annat program och en låst databas får sina egna besked också när felet gäller en annan databas än datamappens, till exempel databasen i en flyttfil. För skrivskydd, en skadad fil och en fil som inte kan öppnas i en annan databas står den allmänna texten "fel i databasen" med fel-id (LÄS_MIG avsnitt 15.2).
- Ändrat: Har en nyare version av TaggKontroll Pro öppnat databasen slutar startnotisen om en ändrad databas med "uppdatera programmet igen". Står notisen kvar efter uppdateringen, kontakta supporten (LÄS_MIG avsnitt 15).
- Ändrat: Misslyckas flytten av data från en version före 1.7.0 säger beskedet att databasen "kunde inte kopieras" (LÄS_MIG avsnitt 4.6).
- Ändrat: Kunde programmet inte öppna sin loggfil står inte "Felet är loggat" i meddelandet vid ett internt fel i programmet. Fel-id:t står kvar.
- Säkerhet: Kommandona -byt-instansnamnrymd och -modellforvaltare visar ett fel i databasen med samma besked och fel-id som fönstret. Databasens egen feltext skrivs i loggen under samma fel-id; står "Felet är loggat." i beskedet finns den där (LÄS_MIG avsnitt 15.2).
- Säkerhet: Skapar du supportpaketet från kommandoraden (-supportpaket) och kan kopian av databasen inte öppnas, skapas paketet ändå. Kommer felet från databasen anges ett fel-id och en felkod, som också står i paketets INNEHALL.txt. Databasens egen feltext tas då inte med i paketet. Kommandot skriver inte i programmets logg, så fel-id:t finns bara i paketet (LÄS_MIG avsnitt 15.3).
- Säkerhet: Har en databas eller flyttfil ändrats utanför programmet så att uppgiften om vilken version som har öppnat den är mycket lång, tar uppgiften inte längre mycket minne och tid när programmet startar. Programmet räknar den som saknad.
- Känd begränsning: Databasen och flyttfiler från 1.63.0 kan öppnas i 1.62.0, men där gäller inga lärda regler. Taggar med Rättad – lärd får regelmotorns namn när analysen körs om i 1.62.0. När ni har uppdaterat till 1.63.0 igen gäller reglerna vid nästa analys (LÄS_MIG avsnitt 4.5).
- Känd begränsning: På Windows gav en fil bredvid databasen som inte kunde öppnas i provet den allmänna texten "fel i databasen" med fel-id i stället för beskedet om en fil som inte kan öppnas. Starta då programmet igen, och skicka fel-id:t till supporten om felet kvarstår (LÄS_MIG avsnitt 15).
- Inte provat: Rutan med objekten i en grupp och rapporten Signaler per typ för hand i Edge på Windows (provade i en skärmlös webbläsare), beskedet vid full disk vid start med full disk, flytten från en version före 1.7.0 med en riktig datamapp från en så gammal version, och beskedet när databasen inte kan öppnas med ett antivirusprogram som håller filen öppen.

## 1.62.0 – 2026-12-07

Uppgradera. Byt TaggKontrollPro.exe; inga data tas bort. Datamappen får inga nya tabeller eller kolumner.

- Nytt: Objekten i en grupp. I matrisen "Vilka saknar" i vyn Obligatorisk/Valfri visar ett klick på en grupps rubrik objekten i gruppen i en ruta på skärmen. Programmet sparar inte listan och har ingen export av den. Det som saknas gäller de inlästa iFIX-taggarna; talen är underlag, inte facit (LÄS_MIG avsnitt 7.12.1).
- Nytt: Pekar du på en grupps rubrik i matrisen, eller går till den med tangentbordet, visar programmet vad gruppen saknar i iFIX (LÄS_MIG avsnitt 7.12.1).
- Ändrat: Fel i databasen som programmet inte kan hantera visas som "Fel i databasen (fel-id …)" i stället för "Internt fel i databasen (fel-id …)" (LÄS_MIG avsnitt 15.2).
- Ändrat: Full disk, en databas som inte kan skrivas, en databasfil som används av ett annat program och en skadad databasfil får egna besked som säger vad du kan göra. Det gäller också när programmet inte kan starta (LÄS_MIG avsnitt 15.2).
- Ändrat: Rapporten Signaler per typ: listan över komponenter som saknar en medlem har samma text som rutan i matrisen och kommer inte med när du skriver ut rapporten (LÄS_MIG avsnitt 8.3.5).
- Ändrat: Läses två flyttfiler in under samma sekund får säkerhetskopian från före den andra inläsningen ett tillägg _2 i namnet (LÄS_MIG avsnitt 11).
- Ändrat: Databasdrivrutinen, biblioteket för iFIX-bildfilernas format och kryptobiblioteket är uppdaterade. Agenten (TaggKontrollAgent.exe 1.5.8) har bara fått uppdaterade bibliotek.
- Säkerhet: En flyttfil där en av programmets tabeller har andra villkor eller kolumner än programmet skapar avvisas med ett felmeddelande med fel-id; ingenting ändras då. Flyttfiler som programmet har skapat ska inte beröras – avvisas en sådan fil, kontakta supporten med fel-id:t (LÄS_MIG avsnitt 11).
- Säkerhet: Programmet varnar vid start när datamappens databas har tabeller i en annan form eller index som inte kommer från den här versionen; starten stoppas inte och databasen ändras inte (LÄS_MIG avsnitt 15).
- Känd begränsning: En flyttfil från en nyare version av programmet, där den versionen har ändrat formen på någon av programmets tabeller, avvisas av 1.62.0. Uppdatera då TaggKontroll Pro på mottagardatorn (LÄS_MIG avsnitt 11).
- Känd begränsning: Databasen och flyttfiler från 1.62.0 kan öppnas i 1.61.0, men där gäller inga lärda regler. När ni har uppdaterat till 1.62.0 igen gäller reglerna vid nästa analys (LÄS_MIG avsnitt 4.5).
- Känd begränsning: Rutan med objekten i en grupp visar högst 200 objekt per grupp. Visas inte alla står det i rutan.
- Inte provat: Beskedet vid full disk vid start med verkligt full disk, flytten från en äldre datamapp i fönstret mot ett program som redan körs (bara i den automatiska testsviten), och rutan med objekten i riktig Edge på Windows.

## 1.61.0 – 2026-12-05

Uppgradera. Byt TaggKontrollPro.exe; inga data tas bort. Datamappen får två nya tabeller för lärda regler när programmet startas.

- Nytt: lärda regler. När tre rättningar av olika taggnamn gör samma byte föreslår programmet en regel; den gäller först när du har sett förhandsvisningen och aktiverat den. Namnen får bedömningen Rättad – lärd och är förslag som ska granskas innan de exporteras. Manuellt rättade och bekräftade namn ändras aldrig av en lärd regel. Reglerna räknas fram på datorn med fasta räkneregler, och varken rättningarna eller reglerna skickas till Mindeu AB eller någon annan (LÄS_MIG avsnitt 6.2.7).
- Nytt: varje aktivering och avstängning av en lärd regel står i Rättningshistoriken med de taggnamn som fick ett annat namn i analysen som åtgärden startar (högst 50 000 per körning). Ångra där stänger av regeln – för alla taggnamn som regeln ändrar, inte bara dem i körningen. Namn som redan har exporterats ändras inte i målsystemet; nästa export till samma mål som tar med taggen frågar om namnbytet (LÄS_MIG avsnitt 6.2.3).
- Viktigt: lärda regler följer med flyttfilen och behåller sitt läge – en aktiv regel gäller hos mottagaren utan ny aktivering. Granska reglerna under ⋮ → Vad programmet har lärt sig… efter inläsningen (LÄS_MIG avsnitt 11).
- Säkerhet: kommer reglerna ur en ändrad databas eller flyttfil gäller en regel som inte kan tillämpas aldrig, och flera regler med samma byte stängs av utom en (finns bland dem en aktiv regel som kan tillämpas, behålls en sådan, så att bytet gäller fortfarande). Reglernas tabeller i en flyttfil, och tabeller i ett annat format än programmets, byggs om i programmets format med reglerna kvar; går reglerna inte att föra över skapas tabellerna om tomma, så att reglerna raderas. Taggar som inte längre har en aktiv regel får regelmotorns namn vid nästa analys. En regel med ett id som programmet inte kan hantera kan inte heller tas bort i vyn. Kan Rättningshistoriken eller Inställningarnas ändringslogg inte skrivas görs ingen aktivering; en avstängning (också genom Ta bort eller Ångra) görs ändå, och svaret säger med fel-id vad som saknas (LÄS_MIG avsnitt 6.2.7 och 11).
- Viktigt: har en nyare version av programmet öppnat databasen, till exempel när ni har gått tillbaka till 1.61.0 från en nyare version, gäller inga lärda regler i 1.61.0 förrän programmet har uppdaterats igen. Taggar med Rättad – lärd behåller namnet tills analysen körs om och får då regelmotorns namn (LÄS_MIG avsnitt 6.2.7).
- Uppgradering: ingen åtgärd; villkoren (1.6) och licenserna är oförändrade. Öppnas databasen eller en flyttfil därefter i 1.60.0 används inte de lärda reglerna där: taggar med Rättad – lärd får regelmotorns namn när analysen körs om, Ersätt användare i 1.60.0 når inte namnen i reglerna, och lärda reglers körningar kan inte ångras där (felmeddelande med fel-id; ingenting ändras) (LÄS_MIG avsnitt 4.5).
- Säkerhet: en flyttfil som har ändrats utanför programmet kan avvisas med ett felmeddelande med fel-id, till exempel när en av programmets tabeller har en annan form; ingenting ändras då. Index som programmet inte har skapat tas bort vid inläsningen. Går den tidigare datan inte att öppna igen efter en misslyckad inläsning svarar programmet med ett fel med fel-id tills det startas om (LÄS_MIG avsnitt 11).
- Viktigt: läs bara in flyttfiler som programmet har skapat i en installation som ni själva använder eller som används för er räkning, eller som ni har fått från Mindeu AB. Databasen från före inläsningen sparas i mappen backup och kan läsas in igen (LÄS_MIG avsnitt 11).
- Säkerhet: fel i databasen som programmet inte kan hantera visas som "Internt fel i databasen (fel-id …)", eller med vad som misslyckades och fel-id, i stället för med databasens egen feltext; feltexten står i loggen under samma fel-id (LÄS_MIG avsnitt 15.2).
- Inte provat / kända begränsningar: programmet kan inte pröva allt i en flyttfil som har ändrats utanför programmet, och en sådan fil kan ge ett oväntat resultat; gå då tillbaka till databasen i mappen backup (LÄS_MIG avsnitt 11). Inte provat i releasetestet: vyn Vad programmet har lärt sig i smal fönsterbredd, och beskedet när disken är full och databasen från före en inläsning ska sparas – se till att disken har plats för en kopia av databasen innan du läser in en flyttfil (LÄS_MIG avsnitt 11). Vyerna är provade i en skärmlös webbläsare, inte för hand i Edge på Windows.

## 1.60.0 – 2026-12-04

Uppgradera. Byt TaggKontrollPro.exe; inga data tas bort. Ingen ny tabell eller kolumn läggs till.

- Nytt: Matrisen "Vilka saknar" i vyn Obligatorisk/Valfri visar vilka grupper av objekt i iFIX som har samma variabler med värde (LÄS_MIG avsnitt 7.12.1).
- Nytt: Läget Äldre typer i matrisen visar en kolumn per typ i datamodellen (LÄS_MIG avsnitt 7.12.1).
- Nytt: Flera variabler på en gång i vyn Obligatorisk/Valfri, med en massrad som kan ångras som en åtgärd (LÄS_MIG avsnitt 7.12.1).
- Nytt: Foten under tabellen i vyn Obligatorisk/Valfri visar den valda variabeln (LÄS_MIG avsnitt 7.12.1).
- Nytt: Rättningshistoriken: en körning kan fällas ut och dess taggnamn ångras ett och ett, och en ångrad rad kan göras om (LÄS_MIG avsnitt 6.2.3).
- Nytt: Supportpaketets INNEHALL.txt har raden Rättningshistorik med antal körningar och ångrade rader, aldrig namn.
- Ändrat: Rutan Om talen, Ersätter och Används av har fått förtydligade texter (LÄS_MIG avsnitt 7.12.1).
- Rättat: Hade en medlem i datamodellen ett namn med &, < eller citattecken, eller med andra tecken som står kodade i NodeSet-filen, nekade 1.59.0 och äldre versioner alla ändringar i modellen. Inget sparades, och befintliga data påverkades inte. Nu kan ändringarna göras, utom i en typ där två medlemmar får samma namn när namnen läses avkodade – där säger programmet att ändringen inte kan göras.
- Rättat: En ändrad kommentar i Obligatorisk/Valfri behåller valet, förslaget och jämförelsen mot underlaget (LÄS_MIG avsnitt 7.12.1).
- Rättat: Typerna i Äldre typer och Ersätter visades i en ordning som kunde ändras mellan visningar.
- Rättat: Skärmläsare fick en felaktig markering på raderna i vyn Obligatorisk/Valfri.
- Känd begränsning: Ångra i vyn Obligatorisk/Valfri gäller bara under samma programkörning, högst 8 timmar. Ångringar i Rättningshistoriken som gjorts i 1.60.0 visas i 1.59.0 som slaget "angra" och kan inte göras om där (LÄS_MIG avsnitt 4.5).
- Inte provat: Läsläge med utgången licens i vyn Obligatorisk/Valfri, kontrastläget i Äldre typer och riktig Edge på Windows för de nya vyerna.

## 1.59.0 – 2026-12-03

Gränssnittsversion. Uppgradera. Byt TaggKontrollPro.exe; inga data tas bort. Datamappen får en ny tabell för besluten i vyn Obligatorisk/Valfri. Agenten (TaggKontrollAgent.exe) är oförändrad.

- Säkerhet: Supportpaketets jobb.json innehåller bara jobbets slag, utfall, antal, tider och fel-id. Inga texter eller användarnamn, och filen är densamma i anonymiserat läge och i klartext (LÄS_MIG avsnitt 15.3).
- Nytt: Rapporten Signaler per typ visar för varje typ hur många komponenter som har varje medlem bland de inlästa taggarna, som underlag för Obligatorisk eller Valfri. Knappen "Spara filen Signaler per typ" sparar en samlad fil (LÄS_MIG avsnitt 8.3.5).
- Nytt: Vyn Obligatorisk/Valfri visar för varje variabel hur många objekt i iFIX som har värdet och programmets förslag. Du väljer med reglaget, med O/V eller med "Godta förslagen". Valen blir ändringar i Nästa version och kan ångras (LÄS_MIG avsnitt 7.12.1).
- Nytt: Startvy utan taggar, valet "Visa knapparna på alla rader" i taggtabellen och förklaringar bakom ⓘ i filterpanelen (LÄS_MIG avsnitt 5.1 och 6.1).
- Ändrat: Renare utseende, och namnen i gränssnittet: Importera blir Läs in, Analysera om blir Kör om analysen, Nod / datakälla blir Datakälla (nod), Datamodellversioner blir Versioner och GVL-kontroll blir GVL. Funktionerna är desamma (LÄS_MIG avsnitt 5.1).
- Ändrat: Vyn Data har en rad per datakälla, med radens åtgärder i ⋮. Flera källor hanteras i en rad längst ned (LÄS_MIG avsnitt 5.6).
- Ändrat: Gränserna för talformat i Excelfiler prövas bara på de blad som programmet läser. För stationslistan räknas alla blad (LÄS_MIG avsnitt 5.4).
- Rättat: Nekade inläsningar visas som misslyckade i jobbstatus och i supportpaketet, inte som klara (LÄS_MIG avsnitt 15.3).
- Rättat: Ångra hittar rätt körning också efter en flyttfil med mycket stora körningsnummer. Rättningshistoriken är snabb även med mycket många ersättningar.
- Rättat: Taggtabellen, panelen, Namnkrock och exporterna tål tomma textfält efter en ändrad flyttfil, i stället för serverfel.
- Rättat: Frågan i "Behåll det bekräftade" har full text med vem och när (LÄS_MIG avsnitt 6.2.2).
- Rättat: Vyn Obligatorisk/Valfri och Export-vyn fungerar i fönster smalare än 1100 px.
- Känd begränsning: Ångra i vyn Obligatorisk/Valfri gäller bara under samma programkörning, högst 8 timmar. Efter en omstart finns ingen Ångra (LÄS_MIG avsnitt 7.12.1).
- Inte provat: Läsläge med utgången licens i den nya vyn, och riktig Edge på Windows för den nya vyn. Sparade filer har inte öppnats i LibreOffice eller Numbers (LÄS_MIG avsnitt 7.12.1 och 8.3.5).

## 1.58.0 – 2026-12-02

Rättningsversion. Uppgradera. Byt TaggKontrollPro.exe; inga data tas bort och datamappen får inga nya tabeller eller kolumner. Agenten (TaggKontrollAgent.exe) är oförändrad.

- Säkerhet: En Excelfil med en enda cell som har ett oändligt eller ogiltigt talvärde kunde få inläsningen att aldrig bli klar. Sådana filer nekas nu med ett besked. Gäller 1.57.0 och äldre (LÄS_MIG avsnitt 5.4). Kan ni inte uppgradera direkt: läs bara in Excelfiler från källor ni litar på.
- Rättat: Talformat som tar orimligt lång tid att visa nekas innan filen läses. Den kända begränsningen i 1.57.0 är åtgärdad (LÄS_MIG avsnitt 5.4).
- Rättat: Förkontrollen av Excelfiler läser bladen som inläsningen gör. Ett blad med ogiltig XML nekas med ett besked (LÄS_MIG avsnitt 5.4).
- Nytt: Manuellt rättade namn syns på raden (LÄS_MIG avsnitt 6.1).
- Nytt: Programmet frågar innan en manuell rättning eller ett bekräftat namn ersätts (LÄS_MIG avsnitt 6.2).
- Nytt: Ersatta rättningar kan ångras (LÄS_MIG avsnitt 6.2.3).
- Ändrat: Fler rader syns i vyerna Taggar och GVL-kontroll i små fönster (LÄS_MIG avsnitt 6.1 och 7.27).
- Ändrat: Raden Senaste jobb i supportpaketet innehåller bara fasta texter, utfall och antal (LÄS_MIG avsnitt 15.3).
- Rättat: Förhandsvisningar och utkast väljs rätt när flera skapats samtidigt. Radredigerarens tipsrad bryter lång text inom rutan.
- Följd: Excelinläsningen tar ungefär lika lång tid som förut för vanliga tagglistor. Rättningslistor tar ca 12 % längre tid.
- Inte provat: Excelkontrollen med alla versioner av Excel och med LibreOffice. Nekas en riktig fil, spara om den i Excel och läs in den igen.
- Känd begränsning: Arbetsböcker med ungefär en miljon celler i datum och tid kan nekas av tidsgränsen. Spara listan i en egen arbetsbok om det händer.
- Inte provat: GVL-kontrollen mot verkliga GVL-filer. Börja med en eller två skåpfiler.

## 1.57.0 – 2026-12-01

Rättningsversion med en säkerhetsrättning. Den berör alla som läser in Excelfiler: taggar, rättningslistor, GVL-filer, stationslistan, beteckningslistan och anläggningsregistret. Uppgradera. Byt TaggKontrollPro.exe; inga data tas bort och datamappen får inga nya tabeller eller kolumner.

- Säkerhet: I 1.56.0 och äldre kunde en liten, tillverkad Excelfil som en användare själv läste in få programmet att ta slut på minnet och stängas. Bristen kunde inte användas för att läsa ut data eller köra kod. Nu kontrolleras Excelfiler noggrannare innan de läses in, och en fil som inte går att läsa säkert nekas med ett besked om vad du gör (LÄS_MIG avsnitt 5.4). Kan ni inte uppgradera direkt: läs bara in Excelfiler från källor som ni litar på.
- Nytt: Välj stationer i rapporten GVL-kontroll, så begränsas rapporten till dem (LÄS_MIG avsnitt 8.3.4).
- Rättat: Ett skåp där bara tomma datauppgifter inte kunde prövas visar ⓘ i stället för ◐ (LÄS_MIG avsnitt 7.27).
- Rättat: Överlappet i Byten som passar fler taggar räknas exakt i dialogen för det byte du öppnar (LÄS_MIG avsnitt 6.2.6).
- Inte provat: Den nya kontrollen med alla versioner av Excel och med andra kalkylprogram, till exempel LibreOffice. Nekas en riktig fil, spara om den i Excel och läs in den igen.
- Inte provat: GVL-kontrollen mot verkliga GVL-filer. Börja med en eller två skåpfiler och jämför med det ni vet.
- Känd begränsning: En tillverkad Excelfil kan fortfarande hålla inläsningen igång länge, i värsta fall uppskattningsvis upp till en timme. Programmet stängs inte. Åtgärdas i en senare version.

## 1.56.0 – 2026-11-30

Ny funktion och rättningar efter första provet hos kund. Byt TaggKontrollPro.exe – ingen omanalys behövs. Läs in GVL-filer från 1.55.0 igen. Agenten (1.5.7) har samma funktion som förut och behöver inte bytas; filen är byggd om och har ny kontrollsumma. Data, licens och villkor är oförändrade. Det går att gå tillbaka till 1.55.0.

- Nytt: Byten som passar fler taggar – ett fönster som visar vilka byten era manuella rättningar gjort och hur många fler taggnamn varje byte passar. Fönstret ändrar inget; varje byte granskas i Samma rättning innan något rättas (LÄS_MIG avsnitt 6.2.6).
- Nytt: GVL-kontrollen prövar datauppgifterna – datatyp, enhet, larmklass, Min och Max, Höglarm och Låglarm, tal, Boolean och fördröjning. Tio nya slag (LÄS_MIG avsnitt 7.27).
- Nytt: rapporttypen GVL-kontroll i rapportvyn (LÄS_MIG avsnitt 8.3.4).
- Ändrat: efter en manuell rättning frågar programmet om samma rättning för fler taggar. Ingen avgränsning är förvald, och varje föreslaget namn har en kryssruta (LÄS_MIG avsnitt 6.2.5).
- Ändrat: projekttyper i GVL-filer räknas som en upplysning per typ och fil, inte som en avvikelse per rad. Vyn visar hur många rader som kontrollerats och vilka blad och kolumner som inte lästes.
- Ändrat: GVL-filer inlästa med 1.55.0 får talkolumnerna prövade först när filerna läses in igen. Skåpen visas med ◐ tills dess.
- Ändrat: en Excelfil med celler eller rader i fel ordning avvisas med ett besked – spara om filen i Excel (LÄS_MIG avsnitt 5.4).
- Ändrat: supportpaketet har tre nya rader med antal om Samma rättning, om ni väljer det. Inga namn (LÄS_MIG avsnitt 15.3).
- Säkerhet: GVL-inläsning ur mapp och zip-fil prövar sökvägen igen när inläsningen startar. Alla motorer hos VirusTotal bedömer filerna som rena. Programfilerna finns också som egna nedladdningar bredvid zip-filen.

## 1.55.0 – 2026-11-25

Ny funktion: GVL-kontroll. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.7) är oförändrad och behöver inte bytas. Data, licens och villkor är oförändrade. Det går att gå tillbaka till 1.54.0.

- Nytt: GVL-kontroll – ny flik som läser GVL-filer i Excel, en fil per skåp, ur en mapp med undermappar, en zip-fil eller en mapp på servern, och kontrollerar dem mot datamodellens namnstandard och typer och mot filen själv. Avvikelserna visas per station, skåp, blad och rad med nivå, filter och export. Ingår i alla licenser. Kontrollen är ny och provad med syntetiska filer, inte med verkliga (LÄS_MIG avsnitt 7.27).
- Nytt: under Vad kontrolleras… väljer ni vilka slag av avvikelser som kontrolleras (LÄS_MIG avsnitt 7.27).
- Nytt: supportpaketet kan ta med GVL-kontrollen som antal, former och tider, inga namn ur filerna – en ruta i dialogen som är av från början (LÄS_MIG avsnitt 15.3).
- Nytt: gemensam brytare för Samma rättning under Inställningar, kortet Manuell rättning (LÄS_MIG avsnitt 6.2.5).
- Ändrat: när ingen samma rättning kan erbjudas visas varför, och en äldre rättning utan sparat förslag får erbjudandet ur dagens förslag, märkt så (LÄS_MIG avsnitt 6.2.5).
- Ändrat: alla Excelinläsningar kontrollerar filens uppbyggnad först. En fil med fler än 64 nivåer nästlade element, en annan teckenkodning än UTF-8, Latin-1 eller Windows-1252, eller två delar med samma namn avvisas med ett besked – spara om filen i Excel (LÄS_MIG avsnitt 5.4).
- Säkerhet: alla motorer hos VirusTotal bedömer filerna som rena. Programfilerna finns också som egna nedladdningar bredvid zip-filen.

## 1.54.0 – 2026-11-24

Två nya funktioner. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.7) är oförändrad och behöver inte bytas. Data, licens och villkor är oförändrade.

- Nytt: Samma rättning för liknande taggar – efter en manuell rättning erbjuds samma byte för taggar med samma led och samma förslag, med förhandsvisning och Ångra. Rättade och bekräftade namn hoppas alltid över. Rättningen sparas per taggnamn; granska raderna före körningen (LÄS_MIG avsnitt 6.2.5).
- Nytt: har det rättade namnet exakt ett led mer än förslaget erbjuds samma insättning, när platsen är entydig (LÄS_MIG avsnitt 6.2.5).
- Nytt: rapporten Träffsäkerhet och vyn Manuella rättningar redovisar Samma rättning som egen källa (LÄS_MIG avsnitt 8.3.1).
- Nytt: rapporten Namnformer per nod visar vilka former taggnamnen har per nod, bedömning och orsak (LÄS_MIG avsnitt 8.3.3).
- Nytt: supportpaketet kan ta med filen namnformer.csv med former och antal, inga taggnamn – en ruta i dialogen som är av från början (LÄS_MIG avsnitt 15.3).
- Ändrat: ord med bokstäver ur en annan skrift än den latinska märks "annan skrift" i listan Ord med möjlig rest (LÄS_MIG avsnitt 8.9.3).
- Säkerhet: alla motorer hos VirusTotal bedömer filerna som rena. Programfilerna finns också som egna nedladdningar bredvid zip-filen.

## 1.53.0 – 2026-11-23

Liten version. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.7) är oförändrad och behöver inte bytas. Data, licens och villkor är oförändrade.

- Nytt: knappen Ord med möjlig rest… i Inställningar → Anläggningsregistret visar de ord som mätningen för regelarbete i supportpaketet räknar som möjlig rest. Listan finns bara på skärmen: den sparas inte, kan inte exporteras från programmet och ingår inte i supportpaketet. Programmet skickar fortfarande ingenting (LÄS_MIG avsnitt 8.9.3).
- Ändrat: tydligare orsakstexter när mätningen för regelarbete inte kan göras (LÄS_MIG avsnitt 15.3).
- Säkerhet: alla motorer hos VirusTotal bedömer filerna som rena. Programfilerna finns också som egna nedladdningar bredvid zip-filen.

## 1.52.0 – 2026-11-23

Liten version. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.7) är oförändrad och behöver inte bytas. Data, licens och villkor är oförändrade.

- Nytt: supportpaketet har filen regelarbete_matning.json och raden "Regelarbete:" i INNEHALL.txt – en mätning av en tvätt av namn för en kommande funktion, bara antal, andelar och tider. Programmet skickar fortfarande ingenting (LÄS_MIG avsnitt 15.3).
- Nytt i leveransen: programfilerna finns också som egna nedladdningar bredvid zip-filen, för den vars antivirusprogram stoppar zip-filen.
- Säkerhet: alla motorer hos VirusTotal bedömer filerna som rena. Varningen från en motor (McAfeeD) för zip-filerna till 1.49.0–1.51.0 gäller inte zip-filen till 1.52.0.

## 1.51.0 – 2026-11-20

Rättningsversion med en liten nyhet. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten har version 1.5.7 (ombyggd, oförändrad i funktion – behöver inte bytas). Data, licens och villkor är oförändrade.

- Nytt: kolumnen Station i taggarna i Visa registret… visar stationen som taggarna med anläggningsnumret får (LÄS_MIG avsnitt 8.9.3).
- Rättat: Ångra för en fastställd källtyp gäller bara i den databas och omgång där åtgärden gjordes (LÄS_MIG avsnitt 7.26).
- Rättat: listan Typen motsäger registret visas också när bara stationslistan eller sammanslagningen har ändrats sedan analysen (LÄS_MIG avsnitt 8.9.3).
- Rättat: Ångra i typkartan fungerar efter att en typ bytt namn i en ny modellversion (LÄS_MIG avsnitt 8.9.3).
- Säkerhet: en antivirusmotor av 66 hos VirusTotal (McAfeeD) varnar för zip-filen men inte för programfilerna i den; samma motor varnar sedan 2026-11-20 också för den oförändrade zip-filen till 1.49.0, som den tidigare bedömde som ren. Bedömt som falsklarm och anmält till McAfee – se versionens beskrivning under Releases.

## 1.50.0 – 2026-11-20

Funktionsversion. Byt TaggKontrollPro.exe. Har ni ett anläggningsregister ber programmet om en omanalys en gång efter uppgraderingen. Agenten (1.5.6) är oförändrad. Data, licens och villkor är oförändrade.

- Nytt: typkontroll mot anläggningsregistret – ett förslag vars typ hör till en annan anläggningstyp sänks till Rättad – osäker (LÄS_MIG avsnitt 8.9.3).
- Nytt: kolumnerna och filtren Fabrikat och Modell i taggtabellen (LÄS_MIG avsnitt 6.1).
- Nytt: fliken Instanser i Modellkoppling, med Fastställ källtyp för en eller flera instanser (LÄS_MIG avsnitt 7.26).
- Nytt: rapporten Signalbild – signaler och larm per anläggningstyp, fabrikat och modell (LÄS_MIG avsnitt 8.3.2).
- Rättat: taggar med sida i registret hamnade under en station som inte fanns i stationslistan. Felet fanns i 1.49.0 (LÄS_MIG avsnitt 6.3.3).
- Säkerhet: en antivirusmotor av 54 hos VirusTotal (McAfeeD) varnar för zip-filen men inte för programfilerna i den. Bedömt som falsklarm och anmält till McAfee 2026-11-20 – se versionens beskrivning under Releases.

## 1.49.0 – 2026-11-17

Funktionsversion. Byt TaggKontrollPro.exe – ingen omanalys behövs för att starta, men kör om analysen efter att ett anläggningsregister har lästs in. Agenten (1.5.6) är oförändrad. Data, licens och villkor är oförändrade. Datamodellen ändras inte.

- Nytt: anläggningsregistret, som läses in under Inställningar, med visning, export och ersättning (LÄS_MIG avsnitt 8.9.3).
- Nytt: namnregeln Station ur anläggningsregistret, på från början och kan stängas av (LÄS_MIG avsnitt 6.3.3).
- Nytt: typen ur registret i kolumnen Transportsystem (LÄS_MIG avsnitt 6.1).
- Nytt: kontrollistor för registret (LÄS_MIG avsnitt 8.9.3).
- Säkerhet: supportpaketet visar bara antal för registret (LÄS_MIG avsnitt 15.3).
- Rekommendation: kör om analysen efter att ett register har lästs in. Går ni tillbaka till 1.48.0 med ett register inläst visar den en upplysning om att analysen behöver köras om. Inga data skadas.

## 1.48.0 – 2026-11-16

Funktionsversion. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.6) är oförändrad. Data, licens och villkor är oförändrade. Datamodellen ändras inte.

- Nytt: flera sparade målmodeller, en aktiv åt gången, med egna kopplingar i varje (LÄS_MIG avsnitt 7.21).
- Nytt: egna typer och variabler i målmodellen som tillägg ovanpå filen (LÄS_MIG avsnitt 7.22).
- Nytt: egen målmodell från noll, som senare kan ersättas med den riktiga filen (LÄS_MIG avsnitt 7.23).
- Nytt: ändring av regel, datatyp, namn, visningsnamn och beskrivning för variabler ur filen, med återställning och krockhantering (LÄS_MIG avsnitt 7.24).
- Rekommendation: gå inte tillbaka till 1.47.0 och ändra i Modellkoppling där om ni använder de nya funktionerna (LÄS_MIG avsnitt 7.25).

## 1.47.0 – 2026-11-13

Funktionsversion. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.6) är ombyggd men oförändrad i funktion. Data, licens och villkor är oförändrade.

- Nytt: fliken Modellkoppling. Läs in en målmodell (NodeSet2) från ett nytt överordnat system, koppla datamodellens typer och variabler med streck, se förslag med skäl och exportera kopplingen som tabell med varningar (LÄS_MIG avsnitt 7.17–7.20).
- Nytt: en koppling vars källtyp inte längre finns i datamodellen kan tas bort i fönstret. Borttagningen kan inte ångras.
- Säkerhet: en gräns för minnet vid inläsning av NodeSet-filer. Vanliga modeller påverkas inte (LÄS_MIG avsnitt 7.17).
- Rättat: stationslistan töms inte när en nyare version har öppnat datamappen (LÄS_MIG avsnitt 8.9.2).
- Rättat: anonymiserade supportpaket innehåller inte längre databaskontrollens feltext (LÄS_MIG avsnitt 15.3).
- Rekommendation: uppgradera vid tillfälle. Den som kör 1.46.0 eller äldre ska också ha uppgraderat för säkerhetsrättningen i 1.46.1 (flyttfiler, LÄS_MIG avsnitt 11).

## 1.46.2 – 2026-11-11

Säkerhetsversion utan funktionsändringar för alla som kör programmet. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.6) är ombyggd med samma rättade Go-version och är oförändrad i funktion. Data, licens och villkor är oförändrade.

- Säkerhet: programmen är byggda med Go 1.27.4 i stället för en version med sårbarheten GO-2026-6859 (CVE-2026-97054) i standardbibliotekets HTTP-server. En för stor uppladdning kunde där få servern att krascha när gränsen överskreds i samma ögonblick som svaret skrevs. Programmets webbserver lyssnar bara på 127.0.0.1. Rekommendation: uppgradera vid tillfälle, i första hand installationer som kör programmet som tjänst med flera användare (LÄS_MIG avsnitt 4.5).
- Den som kör 1.46.0 eller äldre ska uppgradera för säkerhetsrättningen i 1.46.1 (flyttfiler): läs bara in flyttfiler från er egen installation eller från Mindeu AB (LÄS_MIG avsnitt 11).

## 1.46.1 – 2026-11-11

Rättningsversion med en säkerhetsrättning för alla som kör programmet. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.6) är oförändrad. Data, licens och villkor är oförändrade.

- Säkerhet: en manipulerad flyttfil kunde få programmet att köra främmande databaskommandon när ett supportpaket skapades eller Ersätt användare kördes. Namnen citeras nu korrekt, och flyttfiler med sådana namn avvisas. Råd, som gäller tidigare versioner: läs bara in flyttfiler från er egen installation eller från Mindeu AB (LÄS_MIG avsnitt 11). Har ni läst in en flyttfil från någon annan: uppgradera innan ni skapar ett supportpaket eller kör Ersätt användare – efter uppgraderingen varnar programmet vid start, och namnen är då ofarliga.
- Rättat: en ändrad flyttfil med fel i stationslistans tabeller låser inte längre stationslistan – läs in listan igen direkt (LÄS_MIG avsnitt 8.9.2).
- Rättat: stationslistor i CSV med en titelrad som nämner koden läses nu in med rätt rubrikrad (LÄS_MIG avsnitt 8.9.2).
- Rättat: sidhuvudet rullar inte längre i sidled i ett smalt fönster när bara Inkorg visas, och licensmärket visar Läsläge och Demoläge helt (LÄS_MIG avsnitt 10).
- Rättat: licensdialogen: ett långt kundnamn utan blanksteg bryts på flera rader i stället för att tabellen rullar i sidled (LÄS_MIG avsnitt 10).
- Rättat: supportpaketet: i ett anonymiserat paket står tabeller som inte kommer från TaggKontroll Pro under alias i databas.json, eftersom namnet kan vara ert (LÄS_MIG avsnitt 15.3).
- Nytt i supportpaketet: paketet märks med sitt läge (anonymiserat, med bilaga, klartext) i zip-filens kommentar, så att felrapporten kan stoppa paket med namn i klartext (LÄS_MIG avsnitt 15.3).
- Felrapporten (assistenten, kundagent 1.1.15) tar inte emot ett supportpaket med bilagan rattningsfacit.csv eller med namn i klartext. Texterna säger vilket paket som ska laddas upp: förvalet (anonymiserat, utan bilagan rattningsfacit.csv).
- Inte provat: Windows 10 och 11, filvalsdialoger och högkontrast (standardtexten).

Kända begränsningar:
- CHECK-villkor i stationslistans tabeller prövas inte när en flyttfil läses in.
- I smala fönster kan sidhuvudet bli tre rader (125 px) när tre piller visas.
- Med fem eller fler licenser kan licensdialogen rulla 1 px i sidled.

## 1.46.0 – 2026-11-10

Funktions- och rättningsversion för alla som kör programmet. Byt TaggKontrollPro.exe – ingen omanalys behövs. Agenten (1.5.6) är oförändrad.

- Nytt: kryssrutan "Bilagan i klartext" i supportpaketet ger bilagan rattningsfacit.csv i klartext medan resten av paketet är anonymiserat, med godkännande för varje utskick (LÄS_MIG avsnitt 15.3).
- Nytt: kryssrutan Valfri i Ny signal och Nytt delobjekt (LÄS_MIG avsnitt 7.12). En äldre version (1.45.x) kan inte besluta en Nästa version med en sådan ändring – besluta den i 1.46.0.
- Nytt: modelljämförelsen visar en signal eller ett delobjekt som blivit valfri eller obligatorisk som "Ändrat krav" (LÄS_MIG avsnitt 7.7).
- Rättat: Slå upp alias i supportpaketet godtar bara 8 tecken 0–9 och a–f, och ett annat värde ger ett fast besked utan att värdet skrivs i beskedet eller i loggen (LÄS_MIG avsnitt 15.3).
- Rättat: supportpaketet räknar virtuella tabeller i databasen bara som antal, utan namn och modul. Kvittot efter Exportera allt för flytt varnar när datamappens databas har en sådan tabell (LÄS_MIG avsnitt 11 och 15.3).
- Rättat: en sortering på Trafikslag avbryts med ett besked om stationslistan eller sammanslagningen ändras under tiden, i stället för att ge en tyst fel ordning (LÄS_MIG avsnitt 6.1).
- Rättat: sidhuvudet, licensmärket, licensdialogen och stationslistans sida i smala fönster (LÄS_MIG avsnitt 10 och 8.9.2). Med bara inkorgens piller kan sidan fortfarande rulla i sidled vid 481–521 px.
- Inte provat: Windows 10 och 11, filvalsdialoger och högkontrast. Bilagan i klartext har bara provats med testdata.

## 1.45.1 – 2026-11-08

Rättningsversion utan nya funktioner för alla som kör programmet; den är inte brådskande, utom för den
som bekräftar namn tillsammans med kolleger eller använder rapporten Träffsäkerhet. Byt
TaggKontrollPro.exe – ingen omanalys behövs, och den nya agenten (1.5.6) kan bytas när det passar.

- Viktigt: ett sökord med en versal söker skiftlägeskänsligt i bildkortets sökruta och i iFIX-jämförelsens
  avvikelselista, som i övriga sökfält. Skriv sökordet med gemener för de gamla träffarna (LÄS_MIG avsnitt
  4.5 och 6.1).
- Rättat: ✓ Bekräfta och "Ta bort bekräftelsen" frågar på nytt om en kollega ändrar bekräftelsen medan
  frågan "Fortsätta ändå?" står öppen, i stället för att skriva över ändringen (LÄS_MIG avsnitt 6.2.2).
- Rättat: supportpaketet utelämnar namn med teckenreferenser utan semikolon och med Windows-1252-koder,
  "Slå upp alias" klarar stationerna i bilagan rattningsfacit.csv, och kryssrutan för bilagan visar varför
  den inte kan väljas. Agenten 1.5.6 utelämnar också sådana rader (LÄS_MIG avsnitt 15.3, LÄS_MIG_AGENT.txt
  avsnitt 11.1).
- Rättat: flyttfiler som inte kan kontrolleras ger ett besked med fel-id, och en flyttfil med en virtuell
  tabell avvisas i stället för att läsas in. Rapporten Träffsäkerhet stoppar inte programmet vid ett internt
  fel och säger när sparade jämförelsepunkter inte kunde läsas (LÄS_MIG avsnitt 8.3.1 och 11).
- Rättat: licensmärket, dagarna kvar och licensdialogen fungerar bättre i smala fönster, och i filterlistor
  med fler än 300 värden stannar fokus på det valda värdet (LÄS_MIG avsnitt 6.1 och 10).
- Inte provat: Windows 10 och 11, filvalsdialoger och högkontrast – prova i en testinstallation först, särskilt
  om ni kör programmet som tjänst. Namngivna teckenreferenser utan semikolon (t.ex. &auml) avkodas inte –
  läs igenom supportpaketet innan du skickar det.

## 1.45.0 – 2026-11-06

Ny funktionsversion med rapporten Träffsäkerhet och en valfri bilaga till supportpaketet; alla som kör
programmet berörs, men den är inte brådskande. Byt TaggKontrollPro.exe – ingen omanalys behövs, och den
nya agenten (1.5.5) kan bytas när det passar.

- Viktigt: sparade filter med versaler i sökordet kan ge färre träffar. Sökningen följer nu samma regel i
  alla sökrutor, och ett gement sökord söker som förut. Skriv sökordet med gemener för de gamla träffarna
  (LÄS_MIG avsnitt 4.5 och 6.1).
- Nytt: rapporten Träffsäkerhet (fliken Rapport) jämför programmets namnförslag med de namn du rättat eller
  bekräftat, per namnled och per regel. Förslag i rättningslistor som är för långa eller har tecken som
  inte godtas ignoreras, och raden läses in (LÄS_MIG avsnitt 8.3.1 och 6.2.4).
- Nytt: valfri bilaga rattningsfacit.csv i supportpaketet, med de rättade och bekräftade namnen där
  förslaget avviker. Bilagan är kunddata även när den är anonymiserad, och klartext kräver ett godkännande
  för varje utskick (LÄS_MIG avsnitt 15.3).
- Rättat: supportpaketet och agenten 1.5.5 utelämnar loggrader där ett känt namn står med en teckenreferens,
  till exempel &#xC4; (LÄS_MIG avsnitt 15.3, LÄS_MIG_AGENT.txt avsnitt 11.1).
- Rättat: licensbannern anger ingen giltig dag när nästa licens inte räcker för taggarna, och en flyttfil med
  kolumner som räknas ut ur andra kolumner avvisas med ett tydligt besked utan att något ändras (LÄS_MIG
  avsnitt 10 och 11).
- Rättat: detaljpanelen visar inte längre en station ur en ändrad stationslista före omanalysen, och
  stationslistans ledtråd säger semikolon först (LÄS_MIG avsnitt 6.3.2 och 8.9.2).
- Rättat: Ja i frågan "Någon annan har just ändrat …" skriver bara över det du såg, och radredigeraren
  visar "Sparar …" när sparningen dröjer (LÄS_MIG avsnitt 6.1 och 6.2).
- Rättat: i smala fönster syns licensmärket, nyckeltalen och licensdialogen, tabellens ⋮-meny går att nå med
  detaljpanelen öppen, och filterlistorna läses bättre upp av skärmläsare (LÄS_MIG avsnitt 6.1 och 10).
- Inte provat: Windows 10 och 11, filvalsdialoger och högkontrast (standardtexten) – prova uppgraderingen i
  en testinstallation först, särskilt om ni kör programmet som tjänst.
- Inte provat: bilagan rattningsfacit.csv med riktiga anläggningsdata – läs igenom den innan ni skickar den,
  och skicka den bara till Mindeu AB.

## 1.44.0 – 2026-11-04

Ny funktionsversion med stationsnummer i stationslistan; alla som kör programmet berörs, men den är inte brådskande. Byt TaggKontrollPro.exe – ingen omanalys behövs, och den nya agenten (1.5.4) kan bytas när det passar.

- Nytt: stationslistan kan få kolumnen Nummer; taggar med nummerkod räknas till stationen på numrets listrad (namnregeln Station ur stationsnumret), och kolumnen Transportsystem visar typen, t.ex. Hiss (LÄS_MIG avsnitt 6.3.2, 6.1, 8.9.2).
- Nytt: analysens kvitto och vyn Visa listan… visar hur många taggar som räknats ur stationsnumret och vilka nummer som saknas i listan, med egen export (LÄS_MIG avsnitt 6.3.2, 8.9.2).
- Rättat: supportpaketen tål specialtecken – namn med osynliga tecken, fullbreddstecken eller accenter ersätts också, och raden utelämnas hellre än att namnet skrivs ut. Det gäller också ett namn med å, ä eller ö som står utan dem. Agenten ersätter också ett taggnamn i en kommentarrad i iFIX-exporten. Felet fanns i agenten 1.5.3 (LÄS_MIG avsnitt 15.3, LÄS_MIG_AGENT.txt avsnitt 11.1).
- Rättat: massbekräftelse av många markerade rader med ett filter ger ett tydligt besked i stället för ett oklart fel när anropet blir för stort (LÄS_MIG avsnitt 6.1).
- Rättat: licensbannern och licensdialogen säger när nästa licens börjar, om det blir ett glapp innan den tar vid (LÄS_MIG avsnitt 10).
- Rättat: förhandsvisningen av stationslistan visar fel före upplysningar och slår ihop fler än fem upplysningar om gemener till en rad (LÄS_MIG avsnitt 8.9.2).
- Rättat: kolumnen Förklaring visar förklaringen i stället för "–" efter omladdning (F5) eller Bakåt och Framåt (LÄS_MIG avsnitt 6.13).
- Inte provat: Windows 10 och 11, filvalsdialoger och högkontrast (standardtexten) – prova uppgraderingen i en testinstallation först, särskilt om ni kör programmet som tjänst.
- Inte provat: kolumnen Nummer i en svensk Excel med tusentalsavgränsare – skriv numren med semikolon, t.ex. 105;305, eller formatera kolumnen som text.
- Inte provat: namn med det långa s:et (ſ) eller bokstäver ur andra alfabet som bara liknar latinska tvättas inte i supportpaketet – läs igenom paketet innan du skickar det. Dagen i licenstexten tar inte hänsyn till om nästa licens taggtak räcker – kontrollera licensdialogen om du har flera licenser.

## 1.43.0 – 2026-11-02

Ny funktionsversion. Huvudnyheten är att fasetten Station kan visa bara stationerna i stationslistan. Alla som kör programmet berörs, men den är inte brådskande. Byt TaggKontrollPro.exe. Ingen omanalys behövs, men om namnregeln Station ur beskrivningen är på ber programmet om "Kör om analysen" en gång. Namnförslagen ändras inte. Agenten är ny (1.5.3): tvätten av loggarna i agentens supportpaket är förbättrad och INNEHALL.txt anger antalet utelämnade rader – byt den när det passar, den gamla fungerar vidare. Villkoren är oförändrade (1.6).

- Nytt: fasetten Station visar med en stationslista bara listans stationer, med "(Ej i stationslistan)" överst. Stationer som slagits samman med en station i listan räknas med, och knappen Större ruta gör rutan högre (LÄS_MIG avsnitt 6.1, 8.9.2).
- Rättat: sökning med versaler. Ett sökord med minst en versal söker skiftlägeskänsligt, ett helt gement sökord söker som förut. Sparade filter med versaler i sökordet kan ge färre träffar efter uppgraderingen, så kontrollera dem (LÄS_MIG avsnitt 6.1, 6.3, 6.12.1, 8.5).
- Rättat: namnregeln Station ur beskrivningen räknar en tagg till stationen bara när stationen i beskrivningen är skriven med versaler och är exakt lika med en känd station. Samma regel gäller trafikslagen och stationslistans vy. Analysen ber om "Kör om analysen" en gång när regeln är på. Namnförslagen ändras inte (LÄS_MIG avsnitt 6.1, 6.3.2).
- Rättat: knapparna på taggraden. Radredigeraren stängs inte i förtid medan en rättning sparas, fokuset på ✓ och ✎ står kvar, redigeraren syns alltid helt och Esc-ordningen följer det som ligger överst (LÄS_MIG avsnitt 6.1).
- Rättat: markeringen av rader. Ett nytt Shift-klick avbryter den föregående hämtningen, och Esc stänger det som ligger överst innan markeringen töms (LÄS_MIG avsnitt 6.1).
- Rättat: när en kollega har bekräftat och rättat samma tagg under tiden frågar programmet om båda ska skrivas över, i stället för att skriva över dem utan fråga (LÄS_MIG avsnitt 6.1, 6.2).
- Rättat: ingen licensvarning när varje utgång inom varningstiden följs av en inläst licens utan glapp och taggtaket räcker (LÄS_MIG avsnitt 10).
- Rättat: supportpaketet ersätter namn också inuti ord, när de är URL-kodade, vid "+" i frågesträngar och när å, ä och ö är skrivna med kombinerande tecken. En rad där två namn överlappar utelämnas, och INNEHALL.txt anger antalet. Spärren rymmer högst 2 000 000 namn (LÄS_MIG avsnitt 15.3).
- Inte provat: Windows 10 och 11, filvalsdialoger och högkontrast (standardtexten). Prova uppgraderingen i en testinstallation först, särskilt om ni kör programmet som tjänst.
- Känd begränsning: Shift-markering djupt i listan, sorterad på Beskrivning, kan ta några sekunder vid mycket stora datamängder. Förhandsvisningen av namnregeln bindestreck/understreck kan ta upp till ca 1 sekund extra när många taggar har nummerkod. Filtret "(Ej i stationslistan)" tar upp till ca 1 sekund vid ca 420 000 taggar om stationslistan har fler än 1 000 stationer (LÄS_MIG avsnitt 6.1).

## 1.42.0 – 2026-11-02

Ny funktionsversion. Huvudnyheten är att namn kan bekräftas och rättas direkt på taggraden, och att flera markerade rader kan bekräftas samtidigt. Alla som kör programmet berörs, men den är inte brådskande. Byt TaggKontrollPro.exe. Ingen omanalys behövs, och databasen är oförändrad. Agenten är ombyggd men oförändrad (1.5.2) och behöver inte bytas. Villkoren är oförändrade (1.6).

- Nytt: knapparna ✓ Bekräfta och ✎ Rätta på varje taggrad. ✓ bekräftar namnförslaget som det står, oavsett bedömning, och kvittot har Ångra i 10 sekunder. ✎ öppnar en redigerare på raden med namnkontroll. Kolumnen kan döljas under tabellens ⋮ (LÄS_MIG avsnitt 6.1, 6.2.2).
- Nytt: markera flera rader med Ctrl- och Shift-klick och bekräfta dem med högerklick på markeringen. Bekräftelsen sparas som en körning i Rättningshistoriken och kan ångras där. Högst 10 000 rader kan markeras (LÄS_MIG avsnitt 6.1, 6.2, 6.2.2, 6.2.3).
- Rättat: vid en rättning med "Bekräfta namnet" frågar programmet om en kollega har bekräftat taggnamnet under tiden, i stället för att skriva över bekräftelsen utan fråga. Gäller också ✎ på taggraden (LÄS_MIG avsnitt 6.2).
- Rättat: supportpaketet blir klart också när databasen har mycket många olika namn. Namn som inte hinner få alias utelämnas hellre än att visas otvättade, även inuti ord och URL-kodade namn. INNEHALL.txt anger antalet utelämnade rader (LÄS_MIG avsnitt 15.3).
- Rättat: valet "(Ej i stationslistan)" i filtret Trafikslag svarar lika snabbt som övriga fasetter när stationslistan har högst 1 000 stationer (LÄS_MIG avsnitt 6.1).
- Rättat: migreringsrapportens tabell Skillnader mellan stationer räknar unika taggnamn per station. Antalen är lika med fasetten Station när ett taggnamn bara finns på en nod (LÄS_MIG avsnitt 8.3).
- Rättat: en ny Forge-export tar aldrig över föräldralösa batcher eller körningar, och Ångra av en export tar bara bort det exporten skrev (LÄS_MIG avsnitt 8.5).
- Rättat: stationslistan. Ersätt fungerar efter en flyttfil med avvikande metadata, ett fel före exporten ger ett felmeddelande i stället för en tom fil, och en CSV-fil med en titelrad som innehåller "kod" läses in (LÄS_MIG avsnitt 8.9.2).
- Rättat: förhandsvisningen av namnregeln bindestreck/understreck räknar också stationerna ur beskrivningen (LÄS_MIG avsnitt 6.3.1).
- Rättat: Rättningshistoriken sparar inte hela stationslistan för varje massbekräftelse när fler än 500 stationer är valda. Databasen växer inte i onödan.
- Inte provat: Windows 10 och 11, filvalsdialoger och högkontrast (standardtexten). Prova uppgraderingen i en testinstallation först, särskilt om ni kör programmet som tjänst.
- Känd begränsning: Shift-markering djupt i listan, sorterad på Beskrivning, kan ta några sekunder vid mycket stora datamängder. Förhandsvisningen av namnregeln bindestreck/understreck kan ta upp till ca 1 sekund extra när många taggar har nummerkod. Filtret "(Ej i stationslistan)" tar upp till ca 1 sekund vid ca 420 000 taggar om stationslistan har fler än 1 000 stationer (LÄS_MIG avsnitt 6.1).

## 1.41.0 – 2026-10-30

Ny funktionsversion. Huvudnyheten är en stationslista som läses in från kundens lista över stationer. Alla som kör programmet berörs, men den är inte brådskande. Byt TaggKontrollPro.exe. Efter uppdateringen körs analysen om en gång, eftersom stationerna räknas om. Agenten är oförändrad (1.5.2) och behöver inte bytas. Villkoren är oförändrade (1.6).

- Viktigt: efter uppdateringen visar programmet "Kör om analysen" en gång, eftersom namnregeln Station ur beskrivningen är på från början. Sparade filter som pekar på en nummerstation, t.ex. A10001, ger inga träffar efter omanalysen; välj i stället stationen ur beskrivningen, t.ex. QQA (LÄS_MIG avsnitt 6.3.2).
- Nytt: stationslistan. Kundens lista över stationer läses in från Excel eller CSV under Inställningar, med förhandsvisning före sparning, visning, export och borttagning. Listan följer med i flyttfilen och påverkar inga namnförslag (LÄS_MIG avsnitt 8.9.2).
- Nytt: trafikslag i taggtabellen när en stationslista är inläst. Filtret Trafikslag ligger under Station, och kolumnen Trafikslag slås på under tabellens ⋮. Trafikslaget skrivs inte i någon export (LÄS_MIG avsnitt 6.1 och 8.5).
- Nytt: namnregeln Station ur beskrivningen. Taggar vars namn börjar med en nummerkod räknas till stationen i beskrivningen, t.ex. QQA från "QQA-10001, Driftberedd". Namn, föreslaget namn, bedömning och motivering ändras inte (LÄS_MIG avsnitt 6.3.2).
- Ändrat: Exporthistoriken visar rader i exportloggen som hör till en Forge-körning som saknas, med antal taggar. Raderna kan tas bort med Städa bort…, så att taggarna räknas som ej exporterade (LÄS_MIG avsnitt 8.5).
- Rättat: en beteckningslista (BIP) som slås på medan en analys sparar sitt resultat gör inte längre analysen några sekunder senare klar; kolumnen BIP-kod räknas om direkt efter analysen (LÄS_MIG avsnitt 6.13).
- Rättat: historiken över undantag och gatewayexporter sparar inte hela stationslistan för varje körning när fler än 500 stationer är valda. Databasen växer inte med stationslistan, och äldre rader läses som förut.
- Inte provat: filtret "(Ej i stationslistan)" tar vid ca 420 000 taggar upp till ca 1 sekund i filterpanelen. Prova uppgraderingen i en testinstallation först, särskilt om ni kör programmet som tjänst (LÄS_MIG avsnitt 6.1).

## 1.40.0 – 2026-10-28

Ny funktionsversion. Alla som kör programmet berörs, men den är inte brådskande. Byt TaggKontrollPro.exe; ingen omanalys behövs. Agenten är ombyggd som 1.5.2 och ska bytas för att maskeringen av lösenord i citattecken och klamrar ska gälla; första skanningen efter bytet läser om alla bilder. Databasmotorn och vissa bibliotek är uppdaterade utan ändring av data, flyttfiler eller licenser.

- Viktigt: agenten 1.5.2 läser om alla bilder vid första skanningen efter uppdateringen, så den tar längre tid (LÄS_MIG_AGENT.txt avsnitt 1 och 4). Analysen använder tillfälligt ca 0,5 GB mer arbetsminne när den sparar resultatet, och Excelfiler skrivs tillfälligt i datamappen (upp till ca 1 GB ledigt utrymme vid en stor tagglista eller export) (LÄS_MIG avsnitt 5.5 och 6.2.4).
- Snabbare: analysen sparar sitt resultat på ungefär halva tiden vid stora datamängder, taggtabellen och filtren under Exportstatus visar antalen på några tiondels sekund vid ca 420 000 taggar, och fasetterna räknas inte om efter varje sparad filterändring (LÄS_MIG avsnitt 5.5 och 6.1).
- Ändrat: bildkortet visar datakällor bara där kopplingen till platshållaren är säker; övriga visas i Struktur som "kunde inte kopplas säkert". Kopplingen sker i bakgrunden och blockerar inte längre flytt eller avslut (LÄS_MIG avsnitt 6.8.1.2).
- Ändrat: Excelfiler med orimliga talformat eller mycket text i en cell nekas med ett besked. Rättningslistor får högst två minuter per uppladdning (LÄS_MIG avsnitt 6.2.4 och 14).
- Ändrat: flyttfiler som har ändrats utanför programmet kontrolleras innan de tas i bruk; ogiltiga rader läses inte in och en fil vars index inte stämmer avvisas, med notis om antalen (LÄS_MIG avsnitt 11).
- Rättat: massbekräftelse, inläsning av rättningslistor och annullering fungerar också när namn eller kommentarer är lagrade i ett ovanligt format. "Markera alla" annullerar alla rättningar i urvalet. Undantag, gateway-export, Forge-batcher och massbekräftelse klarar mycket stora stationsurval (LÄS_MIG avsnitt 6.2.3, 6.5 och 8.5).
- Rättat: avslut under start, till exempel första starten efter en uppgradering, är klart inom ca 19 sekunder och görs om vid nästa start (LÄS_MIG avsnitt 4.4).
- Rättat: feltexter med hänvisning till menyval som inte finns pekar nu på rätt meny; supportpaketet visar arbetsminne och databasstorlek (LÄS_MIG avsnitt 15 och 15.3).
- Rättat: databasmotorn är uppdaterad till SQLite 3.54.1, och ett HTML-bibliotek som programmet inte använder har två kända sårbarheter rättade. Inga funktioner, exporter eller flyttfiler ändras (LÄS_MIG avsnitt 15.3).
- Rättat: datakällornas etiketter i bildkortet täcker inte längre platshållaren i bilden vid zoom 100, 200 och 400 % (LÄS_MIG avsnitt 6.8.1.2).
- Rättat: agenten 1.5.2 maskerar användarnamn och lösenord i bildernas texter och VBA-kod också inom citattecken och klamrar (LÄS_MIG_AGENT.txt avsnitt 1).
- Inte provat: Windows 10/11, filvalsdialoger och högkontrastläge, Edge-etiketter i bildkortet, och tiderna är uppmätta på teamets testserver med ca 420 000 taggar – prova i en testinstallation först, särskilt om ni kör programmet som tjänst (LÄS_MIG avsnitt 14).

## 1.39.0 – 2026-10-27

Ny funktionsversion. Alla som rättar eller bekräftar namn och alla som kör programmet som tjänst berörs, men den är inte brådskande. Byt TaggKontrollPro.exe; första starten räknar avstängda namnregler om i bakgrunden, och agenten 1.5.1 är ombyggd men agent 1.5.0 fungerar fortfarande. Databasmotorn är uppdaterad utan ändring av data, flyttfiler eller licenser.

- Viktigt: vid start kan två notiser visas: om databasen innehåller delar som inte kommer från programmet (programmet fungerar som vanligt, kontakta supporten) och om en databas ligger utanför datamappen som har #, % eller ? i namnet (följ stegen, programmet flyttar inte filen) (LÄS_MIG avsnitt 3.2 och 15).
- Nytt: rättningar och bekräftelser sparar det automatiska förslag som gällde när namnet ändrades, och Ångra tar med det; rättningar från tidigare versioner har inget sparat förslag (LÄS_MIG avsnitt 6.2).
- Rättat: flytt-importen på Windows kunde avbrytas när en iFIX-agent skickade en skanning samtidigt eller strax efter start; importen väntar nu in det pågående arbetet (LÄS_MIG avsnitt 11).
- Rättat: sparningar kunde i sällsynta fall misslyckas med "database is locked (517)", och att spara Felaktig namnsättning bindestreck/understreck med oförändrat värde kunde få programmet att hänga (LÄS_MIG avsnitt 6.3.1).
- Rättat: massbekräftelsen och Forge-batcherna svarade "Begäran är för stor" vid stora stationsurval; nu lyckas de vid första klicket (LÄS_MIG avsnitt 6.2.2 och 8.5).
- Rättat: avslut med ett bakgrundsjobb igång är klart inom ca 20 sekunder, och jobbet görs om vid nästa start (LÄS_MIG avsnitt 4.4).
- Rättat: Exportstatus visar rätt även vid mycket stora exportloggar, Excel- och CSV-exporten sorterad på Status har fast ordning bland lika rader, och listan Namnbyten visar många stationer i cellen Urval (LÄS_MIG avsnitt 6.1 och 8.2).
- Rättat: bildinläsning från mapp packar en struktur en gång även när samma bild finns flera gånger i en nod (felet fanns sedan 1.38.0), och en bild som inte kan lagras får status fel med orsak (LÄS_MIG avsnitt 9.10 och 5.6).
- Rättat: vyn Manuella rättningar och filtren under Exportstatus och Larm aktivt svarar snabbare vid stora datamängder, och export och analys går något snabbare (LÄS_MIG avsnitt 6.1, 6.2.3 och 14).
- Inte provat: Windows 10/11, filvalsdialoger och högkontrastläge, och tiderna är uppmätta på teamets testserver med 420 000 taggar – prova i en testinstallation först, särskilt om ni kör programmet som tjänst (LÄS_MIG avsnitt 14).

## 1.38.1 – 2026-10-23

Rättningsversion. Alla som läser in rättningslistor från Excel, har datamappen på en nätverksenhet eller har #, % eller ? i mappnamnet berörs. Byt TaggKontrollPro.exe; första starten räknar om avstängda namnregler innan fönstret öppnas, och inloggningarna avslutas först vid en nedgradering.

- Viktigt: första starten efter uppgraderingen räknar om avstängda namnregler för alla taggar, ungefär tio sekunder vid 420 000 taggar, innan programfönstret öppnas (LÄS_MIG avsnitt 4.5).
- Viktigt: vid nedgradering till 1.38.0 avslutas alla inloggningar, så alla måste logga in igen (LÄS_MIG avsnitt 4.5).
- Nytt: namnregler som är av från början – regeln slås på per server och station, kortet visar hur många taggar den skulle gälla, och två nya regler, Platsnummer efter stationen och Komponentnummer med bokstav, är av från början (LÄS_MIG avsnitt 8.9.1).
- Rättat: övertagandet av en äldre version tömmer inloggningarna direkt, så att gamla inloggningar inte kan gälla igen efter ett misslyckat övertagande (LÄS_MIG avsnitt 4.5).
- Rättat: felvärden i Excel, som #N/A och #REF!, i rättningslistor blev felkoder i namn, person eller kommentar; nu hoppas raden över med orsak eller läses in utan den cellen (LÄS_MIG avsnitt 6.2.4).
- Rättat: datamappen på en nätverksenhet eller ett USB-minne kunde krascha programmet vid ett läsfel, i stället för ett felmeddelande (LÄS_MIG avsnitt 3.2).
- Rättat: databasen hamnade i fel fil när datamappen hade #, % eller ? i namnet. En tom databas efter uppgraderingen: kontakta supporten innan du gör något annat (LÄS_MIG avsnitt 3.2).
- Rättat: filtren Har kommentar, Bekräftad och Avstängda namnregler svarar under en sekund vid 420 000 taggar, och Excel- och CSV-exporten med många bekräftelser använder ungefär 10 MB extra minne i stället för 120–170 MB (LÄS_MIG avsnitt 14).
- Inte provat: Windows 10/11, filvalsdialoger och högkontrastläge – prova i en testinstallation först, särskilt om ni kör programmet som tjänst (LÄS_MIG avsnitt 14).

## 1.38.0 – 2026-10-21

Ny funktionsversion. Alla som arbetar med rättningar i Excel, bekräftar namn, har många stationer eller
använder bildanvändningen berörs, men den är inte brådskande. Byt TaggKontrollPro.exe; den nya filen kan
själv stoppa den körande versionen för alla, databasen uppgraderas vid första starten och du behöver inte
köra om analysen. Agenten finns som ny version 1.5.0, men byte behövs bara för bildens struktur.

- Viktigt: just vid uppgraderingen från 1.37.x måste alla användare öppna sina fönster igen, eftersom 1.37.x
  inte sparar inloggningarna när den stoppas; från 1.38.0 behålls inloggningarna vid uppgradering (LÄS_MIG
  avsnitt 4.5). Bilder som lästes in före 1.38.0 saknar strukturen och datakällornas namn tills bildkällan
  läses om, och bilder från en agent kräver agent 1.5.0 och en fullständig skanning (LÄS_MIG avsnitt 6.8.1.2).
- Nytt: Läs in… → "Rättningslista (Excel)…" – granskade Excellistor blir manuella rättningar, bekräftelser
  och kommentarer, med kolumnval, förhandsvisning, konflikthantering och Ångra (LÄS_MIG avsnitt 6.2.4).
- Nytt: "Bekräfta namnet" i detaljpanelen och ⋮ → "Bekräfta namnen i urvalet…" – granskade namn märks
  Bekräftad och blir Inaktuell om namnet ändras; kolumn, filter och exportkolumner (LÄS_MIG avsnitt 6.2.2).
- Nytt: ⋮ → "Manuella rättningar…" – alla manuella rättningar i en vy med läge, källa och förslag, annullering
  av en eller många med förhandsvisning av påverkan, och Ångra (LÄS_MIG avsnitt 6.2.3).
- Nytt: kommentar per tagg i detaljpanelen, med ikon, kolumn, filtret "Har kommentar" och kolumnen
  Taggkommentar i exporten (LÄS_MIG avsnitt 6.2.1).
- Nytt: namnregler per server och station – raden "Gäller:" under varje regel i Inställningar → Namnregler,
  med Alla, "Valda…" och "Alla utom valda…", mönster och förhandsvisning (LÄS_MIG avsnitt 6.12.1).
- Nytt: bildkortet visar bildens objekt som ett träd (Referenser ⇄ Struktur) och skriver med knappen "Visa
  datakällor" datakällans namn i bilden i stället för iFIX platshållare (LÄS_MIG avsnitt 6.8.1.1 och 6.8.1.2).
- Ändrat: fliken Bilder visar bara bilder som förval; globala skript och dynamouppsättningar visar du genom att
  välja dem under Typ, och antalet på fliken, sökningen och exporten följer filtret (LÄS_MIG avsnitt 6.1.1).
- Rättat: migreringsrapporten tog över 30 minuter med omkring 30 000 stationer (nu omkring 15 sekunder);
  kortet Sammanslagning av stationer blockerade fönstret 8–15 sekunder efter sparade förslag; filtret Station
  med mycket många valda stationer gjorde fönstret trögt.
- Inte provat: Windows 10/11, filvalsdialoger och högkontrastläge. Analysen tar 5–7 procent längre med
  regelurval, antalen i sidopanelen kan ta några sekunder med filtret Bekräftad vid 420 000 taggar, och bildens
  struktur är provad mot leverantörens exempelbilder, inte en anläggning i drift – prova i en testinstallation
  först (LÄS_MIG avsnitt 14).

## 1.37.0 – 2026-10-17

Ny funktionsversion. Alla som använder bildanvändningen, har iFIX-servrar med omvända tecken i taggnamnen eller har mycket många stationer berörs, men den är inte brådskande. Byt TaggKontrollPro.exe; databasen uppgraderas vid första starten, agenten (1.4.0) är oförändrad och du behöver inte köra om analysen.

- Viktigt: databasen får en ny kolumn för korrigerade taggnamn vid första starten. Du kan gå tillbaka till 1.36.0 genom att byta tillbaka filen; har du slagit på den nya inställningen visar 1.36.0 bara namnen som de står i iFIX (LÄS_MIG avsnitt 6.3.1).
- Nytt: fliken Bilder – alla inlästa bilder per nod med status, antal taggar, förhandsbild och iFIX-version, med sökning, filter, sortering och export; ingångar från Taggar, Data, Bildkällor och rapporten (LÄS_MIG avsnitt 6.1.1 och 6.8.1).
- Nytt: Inställningar → "Felaktig namnsättning bindestreck/understreck" – vänder _ och - i taggnamn för valda datakällor, med förhandsvisning, märket ⇄, kolumnen "Namn i iFIX", filtret "Korrigerat namn" och kolumnen "Korrigerat namn" i exporterna. Avstängd från början (LÄS_MIG avsnitt 6.3.1 och 6.1).
- Nytt: stationslistorna i Inställningar och Forge-batcher visar högst 200 rader och söker fram resten; "Markera alla" heter nu "Välj alla" och gäller alla stationer (LÄS_MIG avsnitt 6.3 och 8.5).
- Rättat: Forge-förhandsvisning och -export med fler än 32 766 valda stationer gav fel; Forge-export med många stationer i en batch är mycket snabbare; programmet blev trögt efter ett besök i Inställningar eller Forge-batcher med tiotusentals stationer.
- Inte provat: Windows 10/11, filvalsdialoger och högkontrastläge. Med omvända tecken på alla noder tar omräkningen vid sparande omkring 10 s och omanalysen omkring 65 s vid 420 000 taggar; Namnbyten-listan läser fortfarande namnet i iFIX – prova i en testinstallation först (LÄS_MIG avsnitt 14).

## 1.36.0 – 2026-10-14

Ny funktionsversion. Alla som använder bildanvändningen och iFIX-agenten berörs, men den är inte brådskande. Byt TaggKontrollPro.exe, kör om analysen och byt gärna TaggKontrollAgent.exe (1.4.0); databasen och flyttfilen fungerar som förut.

- Viktigt: kör om analysen efter uppgraderingen. Taggar som börjar med HIST_COLL (Historian Collector) får då ingen station och räknas som systemtaggar. Uppgraderingen bryter öppna fönster en sista gång (LÄS_MIG avsnitt 3.4 och 4.1).
- Viktigt: för förhandsbilder från iFIX-agenter, byt agenten till 1.4.0 och klicka på Fullständig skanning i agentlistan (LÄS_MIG avsnitt 9.5). Bilder som lästs in från mapp eller zip före 1.36.0 behöver läsas om.
- Nytt: bildkort – en iFIX-bild visas som den såg ut vid senaste sparning, med taggar och referenser, utskrift och export av listan (LÄS_MIG avsnitt 6.8.1 och 6.8.2).
- Nytt: förhandsbilder och bildtäckning per bildkälla under ⋮ → iFIX-agenter (LÄS_MIG avsnitt 6.8.3 och 9.7).
- Nytt: fönstret fortsätter efter en omstart eller ett kort avbrott, och kolumnbredder i fliken Taggar går att ändra (LÄS_MIG avsnitt 4.1 och 6.1).
- Nytt: en iFIX-CSV med flera noder delas per nod; stor datamodell skapas snabbare; `-version` i programmet (LÄS_MIG avsnitt 5.3, 7.16 och 12).
- Nytt: SÄKERHETSPOLICY.md ingår i paketet – hur programmen utvecklas, kontrolleras och signeras.
- Säkerhet: en särskilt konstruerad fil som såg ut som Excel kunde få programmet att stanna av minnesbrist; sådana filer avvisas nu. Ett manuellt stationsnamn kan inte längre ge mappdel i Forge-filnamn.
- Rättat: tjänsten som inte startade visar nu orsaken; tom taggtabell vid snabb rullning; dolt fönster som frös i Edge; klippta kolumnrubriker; knapparna i agentlistan ryms (två rader).
- Inte provat: Windows 10/11, filvalsdialoger och högkontrastläge; bildkortet markerar inte taggens plats i bilden ännu – prova i en testinstallation först (LÄS_MIG avsnitt 14).
- Paketet ersatt 2026-10-14 kl. 23:30: två olämpliga filnamnsexempel i LÄS_MIG avsnitt 8.5 utbytta mot neutrala; programfilerna oförändrade, ny kontrollsumma för zip-filen.

## 1.35.2 – 2026-10-13

Rättningsversion med fokus på säkerhet. Byt TaggKontrollPro.exe; agenten (1.3.3, samma kod, nysignerad), flyttfilen, licenserna och villkoren (1.6) är oförändrade. Rekommenderas för alla.

- Säkerhet: Excelbiblioteket är uppdaterat och stänger 15 kända sårbarheter vid inläsning av trasiga eller elaka Excelfiler; en trasig fil ger ett fel med fel-id i stället för att programmet stannar. Nytt tak 256 MB per Excelfil.
- Säkerhet: inlästa flyttfiler kontrolleras före bytet – storlekstak (4/1/8 GB), integritetskontroll, främmande utlösare/vyer avvisas; misslyckas bytet återställs datan. Uppladdningstak 2 GB (import) och ca 8 GB (flyttfil). Flyttfiler från tidigare versioner läses in som förut (LÄS_MIG avsnitt 11).
- Snabbare: "Ej exporterade" och "Väntar på export" via en ny intern tabell – vid 315 000 taggar 2,4 → 0,5 s respektive 4–8 → ca 1,1 s; svaren oförändrade (LÄS_MIG avsnitt 14).
- Rättat: filnamn med å, ä, ö i nedladdningar kodas korrekt.
- Ändrat: Excelexportens interna stilmall har ny elementordning – giltig, men filerna är inte byte för byte lika 1.35.1.
- Inte provat: Excelexporten i ett riktigt Excel; flyttimport tar 10–30 % längre tid; filvalsdialoger och Windows 10/11.

## 1.35.1 – 2026-10-12

Rättningsversion. Byt TaggKontrollPro.exe; agenten (1.3.3), databasen, flyttfilen och villkoren (1.6) är oförändrade. Rekommenderas för alla med fler än 100 000 taggar.

- Snabbare: sidopanelens antal vid filter räknas i gemensamma genomgångar – vid 315 000 taggar t.ex. Status 1,9 → 0,8 s, 50 valda system 3,6 → 0,7 s, Larmområde 1,1 → 0,3 s (LÄS_MIG avsnitt 14). Antalen är oförändrade.
- Ändrat: regeltabellen "Så föreslås namn" och kortet Namnregler visas och ändras bara med giltig licens och är märkta "Konfidentiellt – ingår i licensen"; exporten av tabellen har en sekretessrad. Motiveringen per tagg och analysen är oförändrade (LÄS_MIG avsnitt 6.12 och 8.9.1).
- Rättat: ingen vågrät rullning i Taggar vid telefonbredd; detaljpanelen ryms i fönstret.
- Rättat: texten vid `-installera-tjanst` visar agentkanalens verkliga läge.
- Rättat: exportlåset täcker larmrapportens tabeller och förklaringskolumnen; Forge-förhandsvisningen och batchen räknar på samma sätt (dokumenterat i LÄS_MIG 8.5).
- Inte provat: filvalsdialoger och Windows 10/11; "Ej exporterade" med många exporter tar fortfarande ett par sekunder vid 315 000 taggar.

## 1.35.0 – 2026-10-09

Ny funktionsversion. Alla som använder programmet berörs, men den är inte brådskande. Byt TaggKontrollPro.exe, och gärna TaggKontrollAgent.exe (1.3.3); databasen och flyttfilen fungerar som förut.

- Viktigt: första starten bygger två larmindex i databasen (några sekunder). Har din datamodell referenser som är märkta som bakåt med citattecken eller blanksteg, kör analysen om. Stoppa tjänsten före bytet om du kör programmet som tjänst (LÄS_MIG avsnitt 3.4).
- Nytt: förklaring av varje tagg och typ på svenska – kolumnen Förklaring, detaljpanelen och fliken Export (LÄS_MIG avsnitt 6.13).
- Nytt: systemträd i filtren – teknikslag, systemserie och system, med Träd | Lista (LÄS_MIG avsnitt 6.1).
- Nytt: filtren Larmområde och Larmprioritet och rapporten "Larm per station" (LÄS_MIG avsnitt 6.7 och 8.3).
- Nytt: TaggKontrollPro.exe och TaggKontrollAgent.exe är signerade av Mindeu AB (LÄS_MIG avsnitt 3.1).
- Rättat: installation och avinstallation av tjänsten väntade på en dialogruta utan skrivbord, till exempel över ssh (fanns i 1.34.2).
- Rättat: misslyckad tjänstinstallation lämnade en halvfärdig tjänst, och agentparning vid gränsen på 200 kunde lämna tomma poster i agentlistan.
- Rättat: motiveringen för signalnamn, "Krockar nu" efter manuell rättning, bakåtreferenser i datamodellen och exportknapparnas fördröjning efter licens.
- Inte provat: Windows med riktiga Edge-fönster och filvalsdialoger – prova i en testinstallation först.
- Inte provat: breda larmfilter (t.ex. Larm aktivt) tar längre tid för fasetterna än i 1.34.2 – vänta på resultatet i stället för att klicka igen.
- Inte provat: generering av en ny version med ca 10 000 typer tar ca 7,6 s på Windows-testservern – mål 5 s, inte åtgärdat.

## 1.34.2 – 2026-10-09

Rättningsversion. Byt bara TaggKontrollPro.exe. Uppgradera alla: demoläget kan inte längre exportera, och en säkerhetsbrist i nedladdningen av sparade zip-filer är rättad.

- Viktigt: demoläget (utan licenskod) kan inte längre exportera till fil. Excel, CSV, rapporter, NodeSet2-filer, Forge- och gateway-batcher och listorna kräver en giltig licens (LÄS_MIG avsnitt 10). Flyttfil och supportpaket går alltid att spara. Är licensen utgången kan datamodellversioner och sparade zip-filer fortfarande laddas ner.
- Säkerhet: om en flyttfil hade ändrats kunde en sparad Forge- eller gateway-zip-fil peka på en fil utanför datamappen och laddas ner. Nu går det bara att ladda ner vanliga filer i exportmappen. Felet fanns sedan tidigare versioner. Inget känt kundfall.
- Inte provat: versionen 1.34.2 har inte körts på Windows. Teamet har provat 1.34.1 på en Windows-testserver, men inte riktiga Edge-fönster eller filvalsdialoger – prova i en testinstallation först om ni kör som tjänst.
- Inte provat: utgången licens i en riktig installation – arkivet och låsen är bara provade med automatiska tester. Ladda ner en datamodellversion och en zip-fil innan ni förlitar er på det.

## 1.34.1 – 2026-10-09

Rättningsversion. Byt bara TaggKontrollPro.exe. Uppgradera om ni har en datamodell som skriver riktningen på kopplingar med 0 eller 1, eller om ni använder valideringen av datamodellen; övriga kan vänta.

- Viktigt: har datamodellen en koppling som skriver riktningen med 0 eller 1, välj ⋮ → "Kör om analysen" efter uppgraderingen (LÄS_MIG 5.5).
- Rättat: en typ tappade sin bastyp och sina ärvda signaler när modellfilen skrev riktningen med 0 eller 1 (1.34.0).
- Rättat: en agent som togs bort eller spärrades medan den loggade in kunde läggas tillbaka i registret utan hemlighet. Vid 200 anslutna agenter förbrukade ett nytt parningsförsök koden i onödan, och en agent som inte var klar visades som ansluten (1.34.0, LÄS_MIG avsnitt 9).
- Rättat: i valideringen gav "Försök igen" samma fel tills listan ändrades. Info-rader kunde stå kvar med "Läser fynden…", fokus hamnade fel efter Försök igen, och kolumnen Förval i profilkortet radbröts i upp till fem rader (1.34.0, LÄS_MIG avsnitt 7.15 och 8.9).
- Rättat: kontrollen av Nästa version tar ungefär en minut i stället för två vid ca 10 000 typer. Hindret vid beslut är oförändrat (LÄS_MIG avsnitt 7.15).
- Inte provat: Windows. Teamet har provat på en testserver med Linux. Prova i en testinstallation först om ni kör programmet som tjänst.
- Inte provat: riktningen med 0 och 1 i en verklig datamodell. Kontrollera modellträdet efter analysen och kontakta software@mindeu.se om något ser fel ut.

## 1.34.0 – 2026-10-09

Ny funktionsversion för dig som ändrar datamodellen. Byt ut TaggKontrollPro.exe; villkor och brandvägg påverkas inte. Agenten finns som 1.3.2 (ombyggd med Go 1.27.2, byt när det passar). Läs "Vad behöver jag göra?" i releasetexten först.

- Viktigt: första starten strukturerar befintliga modellversioner i bakgrunden. Programmet går att använda under tiden, och förloppet syns i Datamodellversioner (LÄS_MIG 7.2).
- Viktigt: en datamapp från före 1.21.0 kan få en annan namnrymd för exporterade instanser. Kontrollera den i Inställningar före nästa export (LÄS_MIG 8.9, avsnitt 6).
- Nytt: validering av datamodellen med fel, varningar och information per version, en rapport, märken i Modellträd och hinder vid beslut av en ny version (LÄS_MIG 7.15, 8.3).
- Nytt: profil för Codesys eller generisk OPC UA per modellserie under Inställningar (LÄS_MIG 8.9).
- Rättat: en agent som loggade in på nytt kunde få sin nya anslutning stängd under belastning, vilket gav ett kort avbrott. Felet fanns i 1.33.1 (LÄS_MIG avsnitt 9).
- Rättat: namn från en kunds datamodell låg kvar i programmet och i TaggKontrollPro.exe. Nu är de borta, och dialogerna är generiska.
- Säkerhet: programmeringsverktyget Go uppgraderat till 1.27.2, som rättar tio kända säkerhetsbrister. Felet fanns i 1.33.1.
- Inte provat: Windows. Teamet har provat på en testserver med Linux. Prova i en testinstallation först om ni kör programmet som tjänst.
- Provat: uppgradering från 1.33.1 med två versioner utan modellnamn. Från 1.33.0 är den inte provad. Ta en säkerhetskopia av datamappen före första starten.
- Tar tid: kontrollen av en ändring i Nästa version kan ta ungefär 2 minuter på mycket stora modeller (ungefär 10 000 typer och 16 ändringar). Den körs i bakgrunden. Vänta på resultatet.

## 1.33.1 – 2026-10-08

Rättningsversion för er som har använt Ersätt användare i datamodellförvaltningen, och för er som tar bort typer i fliken Modellträd. Byt ut TaggKontrollPro.exe; data, villkor, brandvägg och agenten på iFIX-noderna påverkas inte.

- Viktigt: har ni använt Ersätt användare med valet "Ersätt också i fritext" i 1.32.1 eller 1.33.0, kontrollera motiveringar och kommentarer som nämner de ersatta personerna (LÄS_MIG 7.14).
- Rättat: en ägandeform med typografisk apostrof, till exempel "Anna’s", kunde ersättas i fritext av Ersätt användare. Nu lämnas den orörd och redovisas i kontrollen (LÄS_MIG 7.14).
- Rättat: kontrollen efter Ersätt användare redovisade ett längre valt namn som "annan användare" trots att det ersattes, och felmeddelandena om genitiv är tydligare (LÄS_MIG 7.14).
- Rättat: Ta bort typ stoppades med "refereras av 1 nod i filen" när modellfilen skrev en referens med ett kortnamn i stället för den vanliga identiteten (LÄS_MIG 7.9).
- Rättat: villkorsdialogen och Ersätt användare kunde inte användas i smala fönster eller med zoomad webbläsare (LÄS_MIG 7.14).
- Inte provat: Windows. Teamet har provat på en testserver med Linux. Prova i en testinstallation först om ni kör programmet som tjänst.
- Rättat: byte av bastyp i Modellträd tog inte bort den gamla bastypens referens när modellfilen skrev den med ett kortnamn, så typen kunde få två bastyper; självtestet upptäcker nu en sådan fil (LÄS_MIG 7.9).

## 1.33.0 – 2026-10-08

Ny funktionsversion för er som tar fram migreringsrapporten. Byt ut TaggKontrollPro.exe; data, villkor, brandvägg och agenten på iFIX-noderna påverkas inte.

- Viktigt: kommer ni från 1.32.0 gäller också rättningen i 1.32.1 (Ersätt användare, LÄS_MIG 7.14). Läs den posten.
- Nytt: fliken Rapport visar migreringsrapporten på skärmen med innehållsförteckning, hopfällbara avsnitt och tabeller. Ett understruket antal öppnar taggarna i Taggar, och Tillbaka leder till rapporten (LÄS_MIG 8.3).
- Nytt: Spara som HTML ger en fristående fil med innehållsförteckning och tabeller, som kan skrivas ut eller sparas som PDF i webbläsaren. Spara som text ger samma textfil som förut. Varje tabell kan sparas som CSV eller Excel i filformatet från Inställningar (LÄS_MIG 8.3, 8.9).
- Inte provat: Windows. Teamet har provat på en testserver med Linux. Prova i en testinstallation först om ni kör programmet som tjänst.
- Inte provat: utskrift till PDF är provad i Chromium, inte i Edge på Windows, och Excelfiler är inte öppnade i Microsoft Excel. Kontrollera utskriften och filen innan ni lämnar dem vidare.

## 1.32.1 – 2026-10-08

Rättningsversion för er som har använt Ersätt användare i datamodellförvaltningen. Byt ut TaggKontrollPro.exe; data, villkor, brandvägg och agenten på iFIX-noderna påverkas inte.

- Viktigt: har ni använt Ersätt användare med valet "Ersätt också i fritext" i 1.32.0, kontrollera motiveringar och kommentarer som nämner de ersatta personerna (LÄS_MIG 7.14). Hjälptexten under valet säger nu att fritexten inte kan ersättas i efterhand.
- Rättat: Ersätt användare kunde ändra en annan användares namn i fritexter när namnen hade ett ord gemensamt (1.32.0). Det gällde också genitiv ("Anna Bergs"), dubbla mellanslag, radbrytning och annan versalisering. Nu lämnas andra användares namn orörda, och bytet med många skyddade namn går snabbare (LÄS_MIG 7.14).
- Rättat: kontrollen efter Ersätt användare varnade "oväntat kvar" för ett förnamn som också var en annan användares namn, och klassade ett namn i ändringsloggen fel när fritextvalet var av. Den valda personens genitiv ("Annas") ersätts inte och redovisas nu under förväntat kvar som böjd form. Sådana förekomster syntes inte alls i 1.32.0 (LÄS_MIG 7.14).
- Rättat: förhandsvisningen och "Visa koden" visar ändringarna i kortnamnen vid namnbyte och borttagning av en typ, och modellfilen blir snabbare att skapa när många typer tas bort. Statusraden under "Ej vald" visas hel i smala fönster (LÄS_MIG 7.10, 7.13).
- Inte provat: Windows. Teamet har provat på en testserver med Linux. Prova i en testinstallation först om ni kör programmet som tjänst.
- Inte provat: Ersätt användare i fritext visar bara genitiv på s och 's som böjd form i kontrollen. Den valda personens namn med bindestreck ("Anna-listan") ersätts inte och visas inte i kontrollen; andra användares namn skyddas även i sådana former. Kontrollera fritexter med sådana former efter bytet.

## 1.32.0 – 2026-10-08

Ny funktionsversion för er som ändrar datamodellen i programmet eller ansvarar för personuppgifter i
det. Byt ut TaggKontrollPro.exe; data, villkor, brandvägg och agenten på iFIX-noderna påverkas inte.

- Viktigt: godkännandet av ändringar är ett stöd för er interna kontroll, men inget
  behörighetsskydd, och personer hos en uppdragsgivare kan inte vara förvaltare (LÄS_MIG 7.13).
- Viktigt: har ni slagit på godkännandet, gå inte tillbaka till en äldre version. Den känner inte
  till godkännandet och kan besluta en ny version utan det.
- Nytt: godkännande av ändringar i datamodellen – varje ändring kan krävas godkänd av en annan
  person (rollen Datamodellförvaltare) innan den tas med i en ny version. ⋮ → "Inställningar…" →
  Modellförvaltning, av från början (LÄS_MIG 7.13).
- Nytt: listan Nästa version kan filtreras på status, med "Före och efter" och "Logg" per ändring,
  och historiken och ändringsförteckningen visar vem som godkände (LÄS_MIG 7.13).
- Nytt: Ersätt användare – en persons namn och Windows-konto ersätts med till exempel "Tidigare
  användare 1" i hela databasen, med förhandsvisning och kontroll efteråt. Kopior utanför databasen
  gallras separat (LÄS_MIG 7.14).
- Inte provat: versionen på Windows. Kör ni programmet som tjänst eller med lokala konton, prova i
  en testinstallation först.

## 1.31.1 – 2026-10-08

Rättningsversion för er som ändrar datamodellen i fliken Modellträd. Byt ut TaggKontrollPro.exe;
data, villkor, brandvägg och agenten på iFIX-noderna påverkas inte.

- Rättat: en typ kunde få ett namn som bara var prefixet (till exempel K_) om namnfältet lämnades
  tomt i "Ny typ" eller "Byt namn på typ" (LÄS_MIG 7.9).
- Rättat: en typ som fortfarande användes av en global variabel i modellfilen kunde tas bort, och
  filen fick då en hänvisning som inte gick att följa (LÄS_MIG 7.9).
- Rättat: efter namnbyte på en typ fanns det gamla namnet kvar som kortnamn (alias) i modellfilen.
- Rättat: "Förslag på ny typ" kunde föreslå ett namn med tecken som programmet sedan inte godtog
  (LÄS_MIG 7.11).
- Rättat: ofullständig text i Metadata, fel länkfärg i fliken Data i mörkt tema och sidledsrullning
  av hela sidan i fliken Taggar.
- Nytt: BEROENDEN.txt – läsbar förteckning över ingående bibliotek, för IT- och säkerhetsgranskning.
- Inte provat: versionen på Windows. Kör ni programmet som tjänst, prova i en testinstallation först.

## 1.31.0 – 2026-10-08

Ny funktionsversion: programmet hjälper dig att bygga nya typer i datamodellen, och brandväggen
ändras bara när du själv ber om det. Inga nya villkor och dina data behålls.

- Viktigt: att installera programmet som Windows-tjänst öppnar inte längre brandväggen. Regeln för
  iFIX-agenterna skapar du själv, när agenterna ska användas, med kommandot som visas färdigt under
  ⋮ → "iFIX-agenter…". En regel som redan finns står kvar. Skript som kör
  `-installera-tjanst -brandvagg` nekas och måste ändras (LÄS_MIG 3.5 och 9.3).
- Nytt: Förslag på ny typ – programmet föreslår namn, bastyp och signaler för en ny typ (en mall i
  datamodellen för en sorts komponent) utifrån taggar som saknar motsvarighet, och visar vad
  förslaget bygger på. Fliken Modellträd → "+ Ny typ…", eller "Föreslå typ…" i taggens
  detaljpanel. Kräver licens (LÄS_MIG 7.11).
- Nytt: valfria signaler och nya datatyper – markera att alla instanser av en typ inte behöver ha
  en viss signal eller ett visst delobjekt ("Gör valfri"), och lägg till uppräkningar (till exempel Av = 0, Auto = 1) och
  enkla strukturer under Datatyper → "Ny datatyp…". Analysen och exporterna påverkas inte
  (LÄS_MIG 7.12).
- Nytt: brandväggsstatus under ⋮ → "iFIX-agenter…" och i fliken Data – programmet visar om regeln
  för agenterna finns och ger ett kommando att kopiera till Kommandotolken eller PowerShell.
- Säkerhet: biblioteket för Excelfiler är uppdaterat. Tidigare kunde en manipulerad Excelfil få
  programmet att krascha vid inläsning.
- Rättat: ändringsdialogerna i fliken Modellträd tappade det du hade skrivit om de stängdes av
  misstag (Esc eller klick utanför). Nu sparas ett utkast som kommer tillbaka nästa gång.
- Rättat: namnbyte på en typ som en annan typ använder som delobjekt kunde stoppas av programmets
  kontroll av modellfilen.
- Inte provat: brandväggsdelen på Windows, och Excelfilerna är inte öppnade i Microsoft Excel av
  teamet. Kontrollera regeln i Windows Defender-brandväggen och öppna en exporterad fil innan du
  lämnar den vidare.

## 1.30.0 – 2026-10-07

### Viktigt vid uppgradering
- Inga nya villkor. Inget nytt i databasen eller flyttfilen; 1.29.0 kan öppna en datamapp från 1.30.0.
- Uppgradering genom att byta ut TaggKontrollPro.exe rör aldrig brandväggen.
- Brandväggsregeln "TaggKontroll Pro agentkanal" tas nu bara bort när den finns (vid
  -installera-tjanst -brandvagg … och -avinstallera-tjanst). Tidigare kördes borttagningen alltid,
  vilket kunde ge ett onödigt larm "regel borttagen" i Windows brandväggslogg. Utskriften anger om
  regeln skapades, ersattes, inte fanns, eller om läget inte kunde avgöras (LÄS_MIG 3.5).

### Nytt
- Kodvyn i Modellträd (knappen Kod eller Alt+K, kräver licens): NodeSet2-koden för vald nod,
  hela modellfilen eller en enskild ändring i Nästa version med markering + ~ − och U-nummer.
  Sökning i hela filen med träfflista, Gå till rad, hopp mellan kod och träd, hopp mellan
  ändringar, kopiera och ladda ner utsnitt. Klarar en modellfil på 200 MB (LÄS_MIG 7.10).

### Ändrat och rättat
- Medlemsnamnen i detaljrutans medlemslista syntes inte vid 1440/1920 px (sedan 1.29.0).
- Mappen kodvy_tmp i datamappen (kodvyns arbetsyta) kan undantas från säkerhetskopior.

### Kända begränsningar
- U-nummer i kodvyn knyts till elementet, inte till enskilda rader.
- "Visa koden" för en ändring som tar bort en medlem ger även notisen "Noden finns inte i
  version X" – rättas i 1.31.0.

## 1.29.0 – 2026-10-07

### Viktigt vid uppgradering
- Inga nya villkor.
- Fliken Datakällor heter Data. All inläsning startar med "Läs in…" i fliken eller i sidhuvudet
  (hette "Importera data"). ⋮-menyn är grupperad (Data, System, Fönster); Flytt och säkerhetskopia
  ligger under System.
- Datamodellen kan ändras i modellträdet, men programmet ändrar aldrig PLC-projektet – det verktyg
  som äger modellen är master. 1.28.x visar de nya ändringsslagen som hinder.

### Nytt
- **Inaktivera en datakälla** utan att ta bort den: taggar, rättningar, undantag och exportlogg
  finns kvar men ingår inte i analys, filter, KPI eller exporter; räknas mot taggtaket; hamnar
  aldrig på gatewayns borttagningslista. Chippet "Inaktiva källor"; Aktivera återställer exakt.
- **Vyn Data:** Läs in… (Taggar, Datamodell, Från iFIX), kolumnerna Bilder och Hälsa, Agenter och
  inkorg i vyn, rad om noder som bilderna refererar men som inte är inlästa.
- **Ändra datamodellen i modellträdet:** ny typ, byt namn, byt bastyp, beskrivning, ta bort typ,
  signaler och delobjekt, standardvärden – med motivering, löpnummer, logg, konsekvenskontroll
  (hinder, varningar, extra bekräftelse vid NodeId-ändring), markeringar i trädet, Nästa
  version-kortet, förhandsvisning och jämförelse med U-nr. Genererad NodeSet2 ändrar och tar bort
  noder i befintlig fil med självtest. Typtilldelningen följer namnbyten.
- **Metadata i detaljrutan** (standardvärden, dolda medlemmar, attribut, referenser), sökning i
  metadata och raden "Modellfilen".
- Supportpaketet anonymiserar ändringslistans namn, konton, motiveringar och standardvärden.

### Ändrat
- Hälsokontrollens sammanfattning sparas mellan ändringar.
- Undantagsregler prövas bara mot aktiva källor.

### Kända begränsningar
- Valfria medlemmar, nya datatyper, kodvy och redigerbar kod kommer i 1.30.0; godkännandeflöde
  (datamodellförvaltare) i 1.31.0.

## 1.28.1 – 2026-10-06

### Rättat
- Excel-import: en Excelfil med kolumnen Nod (och en enda nod) fick filnamnet som datakälla i
  stället för noden i kolumnen, så att inlästa bilder inte matchade taggarna. Nu gäller kolumnen
  Nod alltid; nodfältet i dialogen används bara när kolumnen saknas.

### Nytt
- Importdialogen föreslår kända iFIX-noder (bildernas noder först) och varnar om namnet inte är ett
  iFIX-nodnamn eller inte finns bland de inlästa bilderna.
- Kvittot visar varifrån noden kom och har knappen Koppla… när noden tagits ur filnamnet –
  kopplingen datakälla → iFIX-nod ger bildanvändning utan ny import. Fliken Datakällor visar samma
  anmärkning med länk.

### Viktigt vid uppgradering
- En Excelfil som tidigare lästs in under filnamnet som nod blir vid ny inläsning en ny datakälla
  bredvid den gamla – ta bort den gamla under Datakällor.

## 1.28.0 – 2026-10-06

### Viktigt vid uppgradering
- Inga nya villkor.
- Fliken Forge-batcher heter nu Export och samlar all taggexport; Exportera-dialogen är borttagen
  (knappen Exportera i sidhuvudet öppnar fliken). Sparade flikval från äldre versioner öppnar Export.
- Sammanslagning av stationer ligger nu under Inställningar; fliken Datakällor länkar dit.
- 1.27.0 kan öppna en datamapp från 1.28.0; analyserar 1.27.0 om visar 1.28.0 sedan "Kör om analysen".

### Nytt
- **Namnregler** (Inställningar): alla programmets namnregler i grupper med klartextnamn, regel-ID,
  beskrivning och antal taggar. 97 regler kan stängas av; strukturella regler, kontrollen mot
  datamodellen och informationssteg är fasta med angiven orsak, följdregler följer sin huvudregel.
  Sök, filter, "Alla på" per grupp, beroendedialog, förhandsvisning (övergångstabell, nya namn per
  regel, krockar, modellförslag, exporterade taggar per mål) och "Spara och analysera om". Ändringar
  loggas per regel. Med alla regler på är resultatet identiskt med 1.27.0.
- Detaljpanelen visar steget "Avstängd namnregel" med länk till regeln; ny fasett "Avstängda
  namnregler"; hjälpvyn får kolumnen Status och avsnittet "Stänga av regler"; rapporten och Excelns
  sammanfattning nämner avstängda regler när någon är av.
- **Fliken Export:** formatval Excel/CSV · Rapport · NodeSet · Forge-batcher · Gateway · Listor,
  startar med Förvald export, statusrad för förval/ändrat val, knapprad som säger vad som exporteras,
  samlad exporthistorik för Forge och gateway. Forge-batcher kan vara förvald export. Exportfiler
  och exportloggar är byte för byte som i 1.27.0.

### Ändrat
- Kontrast: reglagen i läget Av och länkar i varningsrutor i mörkt tema.
- Ångra i Forge-historiken är avstängd i läsläge.
- Forge-kortet i fliken Export visas direkt även med flera hundra tusen taggar.

## 1.27.0 – 2026-10-06

### Viktigt vid uppgradering
- Modellträdet kräver nu en giltig licens. I demoläget och när alla licenser gått ut visas fliken
  utgråad med knappen "Licens…"; med giltig licens och överskridet taggtak fungerar den som förut.
  Datamodellen kan ändå läsas in, analyseras och visas/exporteras under Datamodellversioner.
- Vid första starten skapas ett index i gatewayloggen (några sekunder vid stora loggar); exporter
  väntar under tiden. Första analysen efter uppgraderingen tar cirka 10 % längre (engångs).
- 1.26.0 kan öppna en datamapp från 1.27.0. Har datamappen analyserats om i 1.26.0 medan
  BIP-förslag var på, kör om analysen i 1.27.0 (programmet uppmanar till det).
- Inga nya villkor.

### Nytt
- **Namnförslag enligt beteckningslistan (BIP)** där datamodellen saknar motsvarighet: ny inställning
  under Inställningar → Beteckningslista, av från början, slås på efter en förhandsvisning som visar
  vad som ändras. Ny bedömning "Rättad – enligt BIP" med egen färg, egen rad i fasetten och delsiffran
  "varav enligt BIP n" under KPI:n Rättad. Datamodellen är alltid förstahandsval; BIP styr bara
  komponentdelen. Motiveringen får källan "Beteckningslista" och hjälpvyn "Så föreslås namn" ett eget
  avsnitt. Med inställningen av är resultatet identiskt med 1.26.0.
- **Modellförslag med BIP:** nya typer namnges `K_<domän>_<BIP-kod>` och benämningen blir Description i
  NodeSet2-filen när förslaget tas med i en version. Modellträdet visar BIP-kod när en lista är aktiv.
- **Kontrollfråga vid export:** om taggar redan exporterats till Forge eller ett gatewaymål med ett
  annat namn än det som nu föreslås visas dialogen "Tidigare exporterade namn ändras" med lista,
  "Spara listan", "Skriv över" och "Avbryt". Jämförelsen görs i varje måls egen namnform. Forge-paketet
  får `Namnbyten.csv` när byten finns.
- **Panelavsnittet "Tidigare":** föregående förslag (namn, bedömning, modellversion, tidpunkt) och
  senast exporterat namn per mål – visas bara när något skiljer.

### Ändrat
- BIP-förhandsvisningens varning räknar bara riktiga namnbyten per mål.
- Bekräftelsen "Ta bort licens" låg bakom licensdialogen – rättad.

## 1.26.0 – 2026-10-06

### Viktigt vid uppgradering
- Licens- och användarvillkoren version 1.6 (bland annat punkt 12.6 om beteckningslistor). Alla
  användare godkänner villkoren på nytt vid första start.
- TaggKontroll Pro som Windows-tjänst: efter byte till 1.26.0 startar tjänsten, men import och
  agentdata nekas tills någon har godkänt villkoren i ett programfönster eller kört
  `TaggKontrollPro.exe -installera-tjanst -godkann-villkor` som administratör (LÄS_MIG 4.5).
- TaggKontrollAgent 1.3.1: tjänsten startar inte förrän
  `TaggKontrollAgent.exe -installera-tjanst -godkann-villkor` har körts som administratör, med samma
  skanningsflaggor som vid installationen (LÄS_MIG_AGENT avsnitt 4, Uppgradering).

### Nytt
- **Kolumnen BIP-kod:** programmet jämför varje taggs komponent med en beteckningslista och visar
  koden i en egen kolumn, med filter, ett avsnitt i detaljpanelen, tre kolumner sist i Excel- och
  CSV-exporten (BIP-kod, BIP-benämning, BIP-system) och ett avsnitt i rapporten.
- Inbyggd lista: BIP-koder 3.0.2, ett urval av typ- och systembeteckningar ur BIP (förvaltas av
  BIM Alliance Sweden). Välj vilka discipliner som ska ge träff; de som brukar finnas i
  fastighetsautomation är förvalda. Koder med en bokstav matchas bara om du väljer det.
- Egen lista: en nyare version eller fastighetsägarens egen beteckningslista kan läsas in som CSV-
  eller Excelfil (Inställningar, kortet Beteckningslista). Varje inläsning sparas som en version.
- Funktionen är avstängd från början, även i befintliga datamappar. Den slås på under Inställningar,
  kortet Beteckningslista.
- Hjälpvyn "Så föreslås namn" visar "Ej beräknad" i kolumnen Antal taggar när analysen behöver köras
  om, med knappen Analysera om nedanför tabellen.

### Ändrat
- Beteckningslistan ändrar inga föreslagna namn, motiveringar eller bedömningar.
- Excelfiler med ogiltiga cellreferenser eller radnummer över 1 048 576 nekas vid inläsning med ett
  begripligt meddelande (beteckningslista och taggar ur Excel).

## 1.25.0 – 2026-10-06

### Nytt
- **Varför detta namn:** detaljpanelen visar steg för steg hur det föreslagna namnet tagits fram –
  en rad per namndel (station, system, komponent, signal) med gammalt och nytt värde, varför, och
  vilken namnregel som användes. Rutan "Att kontrollera" visar det du själv bör kontrollera.
- Programmet säger att något finns eller saknas i datamodellen bara när det har slagit upp det i
  den datamodell analysen gjordes mot. Inbyggda regler står som "Regel i programmet – ingen kontroll
  mot datamodellen". Ett namn på en anläggningsdel (t.ex. FF02) förklaras som just det: numret
  kommer från taggen, inte från modellen.
- Filtret "Belägg i datamodellen" (Kontrollerat / Regel i programmet / Kunde inte kontrolleras /
  Avviker) och kolumnen "Varför" i taggtabellen.
- Hjälpvyn "Så föreslås namn" (⋮ → Hjälp) beskriver hur namnen tas fram och listar alla namnregler
  med antal taggar; tabellen kan exporteras.
- Tre nya kolumner sist i Excel och CSV: Motivering per namndel, Belägg i datamodellen, Att
  kontrollera. Rapporten har avsnitten "Så har namnen tagits fram" och "Okända mönster".

### Ändrat
- Kolumnen Motivering i Excel och CSV har samma namn och plats som tidigare men innehåller nu
  sammanfattningen. För en analys gjord av en äldre version står den tidigare texten kvar tills
  analysen körs om. Föreslagna namn och bedömningar är oförändrade.

## 1.24.0 – 2026-10-06

### Nytt
- **Supportpaket** (⋮ → Skapa supportpaket…): en zip-fil med loggar, panikloggar,
  systeminformation, versioner, licensläge (utan koder), inställningar, databasens schema och antal
  samt jobbhistorik – aldrig databasen, taggdata, modellfiler eller hemligheter. Dialogen visar fil
  för fil vad som ingår innan paketet skapas. Programmet skickar aldrig paketet; du skickar filen
  själv.
- Paketet är **anonymiserat som förval:** namn på noder, taggar, stationer, typer, modeller, filer,
  användare och datorer ersätts med alias (t.ex. Nod-K7Q2) och fritext med "<fritext, N tecken>".
  Aliasen är stabila för datamappen, och "Slå upp alias" i dialogen visar lokalt vilket namn ett
  alias står för. Namn i klartext väljs bara efter överenskommelse med leverantören. Loggrader
  skrivna av äldre versioner anonymiseras efter bästa förmåga – läs igenom paketet innan du skickar
  det.
- **Loggnivåer:** FEL, VARNING, INFO (förval) och DEBUG väljs i Inställningar → Loggning och
  felsökning och gäller direkt. "Utökad loggning i 30 minuter" finns under ⋮ → Om. Licenskoder,
  nycklar och sessionskakor loggas aldrig.
- **Kraschskydd:** ett internt fel i en åtgärd eller ett bakgrundsjobb stoppar inte längre
  programmet. Åtgärden avbryts med ett fel-id som också står på raden i loggen och i en paniklogg.
  Avslutas programmet ändå sparas felet och loggas vid nästa start.
- Kommandoraden: `TaggKontrollPro.exe -supportpaket <fil.zip>` skapar ett paket utan att programmet
  startar. Agenten: `TaggKontrollAgent.exe -supportpaket <fil.zip>` (och `-supportpaket-dbexporter`
  för ett anonymiserat utdrag ur en ny DBExporter-körning).

### Ändrat
- Felmeddelanden från programmet har ett fel-id som också står på loggraden – ange det när du
  kontaktar leverantören.

## 1.23.0 – 2026-10-06

### Nytt
- **Fliken Modellträd:** datamodellen visas som ett klickbart träd i två lägen – Typhierarki (vilken
  typ som bygger på vilken) och Uppbyggnad (vad en typ innehåller: delar, signaler och fält) – och
  två visningar som växlas med en knapp: ett grafiskt träd med zoom och panorering, och en utfällbar
  lista. Sök på typ, signal, datatyp och fält, teckenförklaring, "Fäll ut alla", "Anpassa" och
  "Till vald".
- Varje typ visar hur många taggar analysen kopplat till den. "Visa taggarna" öppnar fliken Taggar
  med det nya filtret Modelltyp. Hopp till trädet finns från taggens detaljpanel, från Modellförslag
  och från Datamodellversioner.
- Historiska modellversioner kan visas i trädet; en återkallad version märks. Aktiverar någon annan
  en ny version medan trädet är öppet visas ett besked, och trädet byter först vid klick på
  Uppdatera.
- Fliken fungerar i läsläge och utan licens; tangentbord och skärmläsare stöds.

### Ändrat
- Modelljämförelsen: "Ärvd från X" anger nu typen där signalen deklareras (den översta bastypen som
  har den), inte den närmaste bastypen. Det märks bara vid arv i fler än två nivåer.

## 1.22.0 – 2026-10-06

### Viktigt vid uppgradering
- Tidsbegränsade licenser räknas nu från startdatumet i licenskoden (normalt dagen koden
  skapades), inte från dagen den lästes in. Det gäller även licenser som redan är inlästa. En licens
  kan därför ha kortare tid kvar än tidigare eller redan ha gått ut – programmet går då i läsläge
  och alla data finns kvar. Leverantören byter koden på begäran: software@mindeu.se.
- Licens- och användarvillkoren är uppdaterade till version 1.5 och visas för godkännande vid
  första start.

### Nytt
- Licenser: samma kod ger samma slutdag oavsett var eller när den läses in. En licens kan ha ett
  startdatum i framtiden ("Kommande"). Licensdialogen visar hur många dagar som återstår. Nya
  licenskoder kräver version 1.22.0 eller senare; äldre koder fungerar.
- Klockskydd: om datorns klocka ligger mer än två timmar efter den tid programmet senast har sparat
  visas en klockvarning. Programmet fungerar som vanligt i 72 timmar; därefter spärras
  tidsbegränsade licenser (läsläge) tills klockan har gått ikapp eller en återställningskod från
  leverantören har lästs in. Sommar- och vintertid, byte av tidszon och små justeringar ger ingen
  varning. Evighetslicenser, taggbegränsade licenser och demoläget påverkas inte.
- Exporterade instanser: nya datamappar använder namnrymden `urn:taggkontroll:instanser`.
  Datamappar där exporter redan kan ha gjorts behåller sin tidigare namnrymd, så att redan
  exporterade id:n inte ändras. Inställningar visar vilken namnrymd som används. Forge- och
  edgeAggregator-exporten varnar om tidigare exporter gjorts med en annan namnrymd.
- Kontaktadressen är software@mindeu.se.

### Rättat
- Programmet kunde i sällsynta fall avslutas för alla användare om en analys startades samtidigt som
  en namnkontroll, rapport eller export kördes.
- CSV-exporten: datamodellens namn skyddas mot att tolkas som formel i kalkylprogram.

## 1.21.0 – 2026-10-05

### Nytt
- Tillbaka och Framåt i sidhuvudet (även Alt+vänsterpil/Alt+högerpil och musens sidoknappar).
  Sparade ändringar ångras aldrig – bara var du är och vad du tittar på.
- Godkänn alla i inkorgen, med fråga före och kvitto efter. Poster som kräver ditt val ligger kvar.
- Globala variabler och instanser i modellfilen (GVL) används aldrig som underlag för namnförslag.
- Gränssnittet fungerar bättre i smala fönster och med tangentbord; tydligare kontrast i ljust och
  mörkt tema.

### Rättat
- Ett dolt fält i den stängda detaljpanelen kunde ta emot tangenttryck.
- Fel i webbläsarens konsol när detaljpanelen öppnades för vissa taggar.

## 1.20.1 – 2026-10-05

### Ändrat
- Rubriker och filnamn i edgeAggregator- och Tunneller-exporterna följer modellens eget namn
  (ModelUri). Modelldelen i filnamnet är högst 40 tecken.
- Förtydligade importinstruktioner för Forge och gateway-exporterna.

### Rättat
- Dialogen "Ta med i nästa version" kraschade för en datamodell utan variabel- eller komponenttyper.

## 1.20.0 – 2026-10-05

### Nytt
- Troligen döda taggar: bedömning med förklaring, vyn "Troligen döda taggar" med möjlighet att
  undanta från export, filter och snabbvalet "Dölj troligen döda" i taggtabellen.

---

Programmet får endast användas enligt Licens- och användarvillkoren (VILLKOR.md i respektive
version). Kontakt och licenser: software@mindeu.se. © 2026 Mindeu AB.
