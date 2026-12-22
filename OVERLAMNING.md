# Överlämning: EPA-Gnesta (läget efter utkast 92, 22 dec 2026)

Bifoga den här filen i en ny chatt, eller klistra in den. Allt annat som behövs finns i GitHub-repot **Jmai80/epa-gnesta**, och den här filen ligger också där som `OVERLAMNING.md`.

> **Förslag på första meddelande i nästa chatt:**
> "Vi fortsätter med EPA-Gnesta. Läs OVERLAMNING.md (bifogad, finns också i repot Jmai80/epa-gnesta), särskilt avsnitt 0, koppla repot med push-behörighet, kör verktyg/forbered.sh och bekräfta att generatorn och fel.js går igenom. Svara på svenska. Berätta sedan kort hur du tänker arbeta med detaljer, höjder och prestanda, så skickar jag nästa foto."

---

## 0. Läs detta först: användarens tre krav inför nästa chatt (skrivet av Fable efter utkast 80)

Användaren är missnöjd med slarv i den här chatten och har bett uttryckligen om tre saker. De går före allt annat i den här filen.

### 0.1 Varje foto ska efterliknas i detalj

Ett foto är en beställning på **allt som syns i det**, inte bara på huset. Mina byggen har haft rätt huvuddrag men slarviga kanter, och användaren har sett det. Exemplet hen själv nämner: **staket som slutar för tidigt** (H072 och H107).

Arbeta så här med varje foto:

1. **Inventera innan du bygger.** Skriv en lista över allt i bilden, från förgrund till bakgrund: vägkant, kantsten, trottoar, staket, häckar, grindar, gångar, uppfarter, bilar, flaggstänger, lyktstolpar, växthus, uthus, träd, slänter, grannhus i bakgrunden. Skriv också hur långt varje sak sträcker sig: går staketet ut ur bild åt båda håll? Svänger det runt ett hörn?
2. **Bygg allt på listan, eller säg uttryckligen vad du hoppar över och varför.** Det som går ut ur bild ska fortsätta till en rimlig slutpunkt (tomtgräns, nästa gata, nästa uppfart), inte sluta vid husets hörn.
3. **Rendera från fotots kameraposition och jämför sida vid sida.** Lägg kameran där Street View-bilen stod (på gatan, cirka 2,5 m upp), med samma riktning. Gå sedan igenom inventarielistan punkt för punkt mot renderingen. Rendera också minst en vy som fotot inte visar, så att baksidor och ändar inte ser trasiga ut.
4. **Kontrollera proportioner mot något känt i bilden** (en garageport är cirka 2,5 m bred, en ytterdörr 2,1 m hög, en bil 4,5 m lång) i stället för att lita på OSM-konturen. Konturen innehåller ofta tillbyggnader som inte hör till huvudhuset.
5. **Rapportera ärligt:** vad som är byggt efter fotot, vad som är antaget, vad som är utelämnat. Användaren läser det och kontrollerar.

**Kända avvikelser som jag lämnar efter mig. Rätta dem gärna först, och fråga användaren om något är oklart:**

| Hus | Avvikelse mot fotot |
|---|---|
| H072 | Staketet är en rak bit framför huset (u −1 till 31). På fotot fortsätter det längs gatan åt båda håll och viker av inåt längs gångvägen i väster, med en lägre sned del. Häcken fortsätter också österut ur bild. |
| H072 | Balkongen är indragen i fasaden under taket på fotot. Jag byggde den utanpåliggande, eftersom motorn inte kan urholka en vägg. Det sa jag inte till användaren. Uteplatsens möbler och parasoll saknas. |
| H072 | Staketet är ett tätt brädstaket. På fotot är det ett glest, grått spjälstaket. Stilen `spjal` finns sedan utkast 86 (med egen färg per staket); byt till den med en grå `farg`. |
| H107 | Staketet har en öppning på 3 m vid entrén och slutar vid tomthörnen. Jag såg aldrig om det stämmer med fotot. Den vita kantlinjen på gatans norra sida är inte byggd. |
| H482/H448 | Häcken täcker bara sträckan framför de två husen. Bilarna, växthuset väster om huset, skogsbacken bakom husen och den långa grå byggnaden bakom garaget är inte byggda. Husets bredd är osäker: OSM säger 12,8 m, fotot tyder på cirka 10 m. Taket kan vara valmat i östra änden. |
| H668 (Duheric) | Ombyggt i utkast 81 efter två nya foton (se avsnitt 11). Inte byggt: motorvärmarstolparna och staketet längs vägen bortom gräsmattan (lägena går inte att avgöra), räcket vid södra hörnet, brunnslocken i Backgatan. Användaren: "huset stämmer nu mer med verkligheten". |
| H158, H181, H208 (Västra Storgatan vid Mariefredsvägen) | Byggda i utkast 82 (avsnitt 11). Inte byggt: flaggstången och antennmasten på backen bakom (lägena går inte att avgöra), den tunna grå stolpen vid boden, ett gult föremål framför H158 som bara blev en gul platta. Gatlyktorna placeras av motorn och står inte exakt som på fotot. H208:s veranda/räcke vid gaveln är gissad ur några få pixlar. |
| H214 (Mariefredsvägen) | Byggt i utkast 83 efter ett foto där huset knappt syns genom buskarna (avsnitt 11). Nästan allt utom formen (två delar, sadeltak på den norra) är antaget: fönster, takfärg, entrén. Grässträngen mitt i infartens mynning är inte byggd. |
| H333, H312, H286, H328 (Västra Storgatan, västra delen) | Byggda i utkast 84 (avsnitt 11). Inte byggt: den runda skylten (baksidan syns) vid trottoaren öster om H328, granen och björken mellan husen, bilen med takbox längst bak på parkeringen. H312:s och H286:s entréer och baksidor är antagna. |
| H636 och H1733, Rörhuset (Marielundsgatan) | Byggt i utkast 85 (avsnitt 11). Inte byggt: de blå containrarna långt bort till vänster, texten på den vita skylten (bara baksidan syns), ogräset på slänten, björkarna (motorn har ingen björk). Stängslet är ett stolpstängsel i stället för nät. Södra sidan, infarten och takskyltens färger är antagna. |
| H1518, Nygatan 16 (med H1734 och H1735) | Byggt i utkast 86 (avsnitt 11). Inte byggt: den mörka Audin och bilen bakom den vita (bara delvis i bild), berberishäcken är en röd låda i stället för buskar. Baksidan och sydöstra gaveln är antagna. |
| H1526 (med H1736), Nygatan södra delen | Byggt i utkast 86 (avsnitt 11). Inte byggt: trätrappan på tillbyggnadens södra sida (skymd av buskar), vägmarkeringen. Östra sidan, gavlarna och källaren mot norr är antagna. |
| Dansutskolan: H049 (med H1737, H1738), H1374, H1385, H1346, multisportplanen (förr H047) | Byggt i utkast 87 och 88 (avsnitt 11). Inte byggt: lekutrustningen och fordonen längst bort på foto två och tre i utkast 87, hagelmönstret (hoppetossa) på asfalten och texten på entrédörrens glas. Björkarna är förenklade. Västra gaveln, västra delen av södra sidan, gympasalens södra sida och H1374:s fönster är antagna. Parkeringsrutornas antal, gatlyktornas lägen och den vita bilens plats är antagna. Fågeldansens platta ligger 4 m under parkeringen (användaren uppskattar 3–5 m). |
| Dansutvägens smala del längs Dansutskolans östra sida (OSM-cykelvägen 41685703) | Körbar sedan utkast 90 (snabbläget; i EPA-läget är skolan inte en rutt). Betongblock, kantsten, buskar, lövdunge, gångvägslyktor, målbur och betongrör efter foto. Lyktorna norr om den första och blockradens slut är antagna. |
| H870 Hälsohuset (Östra Storgatan 57) med grannarna H916, H965, H861 och H798 | Byggt i utkast 89 (avsnitt 11). Inte byggt: texten TITAN på den blå containern, den lilla vita undertexten på Hälsohusets skylt (oläslig), träden längst bort, de avlägsna industrihusen bakom H798. Gatlyktan på fotot är motorns egen och står några meter längre söderut än på fotot. Taket på H870, långsidorna och baksidan, H798:s västra och norra sida, skorstenens läge och staketets slut i söder är antagna. |

Andra misstag i den här chatten, så att du slipper göra om dem:

- Jag blandade ihop adresserna på Torggatan tre gånger. **Fråga i stället för att gissa adresser**, och sätt aldrig en adress från en Street View-pinne (pinnen står på gatan).
- Jag hittade på en adress till H107 och fick ta bort den.
- Jag byggde ett mansardtak för hand med lutande skivor trots att motorn har `tak: "mansard"`. **Sök i `spel.js` innan du bygger något för hand.**
- Jag förväxlade norr och söder flera gånger (z växer söderut, så *mindre* z är norr). **Rendera en vy av platsen innan du bygger** och se vilket hus som hamnar till vänster.
- Jag lade ytor på listan `ytor` efter att `KARTA["ytor"]` skrivits om, så de försvann tyst. Kontrollera i `karta.js` att det du lagt till faktiskt kom med.
- Jag placerade kameran inne i ett hus och fick en oanvändbar rendering. Titta alltid på bilderna med `Read` innan du skickar dem.

### 0.2 Höjder: det svagaste i spelet just nu

Det tog fyra rundor att få H668 (Duheric-huset vid Backgatan) acceptabelt, och användaren sa att det fortfarande inte var bra. Felen var mina: först en kulle som begravde sockelvåningen, sedan huset i nivå med gatan fast tomten ligger cirka 1,6 m lägre, sedan en grop med vallar åt alla håll. **Utkast 81 löste det med en ny motorfunktion, tomtnivåer** (avsnitt 6.3). Använd den i stället för höjdankare när en tomt ligger på en annan nivå än gatan.

**Varför höjder är svårt i den här motorn:**

- Marken kommer från ett höjdgrid avläst från en topografisk karta (`verktyg/data/topo_hojd.json`), alltså höjdkurvor med 5 m ekvidistans. **Tomtnivåer, slänter, stödmurar och schaktade planer finns inte i datat.** Allt sådant måste läggas till för hand efter foto.
- Terrängnätet har 4 m rutor. En slänt på 1,6 m över 3 m bredd går inte att återge med det. **Tomtnivåer får ett 1 m-nät** (`finRutor`) över sina slänter.
- `bankKorr` drar marken intill en gata till gatans höjd, 3 m ut på gräset bortom vägkanten. Höjdankare ligger före `bankKorr` och förlorar därför alltid mot den nära en gata. **Tomtnivåer ligger efter `bankKorr`** och kan börja direkt vid vägkanten.
- `hojdankare` är viktade medelvärden. Stora ankare i närheten (Västra Storgatan har R = 15) vinner om de nya inte ligger tätt.
- Husgolvet läggs på högsta marken i fotavtrycket, så fel mark ger fel hushöjd.

**Rutin för höjder, gör den vid varje foto:**

1. Läs fotot efter höjdledtrådar **före** bygget: lutar gatan? Ligger tomten över eller under gatan, och hur mycket (räkna trappsteg, jämför med en bil eller ett staket)? Finns slänt, stödmur, trappa, sockel som syns mer på ena sidan?
2. Mät spelets mark med `hojd.js` i ett rutnät: gatans mitt, vägkant, tomtgräns, husets fyra hörn, bakom huset. Skriv upp skillnaden mellan gata och tomt och jämför med fotot.
3. Rätta marken innan huset byggs. Platt tomt: täta ankare (4 m mellanrum, R 3,5–4) över hela tomten. Sockelvåning på plan mark: `golvLyft`, inte upphöjd terräng.
4. Rendera en **profilvy från sidan**, längs gatan, så att nivåskillnaden mellan gata, slänt och hus syns. En vy rakt framifrån döljer höjdfel.
5. Mät igen efteråt med `hojd.js` och kontrollera att gatan intill inte fått hack.

**Förslag på motorförbättringar (inte gjorda, föreslå dem för användaren):**

- ~~Tomtnivåer som egen datatyp~~ — gjort i utkast 81 (avsnitt 6.3).
- **Stödmurar och slänter som geometri** (det finns redan `stodmurar` med staket; använd dem oftare i stället för att försöka luta terrängen brant).
- **Bättre höjddata:** Lantmäteriet har en markhöjdmodell med 1 m upplösning som jag tror är öppna data sedan 2025, men jag har inte kunnat kontrollera det härifrån (nätverket är spärrat). Fråga användaren om hen kan ladda ner rutan över Gnesta; då kan `topo_dem.py` ersättas och de flesta tomtnivåer bli rätt av sig själva.

### 0.3 Prestanda och minne på telefon och surfplatta

Spelet ska flyta på smartphone och iPad. Tänk på det i varje runda, och säg till innan något kostar mycket.

**Läget efter utkast 90** (mätt med `minne.js`, emulerad iPhone, två körningar): 3,16 miljoner hörn (3 160 308), 1 812 meshar, 320 texturkällor, heap 166–308 MB (brusigt), toppen under laddning 216–361 MB, laddning cirka 20 s, `karta.js` 2,71 MB. Utkast 89: 3 148 560 hörn, 1 812 meshar, 320 texturkällor.

**Grafik (utkast 91):** användarens vänner med Motorola och Samsung hade lagg. Uppmätt per bildruta i Pixel 5-emulering vid start: 1 494 ritanrop och 4,33 miljoner trianglar, varav skuggpasset 162 anrop och 1,22 miljoner. Nu:
- `riktaSol()` ritar på mobil om skuggkartan först när bilen rört sig 14 m (`skugga.gles`, `renderer.shadowMap.autoUpdate = false`). Bilen har då en egen mjuk skugga (`bilSkugga`) och tågen ingen. Kvar per bildruta: 1 333 anrop, 3,12 miljoner trianglar. Rör sig något nytt objekt: ta med det i listan i `anvandGrafik()`, annars lämnar det sin skugga kvar.
- `grafik`/`matGrafik()`: automatisk skärpa i stegen 1,5–0,7, och solskuggorna släcks (när bilen står still) om det inte räcker. Känner igen telefoner låsta till 30 bilder/s. Knappen **Grafik: auto/snabb/snygg**, sparas i `localStorage` (`epaGrafik`). Av i `?test`.
- `backdrop-filter` är avstängt på pekskärm.
- **Rutor (utkast 92):** `delaIRutor()` delar instansnäten (träd, slipers, bilar) i rutor om 360 m när världen är byggd, så att det som är bakom kameran gallras. Nät under 20 000 trianglar lämnas hela. Uppmätt i 16 vyer längs gatorna: i snitt 3,06 → 2,42 miljoner trianglar, 754 → 869 ritanrop, och ingen pixel skiljer jämfört med gallring avstängd. Mindre rutor sparade nästan inget mer men gav många fler ritanrop (240 m: 2,36 miljoner och 935). Nya instansnät behöver inget extra: de delas automatiskt om de ligger direkt i `scene`.
- **Kvar:** de sammanslagna nät som täcker hela kartan (de två största är 638 000 och 412 000 trianglar) syns alltid och kan delas på samma sätt. Inget är mätt på en riktig Android-telefon än.

**Dolda kostnader (utkast 85):** fasadlådor och skulpturdelar slås ihop utan index, så en låda kostar 36 hörn och en cylinder 144 (12 sidor, fasadlådor) eller 240 (20 sidor, skulpturdelar 0,2 m eller grövre). Ett stolpstängsel (`rails`) kostar cirka 65 hörn per meter. En `ytor`-polygon delas tills varje triangel har kanter under 5 m: långa smala trianglar blir upp till 1 024 bitar (3 000 hörn). Lägg därför stora ytor som flera rektanglar.

**Träd och buskar är dyrast nu:** ett `storaTrad` är 12 ikosaedrar à 240 hörn (cirka 2 900 hörn), `buskage` cirka 530 hörn per meter. Att byta kronornas `IcosahedronGeometry(r, 1)` mot `(r, 0)` (60 hörn) i motorn skulle minska alla träd och buskar med 75 %, men ändrar utseendet överallt; fråga användaren först. Sedan utkast 84 finns `"lod": 0` per `buskage`-rad: använd det för rader som döljs bakom andra (nära håll ser de kantiga ut). Utkast 80 i samma mätning: 2,94 miljoner hörn, 1 692 meshar, heap 225–293 MB. 1 728 hus, varav 64 har `fasadBoxar` med sammanlagt 8 097 lådor. Varje fotobyggt hus kostar 100–250 lådor, alltså växer världen med cirka 10–15 tusen hörn per hus.

**Regler för varje runda:**

- Kör `minne.js` före och efter. Rapportera siffrorna. Heapvärdet varierar ±40 MB mellan körningar, så kör två gånger innan du drar slutsatser.
- Räcken, spjälor och spaljéer är dyrast. En balkong med 20 spjälor är 20 lådor; överväg en enda låda med genomskinlig spjältextur (som `texBradstaket`).
- Var sparsam med bilar och med nya texturer. Nya `canvasTex` krymps till 1×1 efter uppladdning av `sparaMinne()`; sätt `userData.levande = true` om den måste ritas om.
- Inga nya material per hus. Återanvänd färger via hörnfärger.

**Större ombyggnad att föreslå.** Användaren har lämnat arkitekturen till oss och vill att spelet ska kunna spelas helt utan lagg på telefon. Jag har inte mätt bildfrekvens på en riktig telefon, så **börja med att mäta** (bildtid, antal ritanrop och trianglar per bild via `renderer.info`, på användarens egen telefon om möjligt) innan något byggs om. Mina förslag i den ordning jag skulle pröva dem:

1. **Dela världen i rutor (till exempel 128 m) och slå ihop geometrin per ruta** i stället för per typ över hela kartan. Då kan Three.js sortera bort rutor utanför synfältet, och dimman (`FogExp2`) gör att rutor längre bort än cirka 600 m kan döljas helt. I dag har många stora nät `frustumCulled = false` och ritas alltid.
2. **Detaljnivåer per ruta:** `fasadBoxar`, staket, buskage och bilar byggs bara för rutor nära spelaren och kastas (`geometry.dispose()`) när man kört därifrån. På håll räcker väggar och tak. Det sänker både minne och trianglar per bild, och gör att världen kan växa utan att telefonen märker det.
3. **Instansiera upprepade delar** (fönster, spjälor, stolpar) med `InstancedMesh` per ruta i stället för unika lådor. Bilar och träd görs redan så.
4. **Bygg geometrin i förväg** i generatorn och leverera den som binära, kvantiserade buffertar per ruta, i stället för att bygga allt i JavaScript vid start. Det kortar laddtiden (i dag cirka 18 s i emulering) och sänker minnestoppen under laddning, som är det som har kraschat iPhone förut.
5. **Billigare ljus på mobil:** gjort i utkast 91, se nedan.

Punkt 1 och 2 är den stora vinsten och kräver att `buildWorld` skrivs om kring rutor. Gör det som en egen runda, med `minne.js`, `mobil.js` och `fel.js` som skydd, och **fråga användaren innan du börjar**, eftersom det är dyrt att göra om.

---

## 1. Vad projektet är

EPA-Gnesta är ett EPA-traktorspel i webbläsaren (max 30 km/h, snabbläge finns) som utspelar sig i Gnesta. Kartan byggs från OpenStreetMap. Varje runda skickar användaren Street View-foton, hus-ID:n och beskrivningar, och spelet rättas efter dem. Spelet är bara till för vänner, så riktiga företagsnamn och skyltar får användas. Loggor ritas dock inte, bara namnen i vanlig text.

- **Repo:** `Jmai80/epa-gnesta` (publikt, gren `main`, GitHub Pages, troligen `https://jmai80.github.io/epa-gnesta/`, ej verifierat härifrån). Senaste commit är utkast 80 (se `git log -1`), pushad och kontrollerad med `git ls-remote`.
- **Claude-artefakt (privat):** slug `01c7f6c0-bdaf-446f-b006-ca02cd9d5a05`, länk https://claude.ai/artifact/1Dksiut4AjHSBjdyM1ucGL. Senaste versionen är `1795003710-ffb8` (utkast 90). Hämta ändå alltid aktuell version med `get_artifact` innan du publicerar. Läsläget är `owner`, så `shared_live` ska utelämnas.
- **Version i spelet:** "utkast 92" står i `index.html` på två ställen: startskärmen (`utkast 92 · `) och HUD-chippet (`<span class="v">utkast 92</span>`). Nästa runda blir **utkast 93**.

## 2. Kom igång i en ny session (cirka 2 minuter)

1. Koppla repot med push-behörighet (`add_repo` owner `Jmai80`, repo `epa-gnesta`, access `push`), klona det till `/home/claude/epa-gnesta` och anropa `register_repo_root`.
2. Kör `bash /home/claude/epa-gnesta/verktyg/forbered.sh`. Skriptet:
   - installerar numpy, matplotlib och shapely;
   - kopierar testskripten till `/home/claude/epa/test`;
   - startar en webbserver för repots rot på port 8772.
   Testskripten går också att köra direkt från `verktyg/test/` i repot.
3. Kontrollera att allt fungerar:
   ```
   cd /home/claude/epa-gnesta && python3 -I verktyg/bygg_osm.py verktyg/data/gnesta.osm karta.js && node verktyg/test/fel.js 8772
   ```
   Det ska sluta med `skrev karta.js 2714 kB` och `inga fel`. En omgenerering utan ändringar ger en byte-identisk `karta.js`.

Jobba direkt i repot. Generatorn hittar `id_v2.json` och höjddata relativt sig själv. Gamla sökvägar som `/home/claude/osmtools`, `site2` och `distNN` behövs inte längre.

## 3. Rutin för varje runda (användaren förväntar sig den)

1. **Gör ändringarna:** `verktyg/bygg_osm.py` för kartdata och hus, `spel.js` för hur saker byggs och ritas, och vid behov `index.html`.
2. **Generera och felkolla:** kör generatorn (kommandot ovan) och `node verktyg/test/fel.js 8772`.
3. **Rendera och granska:** gör närbilder med `vyer3.js` (avsnitt 8), titta på dem själv med `Read` och rätta det som ser fel ut. Skicka aldrig bilder du inte har tittat på.
4. **Kolla minnet** med `minne.js` om rundan lade till mycket geometri eller många texturer.
5. **Räkna upp versionen:**
   ```
   sed -i 's/utkast 92 · /utkast 93 · /; s/<span class="v">utkast 92<\/span>/<span class="v">utkast 93<\/span>/' index.html
   ```
   Kontrollera med `grep -o "utkast 93" index.html \| wc -l` (ska ge 2). CSS-kommentaren "Hitta (utkast 48)" ska vara kvar som den är.
6. **Uppdatera den här filen:**
   - rubriken;
   - artefaktversionen och utkastnumret i avsnitt 1;
   - sed-raden ovan;
   - nästa lediga hus-ID;
   - en ny punkt överst i avsnitt 11 ("Vad som är gjort");
   - avsnitt 12 ("Öppet").
7. **Publicera artefakten:** först `get_artifact`, sedan `publish_files` i patch-läge (standard) med `slug`, `base_version` och bara de ändrade filerna (`as` + `path`, till exempel `index.html`, `spel.js`, `karta.js`), plus `label: "utkast N"`. Lägg sedan in den nya versionen i avsnitt 1 (`sed -i 's/GAMMAL/NY/' OVERLAMNING.md`).
8. **Committa och pusha till `main`:**
   - Författaren i de senaste commitarna är `Claude <noreply@anthropic.com>` (kolla med `git log -1 --format='%an <%ae>'`).
   - Avsluta commit-meddelandet med de attributionsrader som sessionen anger (Co-Authored-By och Claude-Session).
   - Pushen kan hänga. Kör `timeout 240 git push -q origin HEAD` och kontrollera sedan att `git ls-remote origin refs/heads/main` ger samma hash som `git rev-parse HEAD`.
9. **Svara på svenska.** Beskriv kort vad som ändrats, vad som är antaget och vad som är öppet, och skicka 2–4 renderingar med `SendUserFile`. Renderingar som tas före versionsbytet visar förra utkastnumret i hörnet. Det går bra, men nämn det i bildtexten.

## 4. Filer i repot

| Fil | Innehåll |
|---|---|
| `index.html` (~320 rader) | UI, HUD, startskärm, Hitta-panelen, ratt och pedaler för mobil, OG-taggar, versionstext |
| `spel.js` (~4000 rader) | Motorn: Three.js r187, terräng, vägar, hus, detaljer, bilar, ljud, kontroller, Hitta |
| `karta.js` (~2,1 MB) | Genererad data, `export const KARTA = {...}`: hus (1720), gator (615), ytor, korbar.rutter, terrang, detaljer, platser (33) |
| `three.core.js`, `three.module.js` | **Minifierade.** Byt aldrig mot ominifierade versioner (det hände en gång och fick backas). |
| `mera_bas.mp3` | Låten som Radio Frösjön spelar. Användaren har godkänt att den ligger i det publika repot. |
| ikoner, `manifest.webmanifest`, `delning.jpg` | Hemskärmsikon och förhandsbild vid delning (PWA/OG) |
| `verktyg/bygg_osm.py` (~3200 rader) | Generatorn: OSM → `karta.js`, inklusive alla manuella rättningar |
| `verktyg/las.py` | OSM-läsare och projektion. Origo 59.0482 N, 17.3117 E; x = öster, z = **söder**, i meter |
| `verktyg/id_v2.json` | Fasta hus-ID:n (osm-id eller eget oid → H###), 1723 poster |
| `verktyg/data/gnesta.osm` | Ihopslagen OSM-export (gjord med `sla_ihop.py`) |
| `verktyg/data/topo_hojd.json` | Höjdgrid från topografisk karta (gjord med `topo_dem.py`) |
| `verktyg/test/*.js` | Playwright-test (avsnitt 8) |
| `verktyg/forbered.sh` | Startskriptet ovan |
| `OVERLAMNING.md` | Den här filen |

## 5. Koordinater och rotationer (läs innan du placerar något)

- **x är öster och z är söder.** Större z ligger alltså längre söderut. "Norra sidan" av något har mindre z.
- **Hus-ID och punkter:** användaren klickar i spelet och skriver till exempel "H326 (Flerbostadshus)" eller "Punkt x=-389, z=171". Läs husets polygon ur `karta.js` (`KARTA.hus.find(h => h.id === 'H326')`).
- **`M4(x, y, z, ry, sx, sy, sz, rx, rz)`** i motorn använder Euler-ordningen YXZ.
  - Yaw `r`: lokal x pekar mot `(cos r, −sin r)` och lokal z mot `(sin r, cos r)`.
  - Positivt `rx` tippar lokal +z nedåt, och en cylinders topp (lokal +y) åt lokal +z.
- **Skyltar och plan som ska vända framsidan mot riktningen (dx, dz):** `rot = atan2(dx, dz)`.
- **Bänkar** (`bankar`) har ryggen på lokal +z. En bänk som ska vända sig mot (dx, dz) får `rot = atan2(−dx, −dz)`.
- **Bollplanens `rot`** är långaxelns riktning, `atan2(dx, dz)`.
- **`lokal(O, U)`** ger `W(u, v)` (punkt), `R(u0, u1, v0, v1)` (rekt) och `P(...)` (polygon). O är ett hörn, U går längs fasaden och V = (−U[1], U[0]).
  - Om polygonens hörn går medsols i x/z-planet (som OSM-husen här brukar göra), pekar V **in** i huset när U följer kanten. Negativt v är då utanför fasaden; balkonger ligger till exempel på v ≈ −0,7.
  - Kontrollera riktningen med en rendering om du är osäker.
- **Höjder:**
  - `fasadBoxar` har y i förhållande till husets golv g0, och lådan ritas med centrum på y + h/2.
  - g0 = (`sutterang` ? lägsta mark + 0,25 : min(högsta mark, lägsta mark + 4) + 0,25) + (`golvLyft` || 0).
  - Skulpturdelar har y i förhållande till marken vid skulpturens fotpunkt, plus `lyft`; centrum ligger på y + h/2.

## 6. Generatorn (`verktyg/bygg_osm.py`)

### 6.1 Karta över filen (ungefärliga radnummer)

| Rad | Innehåll |
|---|---|
| ~311 | Ytor från OSM (torg, parkering, plan, lekplats, bryggor) |
| ~377 | Rondellen vid Circle K (`RONDELL_C`, `RONDELL_R`) |
| ~425 | `RUTTER = [...]`, de körbara sträckorna i EPA-läget |
| ~532 | Byggnader: `add_building()`, och `lokal()` (~797) och `husdel()` (~806) |
| ~1051 | `ANDRINGAR = {...}`, äldre rättningar per hus |
| ~1775 | `class Lador`, fasadlådor i valfritt lokalt system |
| ~1864–2245 | Fotorundor: Platåvägen (48–49), Circle K (50), backen vid Ringvägen (53), Torggatan 17–25 (54), Torggatans norra sida (56), H326 (57) |
| ~2247 | `for h in hus: if h["id"] in ANDRINGAR: h.update(...)`. **Nya husrättningar läggs precis före den här raden.** |
| ~2304 | Höjder från topografisk karta och `hojdankare` |
| ~2827 | `PLATSER` (sökbara platser för Hitta) |
| ~2842 | `KARTA = {...}` med standardlistorna för `detaljer` |
| ~2982–3130 | Detaljer per runda: Circle K, plockepinnen, backen (53), H277:s höjdankare, Thuleparken (57). **Nya detaljblock läggs före `print("Platåvägen: häckar" ...)`.** |
| ~3133 | Kontroll: buskar, staket, bänkar, papperskorgar med mera flyttas automatiskt ut från **bilvägar** (inte gångvägar) |
| slutet | Skriver `karta.js` |

Hitta sektionerna med `grep -n "^# ----\|^# ====\|^# --- " verktyg/bygg_osm.py`, och en viss runda med till exempel `grep -n "utkast 57" verktyg/bygg_osm.py`.

### 6.2 Hus

- **Hus från OSM** skapas i `add_building()`. Klassen bestäms av building-taggen (`villa`, `bod`, `radhus`, `flerbostad`, `centrum` och så vidare).
- **`ANDRINGAR["H###"] = {...}`** skriver över attribut per hus-ID. Vanliga nycklar:
  - Form och tak: `typ`, `van` (våningar), `fh` (våningshöjd), `rekt`/`poly`, `tak` (`sadel`/`valm`/`platt`/`pulpet`), `taklutning`, `valmLutning` (utkast 85: stigning per meter för valmat tak, standard 0,5), `takfarg`, `takUtsprang`, `takfotFarg`, `takUndersida`, `gavelUtsprang` (standard 0,45), `kantFarg`/`kantHojd` (takkant på platta tak).
  - Fasad: `vagg`, `panel` (`True` eller `'ligg'`), `tegel` (`True`, `'gul'`, `'ren'` = rött utan målade fönster, `'brun'` = orangebrunt med fönster, `'beige'`, `'ljus'` = ljust tegel utan fönster som färgas av `vagg`, så att vilken tegelfärg som helst går att få), `tegelSidor`, `tegelSidorRen`, `utanFonster`, `karmFarg`, `band` (`[{y0, y1, farg}]`, y relativt g0, negativt = sockel), `lisener`.
  - Tegel nedtill och slät vägg ovanför (utkast 88): `tegelTill` (meter över g0) ihop med `tegel` ger tegel upp till den höjden och slät vägg i `ovreFarg` ovanför (även gavelspetsarna); med `panel: True` börjar panelränderna vid `tegelTill`. `hojd` sätter väggens höjd när den inte ska vara `van × fh` (behåll `fh` ≈ 2,75, annars sträcks teglet). Exempel: Dansutskolans gympasal H1738.
  - Mark och golv: `sutterang: True` lägger golvet efter lägsta marken. `golvLyft` (meter) höjer golvet; ihop med ett mörkt `band` ger det en synlig sockelvåning.
  - Tillbyggnader och detaljer: `volymer`, `fasadBoxar`, `stanger`, `balkonger`, `rundaTorn`, `ribbor`.
  - Skyltar: `skyltar` (`vid`, `mot`, `text`, `stil`, `hojd`, `hgt`, `bredd`, `bg`, `fg`, `ut`, `utanTak`, `kursiv`).
  - Text och märkning: `namn`, `alias`, `adress`, `not`, `sakerhet` (`osm`/`foto`).
- **`class Lador(O, U)`** lägger fasadlådor i ett lokalt system (u längs U, v längs V) och samlar dem i `.lista`, som blir `fasadBoxar`.
  - `box(u, v, y, b, h, d, farg, a=0, rx=0, form=None)`: lokal x längs vinkeln a i u→v-planet. `form` kan vara `'cyl'`, `'klot'`, `'gavel'` (trekantigt prisma med nocken längs d), `'kil'` (utkast 86: rätvinkligt prisma, hög vid lokal −x och noll vid +x, t.ex. gavelspetsen under ett pulpettak) eller `'bage'` (halv cylinder med plana sidan nedåt och axeln längs d).
  - `skiva(u, v, yc, bredd, langd, tjock, farg, fall, lut)`: lutande takskiva.
  - `pinne(u, v, y0, y1, diam, farg)`: stående cylinder.
  - `fonster(u, v, n, w, h, yb, karm, glas)`: fönster.
  - Exempel: `_balkong326` (utkast 57) lägger en Lador per fasadkant och staplar inglasade balkonger.
- **`husdel(oid, namn, rekt, poly, attr, txt)`** lägger till egna hus som inte finns i OSM. **Lägg alltid till det nya `oid` i `verktyg/id_v2.json`**, annars får huset ett ID som kan flytta sig. Senaste i `id_v2.json` är `w855554769_syd` = H1738 (Dansutskolans gympasal, utkast 87–88). Husdelarna från utkast 79–80 (H1729–H1731) är nu också inlagda. **Nästa lediga ID är H1739.** `husdel()` måste anropas före raden `# ID-ordning` (cirka rad 1050), annars får delen inget ID; fasadlådorna sätts senare via `_hus_id[oid]`. `_hus_id` mappar osm-id till hus, så att fasadlådor och skyltar kan sättas direkt på husdelar.
- **`BORTTAGNA`** listar rivna hus, till exempel H015 Godsmagasinet och H047 (förskolan Skogsbäcken, i dag multisportplan). **`GAMLA_NAMN`** (utkast 87) tar bort OSM-namn som inte längre gäller ur sökningen, till exempel Björkbacken.
- **`_torghus(hid, nummer)`** (utkast 54) är ett exempel på en funktion som bygger flera likadana hus.

### 6.3 Mark, ytor, vägar

- **Vägvisare (utkast 82):** `KARTA["detaljer"]["vagskyltar"].append({"x", "z", "rot", "typ": "vagvisare", "bredd", "platth", "y0", "plattor": [{"text", "bg", "fg", "pil": 1/-1/0}]})`. Pilformade tavlor över varandra på två stolpar; `pil` 1 pekar åt höger sett framifrån. Blå med vit text för fjärrmål, vit med svart text för lokala mål. Exempel vid H158.
- **Övergångsställe med blåvit randig stolpe:** `"randig": True` på en post i `overgangar`.
- **Trottoar som dubblerar en cykelbana:** lägg en polygon i `utanTrottoar` och samma polygon i `UTAN_TR_FLYTT` (vid H158), annars flyttar generatorn murar och häckar ut från den trottoar som inte längre ritas.
- **Parkeringsrutor och fasta bilar:** `KARTA["detaljer"]["parkeringslinjer"]` (`[x0, z0, x1, z1]`, vita linjer) och `fastaBilar` (`x`, `z`, `ang` = atan2(Fx, Fz), `typ` `sedan`/`kombi`/`skap`/`octavia`/`peugeot`, `lack`). Sätt `"ingaBilar": True` på `parkering`-ytan om bara fotots bilar ska stå där (exempel: parkeringen vid Dansutskolan, utkast 88).
- **Stenlagda gångområden (`torg`) ritas alltid överst** (materialet har polygonOffset), så en asfaltsyta ovanpå syns inte. Flytta i stället in `torg`-polygonens kant (exempel vid Dansutskolan i utkast 88: hörnen söder om skolan byts mot en kant längs fasaden).
- **Idrottsyta (utkast 87):** `ytor` med `typ` `idrott` är röd (multisportplanen vid Dansutskolan), 0,24 m över marken så att den ligger över `torg`.
- **Låga berghällar (utkast 87):** `stenblock` med `"platt": 0.35` blir låga och breda.
- **Björkar (utkast 87):** `storaTrad` med `"bjork": True` får vit stam med svarta fläckar och smal ljusgrön krona (cirka 950 hörn).
- **Fler vägmärken (utkast 87):** `vagskyltar` med `typ` `forbud` (`symbol` `motorfordon` eller `cykel`, `under` = rader på gul tilläggstavla) och `farthinder` (triangel, `grans` = hastighetsskylt under).
- **Gård lägre än vägen (utkast 85, Rörhuset):** en tomtnivå med släntkrönet vid vägkanten och släntfoten vid asfalten. Slänter smalare än 4 m behöver `_fin_ruta`; dela långa sneda slänter i bitar om cirka 27 m, eftersom rutan är axelparallell och en lång sned remsa annars ger en stor ruta.
- **Kantsten eller mur intill en körbana:** sätt `"fast": True` på `staket`-posten, annars flyttar generatorn den 0,35 m ut från vägkanten (exempel: granitkantstenen vid H328).
- **Buskar på avstånd:** `"lod": 0` på en `buskage`-post ger 60 hörn per buske i stället för 240, men ser kantiga ut på nära håll.
- **Glesare buskrad (utkast 90):** `"steg"` (meter mellan punkterna, standard 0,9) och `"per"` (buskar per punkt, standard 2) på en `buskage`-post. `steg` 1,7 och `per` 1 med `lod` 0 ger cirka 35 hörn per meter.
- **Tät lövdunge (utkast 90):** marktäckesklass 10 (`lc_polys[10]` i generatorn, ritas sist i `ORDER`) ger täta lövträd i motorns instansade skog (92 % chans per 7 m-ruta, 10 % gran) och mörkare gräs. Billigt eftersom träden är instanser. Exempel öster om Dansutvägens smala del.
- **Göra en gång- eller cykelväg körbar:** ändra posten i `gator` direkt efter att listan byggts (sök på `41685703`): `bil` True, `typ` `service` (inga lyktor eller vägräcken från motorn), `bredd` och `namn`. Snabbläget och Hitta använder den då; EPA-läget bara om den läggs in i `RUTTER`.
- **Häckar kostar:** `buskage` är två ikosaedrar à 240 hörn var 0,9 m, alltså cirka 530 hörn per meter. En klippt, rak häck görs billigare som `staket` med stil `kant` i grönt (`hojd` 1,4–1,5, `bredd` 0,9), cirka 25 hörn per meter.

- **Tomtnivåer (utkast 81): `KARTA["terrang"]["tomter"].append({"poly": släntfot, "yttre": släntkrön, "hojd": T})`.** Inom `poly` blir marken T. Mellan `poly` och `yttre` blir den en mjuk slänt (smoothstep) ut till den mark som fanns där innan, inklusive vägbänken. Tomterna läggs **efter** `bankKorr` och i tur och ordning, så en senare tomt målar över en tidigare.
  - Utan `yttre` används en fast släntbredd `slant` (standard 4 m). Med `"ramp": [x0, z0, h0, gx, gz]` blir höjden max(T, planet).
  - Lägg krönet (`yttre`) exakt på vägkanten där tomten möter en gata, så att slänten börjar vid kanten men aldrig går in under körbanan. Lägg krönet **inne i huset**, inte längs en fasad: en krönkant längs väggen drar marken intill väggen upp till krönhöjd.
  - En infart kan byggas som en del av slänten: lägg krönet längs vägkanten vid infartens mynning och släntfoten där planen börjar. Infarten blir då en mjuk ramp från gatan ner till planen.
  - Anropa `_fin_ruta(punkter)` (vid H668 i generatorn) med krönets punkter. Den lägger en ruta på 4 m-rutnätet i `KARTA["terrang"]["finRutor"]` där motorn bygger 1 m-nät i stället för 4 m.
  - Exempel: H668 (sök på `T68_TOE`). Mät före och efter med en profil som `/home/claude/skript/profil2.js` (finns bara i den sessionen; skriv en ny efter samma mönster som `hojd.js`).
- **`hojdankare.append([x, z, T, R, w])`** lägger en höjdankare: målhöjd T med gaussisk vikt (R ≈ 4–15). Används för att platta till tomter. Hus i sluttning visar annars vägg under sockeln.
- **`KARTA["ytor"]`** har typerna `torg`, `parkering` (med `ingaBilar` / `fyllnad`), `plan` (grön, 0,06 över mark), `lekplats` (sand, 0,07), `gras`, `grus`, `ljus` (ljus asfalt), `skolgard`, `brygga` och `fontan`. Ytor kan ha egen `hojd`.
  - Slumpade träd undviker alla ytor utom `lekplats`.
  - En yta som ligger under ett platt föremål kan sticka upp genom det. Ta bort ytan (som `plan` under bollplanen i utkast 57).
- **Gator:** `gator.append({...})` med `typ` (`path`, `footway`, `cycleway`, …), `yta` (`gravel` ger grus) och `bil: False`.
- **Körbara rutter** (EPA-läget kör bara på dem) finns i `RUTTER` → `KARTA["korbar"]["rutter"]`: Storgatan, Tingshusgatan, Nygatan–Skillingagatan, Infart vårdcentralen, Thulegatan–Torggatan, Granbackavägen, Torggatan väster, tre delar av Platåvägen och Vändplan Granbackavägen (en ring med `utanLyktor`).
  - Rutterna byggs av `ways` eller `kedja` (nodlistor, `_nod_kedja`), med `oppenSlut` vid behov.
  - Sidogator som inte är rutter får bommar (stumpar) i EPA-läget.
- **`PLATSER`** är sökbara platser: OSM-noder med adress eller namngiven verksamhet (till exempel "Thuleparken" vid (−358,5; 180,7)).

### 6.4 Detaljer (`KARTA["detaljer"]`)

- **Natur:** `storaTrad` (`x, z, h, r`), `buskage` (`pts`, `bredd`, `hojd`, `tujor`, `blommor`), `stenblock`, `berg`, `tradfritt` (polygoner där inga slumpade träd växer), `rabatter`.
- **Gatumöbler:**
  - `bankar` (`x, z, rot, farg`), `picknickbord` (`x, z, rot`), `papperskorgar` (`x, z`);
  - `flaggstanger` (`x, z, h, flagga`), `brevlador`, `krukvaxter`;
  - `staket` (stil `'rails'`, `'gardsgard'`, brädstaket som standard, `'kant'` från utkast 81: låg betongkant som följer marken, med `hojd` och `bredd`, och `'spjal'` från utkast 86: glest spjälstaket med spetsiga spjälor, ett band med genomskinlig textur, ett nät per färg), `stodmurar` (`gata, fran, till, sida, hojd`).
- **Skyltar:**
  - `vagskyltar` (`x, z, rot, typ`), där typ är `'P'`, `'hastighet'` (`grans`, `bak`), `'gangCykel'` eller `'forbudInfart'`;
  - `overgangar` (`osm`, `nara`, valfritt `trafikljus`, `refug`, `skyltar` `[{typ, sida, ds}]`), som ger ett övergångsställe med skyltar;
  - `reklamskyltar` (`typ: 'tavla'`/`'glass'`), `prisskyltar` (pylon med pristavla), `gatupratare`, `anslagspelare`, `skyltstall`, `fartskyltar` (hastighetsvisaren).
- **Park (utkast 57):**
  - `bollplaner` (`x, z, rot, L, B, staket, sarg`): konstgräs med linjer, brun sarg, nätstängsel och små mål med nät.
  - `stenskyltar` (`x, z, rot, text, b, h, d`): betongblock med gult namnfält.
- **`skulpturer`** (`namn, x, z, lyft, tradR, delar[]`), där delar är `{form: 'cyl'|'klot'|'gavel'|låda, x, y, z, b, h, d, rot, rx, farg}`. Används för plockepinnen, lekredskapen, bajamajan och pollarna.
  - Generatorns hjälpklass **`_Grupp(x, z, r)`** har metoderna `box(lx, y, lz, ...)`, `stang(p0, p1, diam, farg)` (cylinder eller fyrkantsrör mellan två lokala punkter), `planka(p0, p1, b, t, farg)`, `W(lx, lz)` och `ut(namn, tradR)`.
  - `tradR` (standard 9 m) är radien som hålls fri från slumpade träd.
- **Föremål:** `cykelstall`, `studsmattor`, `sandlador` (glasfiberlåda med lock), `atervinning`, `containrar`, `terrasser`, `serveringar`, `beachflaggor`, `uteplatser`, `dorrar`, `skorstenar`, `gangtunnlar`.
- **Bilar:** `parkeradeBilar` (`[x, z, vinkel, vikt]`), `fastaBilar` (egen modell och färg, märktext, `reg`) och `parkeringslinjer`.
- **Kontrollera placeringar:** kopiera `_vagkant(x, z)` från Thuleparken-blocket. Den ger avståndet till närmaste väg- eller gångvägskant (inklusive trottoar), och generatorn skriver ut det. Automatiken i slutet flyttar bara ut saker från bilvägar.

### 6.5 Fallgrop i Python

Lambdas som fångar loopvariabler binds sent. Fånga värden med standardargument (se `H93_W`).

## 7. Motorn (`spel.js`): sökord

- **Textur och skärm:**
  - `MOBIL` och `canvasTex(w, h, draw, srgb = true, repeat = true)`: texturtak (512 px och 0,26 Mpx på mobil). `repeat = false` ger klämda kanter.
  - `textTex` och `smaSkyltTex(sk, w, hgt)`: skyltar under 2 m ritas i 512 px och delar textur via `_skyltCache`.
  - `passaStorlek()`: canvasstorlek. Den körs varje bildruta och fixade svart halva i liggande läge på iPhone.
- **Hus:**
  - `buildHouses()` bygger väggar, tak, band och fasadBoxar.
  - `gavelGeo(b, h, d)` är det trekantiga prismat.
  - `tegelMB` väljer tegeltextur (`tegelRen`, `tegelBrun`, `tegelBeige` med flera).
  - `SPECIAL_ONLY` och `buildSpecials()` hanterar specialbyggnader (`vattentorn_gammalt`, `vattentorn_nytt`, `trappa`, `scen`, `station`, `bensintak`).
- **Detaljer:** detaljbyggarna ligger efter varandra runt rad 2150–2500. Sök på `DT.bankar`, `DT.bollplaner`, `DT.stenskyltar`, `DT.skulpturer`, `DT.prisskyltar`, `DT.vagskyltar`, `DT.overgangar`, `DT.sandlador` med flera. Små delar bakas ihop till en mesh (`parts.push({ g, m: M4(...), c: C(färg) })`). Texturerade plan blir egna meshar via `scene.add`.
- **Träd:** `buildTrees()` (cirka rad 3100) använder ett beläggningsgrid med `mark(x, z, r)` och `markPoly(poly, pad)`. **En ny detaljtyp som inte ska ha träd i sig måste läggas till där.**
- **Bilar:** `bilMallar()` har biltyperna `sedan`, `kombi`, `skap`, `octavia` och `peugeot`. Bilarna ritas som InstancedMesh (`bilInst`), högst `ANTAL_BILAR = 150` slumpade och viktade mot närhet till rutterna. Därefter ritas `fastaBilar` med dekaler.
- **Ljud:** `initAudio()` och `setRadio()`. Motorljudet är syntes. Radion spelar `mera_bas.mp3` via MediaElementSource → `rg` → lågpass 14 kHz. Syntradion (`playStep`) är reserv om filen inte laddas.
- **Hitta:** `byggVagnat`, `natDijkstra`, `natRutt`, `byggSokindex`, `hittaSok`, `ritaRutt`, `updateHitta`, med tangenten F. Se utkast 48 i avsnitt 11.
- **Vägvisare och randig stolpe (utkast 82):** `vs.typ === 'vagvisare'` i `vagskyltar`-slingan, `o.randig` i `overgangar`.
- **Tomtnivåer (utkast 81):** `TOMTER`, `tomtKorr` (anropas i `H()` efter `bankKorr`), `polyKant`. 1 m-näten byggs i `boot()` från `T.finRutor`, och `buildTerrain` sänker 4 m-nätets hörn inuti dem (`inner` är nu en lista med rektanglar).
- **Avgasrök:** `buildRok`/`updateRok`.
- **Väder (utkast 58):** sök på `// Väder (utkast 58)`.
  - `VADER` är tabellen med åtta väder (`klart`, `halvklart`, `mulet`, `regn`, `skyfall`, `dimma`, `sno`, `snostorm`). Varje väder har himmelsfärger (råa värden till himlens shader), molntäcke, dis, ljusstyrkor, nederbörd, vind och listan `till` med vilka väder som kan följa.
  - `sattVader(typ, direkt)`, `nastaVader()` (knappen Väder och tangenten V), `buildVader()`, `updateVader(dt)`, `initVaderLjud()`/`updateVaderLjud()` och `aska()`.
  - `vaderShader` läggs på alla `MeshStandardMaterial` via prototypen (`uSno`, `uVat`). Material med egen `onBeforeCompile` måste anropa `vaderShader(sh)` själva. `material.userData.snoK` styr hur mycket snö som fastnar (asfalt 0,6; vatten 0).
  - Nederbörden är instansierade fyrkanter i en låda som följer kameran (`NEDERBORD_VS`/`NEDERBORD_FS`). Strålkastarljuset på dropparna räknas i shadern (`lampa()`), inte av spotlighten.
  - Strålkastarna är en `SpotLight` utan skuggor (lyser därför genom väggar) och två additiva ljuskäglor på bilens `body`.
  - I testläget (`?test`) står vädret still på `klart` tills man anropar `__epa.sattVader(typ, true)` eller sätter `__epa.vader.auto = true`.
- **Hastighetsvisaren:** `buildFartskyltar`/`updateFartskyltar`.
- **Testkroken `window.__epa`** öppnas med `index.html?test` och har bland annat `camAt`, `testStep`, `H` (markhöjd), `world`, `teleport`, `car` (riktningen heter `h`), `audio`, `setRadio`, `hitta`, `hittaSok`, `valjMal`, `natRutt` och `setSnabb`.

## 8. Test och renderingar (port 8772 som standard)

Kör från `verktyg/test/` i repot eller från `/home/claude/epa/test`.

- `node fel.js 8772` laddar spelet i 40 s och skriver ut konsolfel, annars `inga fel`.
- `UT=/tmp/epa-bilder node vyer3.js PREFIX '[["namn",[kx,kh,kz],[mx,mh,mz]], ...]'` ger närbilder från kamera mot mål. Höjderna anges över marken. Bilderna hamnar i `/tmp/epa-bilder/PREFIX_namn.png`; titta på dem med `Read`.
  - Om solen står bakom motivet blir det motljus (`SOL = (-0.58, 0.46, 0.67)`).
  - Kameran kan hamna inuti ett träd, så flytta den då.
  - Exempel från utkast 57: `[["entre",[-408,1.7,156],[-382,2,170]],["hus",[-400,1.7,138],[-362,6,118]],["ovan",[-420,45,120],[-372,0,170]]]`.
- `ENHET="iPhone 13 landscape" node minne.js 8772` mäter hörn, heap och texturer som på iPhone.
  - Efter utkast 62: **2,63 M hörn, 1605 meshar, geometri 74 MB (109 före packningen), heap 150–200 MB (topp 185–240), texturernas ritytor tömda.** Heapen varierar mycket mellan körningar.
  - `ENHET=... node minne_detalj.js` visar de största meshen (byte per hörn), geometriminnet totalt och texturerna efter storlek.
  - Kraschen förr kom vid 7 M hörn och 148 Mpx.
  - Varna användaren i förväg om något riskerar att dra mycket minne.
- `node hojd.js '[["namn",x,z],...]'` ger markhöjden i spelet. Thuleparken är plan, 14,15 m.
- `ENHET=... PRE=... node mobil.js` testar mobil-UI, ratt och pedaler.
- `node hitta_test.js` och `node hitta_mobil.js` testar sökning, rutter i EPA- och snabbläget, framme-skylten och sökrutan på dator och iPhone.
- `node vader_test.js PREFIX '[["namn","regn",0],["namn","sno",[kx,kh,kz],[mx,mh,mz]]]'` ger bilder i ett visst väder (kameraläge 0–2 eller fri kamera; `BIL='x,z,h'` flyttar bilen). `node vader_auto.js` kontrollerar växlingen, blixten och V-tangenten.
- `node adress_test.js '["Torggatan 11", ...]'` söker på adresser i Hitta och skriver ut träffarna (bild i `adress_sok.png`).
- `node bom_test.js` kör på Torggatan och Platåvägen (utkast 55). `node ck_rutt.js` kör vid Circle K och rondellen.
- `node autopilot3.js <ruttindex> <sekunder>` kör en rutt automatiskt.
- `node radio.js 8772`, `fart_test.js`, `rok_test.js`, `fordelning.js` och `ogbild.js` (förhandsbilden) används sällan.

## 9. Hur användaren jobbar och vad hen vill

- Skriver på svenska och skickar foton med beskrivningar. **Svara alltid på svenska.**
- Pekar ut hus med ID från spelets husfakta ("H1580 (Radhus)") och punkter ("Punkt x=-30, z=70"; ett klick på marken visar koordinaten).
- Vill ha noggranna detaljer och accepterar extra geometri för påskägg. Säg till innan minnet kan bli ett problem (iPhone har kraschat förut).
- **Ändra bara det som efterfrågas. Fråga om något är tvetydigt och dyrt att göra om.** Förbättringar som ingen bett om kan erbjudas i en mening (till exempel mansardtak på H347), men görs inte.
- **Beskriv exakt vad som är byggt.** När jag kallade en sluten form för pinnar svarade användaren "lögn". Säg hellre vad som är antaget eller påhittat (som lekredskapens placering i Thuleparken).
- **Konstverk återskapas inte**, inte heller rondellskulpturen. Användaren gick med på en egen design (jätteplockepinnen, utkast 52) men var mycket missnöjd med de tidigare försöken ("bottenbetyg"). Gör inte om den till att likna originalet. Byggnader, butiksfasader och skyltnamn går bra, men inga loggor.
- Bildsökningsverktyget visar bilder för användaren men inte för Claude. Bygg inte på det; be om ett foto. (Jag visade av misstag gamla vattentornet när det nya efterfrågades.)
- Användarens e-postadress är privat. Den används bara för att identifiera användaren och skickas aldrig till någon tjänst.

## 10. Läget i Thuleparken (senaste rundan, så att nästa runda kan bygga vidare)

- **Bollplanen** har centrum (−384,55; 176,95), `rot` −0,097, 37,0 × 20,9 m (OSM-planen minus 0,3 m), sarg 1,0 m och staket 4,0 m.
- **Gångvägar runt parken:**
  - G196 längs norra sidan av planen och vidare österut;
  - G446 mellan Thulegatan och planen;
  - G604 söder om planen;
  - G249 i nord–sydlig riktning öster om lekplatsen.
- **Thulegatan** är G043 (OSM-väg 41556702). Övergångsstället ligger vid (−403,2; 158).
- **Entrén:**
  - stenskylten "Thuleparken" vid (−400,5; 163,7);
  - bajamajan vid (−392,4; 151,2);
  - pollarna vid x ≈ −399,6, z 157,6–159,8;
  - P-skylten vid (−399,1; 154,7), med framsidan mot väster.
- **Lekplatsen:**
  - gungorna vid (−362,5; 178);
  - lektornet vid (−360,5; 191), med fjädergungor och sandlåda bredvid;
  - fågelbogungan vid (−333,5; 186).
- **Träd:** `tradfritt` har två polygoner, en för gräsmattan mellan H326 och G196 och en för lekytan öster om planen. Fem `storaTrad` står runt dem.
- **H326** har polygonen `H326_POLY` i generatorn. Balkonger sitter på kanterna 1, 3, 4 och 6 (södra och västra sidorna), med 2, 2, 1 och 3 staplar på fyra våningar.

## 11. Vad som är gjort (utdrag, nyast först)

- **Utkast 90: Dansutvägens smala del längs Dansutskolan görs körbar** (Street View-foto juli 2024 från södra änden mot multisportplanen). Sök på `utkast 90`, `41685703` och `_rSV`.
  - **Vägen:** OSM-vägen 41685703 (en privat cykelväg i OSM) är nu en körbar väg, Dansutvägen, 3,6 m bred i asfalt, från Dansutvägen i söder till Tangovägen i norr. Provkörd i snabbläget hela vägen. Den ligger plant med gården (41,6) fram till planens norra ände och följer sedan marken ner mot Tangovägen. Förbudsskyltarna från utkast 87 står kvar som i verkligheten.
  - **Längs vägen:** en rad grå betongblock längs östra kanten till planens norra ände, kantsten mot gården, två glesa rader buskar och en tät lövdunge (ny marktäckesklass) som döljer husen i öster, fyra låga vita gångvägslyktor, en liten målbur och ett betongrör vid planens sydöstra hörn.
  - **Gården:** OSM:s stenlagda gångområde runt skolan är nu asfalt (fotot visar asfalt). Fyra björkar från utkast 87 (vid (5, 1), (6,8, −2), (−2, −5,5), (−4,5, −8,5) i ram S) och två låga berghällar vid (4,6, 2,6) och (6,6, 0,6) är borttagna, eftersom fotot visar öppen asfalt där.
  - **Minne:** +11 700 hörn (betongblocken 4 400, buskarna 3 500, lyktorna 900).

- **Utkast 89: Hälsohuset vid Östra Storgatan 57 (H870) och grannarna** (ett Street View-foto juli 2024 från Östra Storgatan; användaren är "ganska säker" på att det är H870). Sök på `utkast 89`, `_l70`, `E_W` och `_rEV`.
  - **H870 Hälsohuset** (massage och fysioterapi, adress Östra Storgatan 57, typ affärshus): tvåvåningshus (OSM sa tre våningar) i beige stående träpanel med röda knutar, fönsterfoder, mellanband, vindskivor och stuprör och grå betongsockel. Gaveln mot gatan har vita tvåluftsfönster, en balkongdörr, en röd entrédörr med två glasrutor och liten svart skylt, en balkong med vita spjälor och röd ledstång på två röda stolpar, en avsats med rött räcke och trappor åt båda sidor, och en mörk skylt med "Hälsohuset" i grönt (stil `tvarad`). Liten mörkröd skorsten vid nocken. Mörkt tak, långsidornas och baksidans fönster är antagna. Golvet ligger 0,6 m över marken framför (`golvLyft` 0,35).
  - **Runt huset:** brunt spjälstaket längs gatan från infarten i norr till industrigården i söder (slutet antaget), svart dubbelgrind med betongplatta och asfaltgång in till trappan, grått elskåp, lägre spjälstaket mellan framsidan och industrigården, buskage och en mörkblå bil norr om huset, ett lövträd vid staketets norra ände.
  - **Grannarna:** H916 är en låg vit byggnad med rostrött plåttak (nocken längs gatan, `rekt` vänd för det), två fönster och en gul del på västra sidan, asfalterad gård med vita och grå containrar, en blå container och en silvergrå kombi. H965 är ett gult tvåvåningshus i liggande panel med vita fönster och grått tak. H861 är vit med platt tak. H798 är gult tegel med ett obrutet fönsterband överst, låga fönster, vit dörr, vit tavla och rödbrun takkant (västra och norra sidan antagna); en vit skåpbil står på parkeringen. En fabriksskorsten (16 m) står mellan H798 och H794; riktningen är tagen från fotot, avståndet är uppskattat.
  - **Dansutskolan:** Fågeldansens platta sänkt till 4 m under parkeringen (användaren uppskattar 3–5 m).
  - **Minne:** +16 600 hörn (H870 4 200 i fasadlådor, H798 4 700, lövträdet 2 900, staketen och containrarna resten).

- **Utkast 88: Dansutskolans södra sida, gympasalen, parkeringen och marken** (tre Street View-foton juli 2024: infarten från Dansutvägen, infarten till parkeringen och från parkeringen mot gympasalen). Sök på `utkast 88`, `_l38`, `_PL88` och `_pl88`.
  - **Marken:** användaren: marken vid skolan är jämn och slänten börjar bakom parkeringen; vid x 7, z 1038 var marken ojämn (kröket i utkast 87:s platta). Den lutande plattan är borta. Skolan, gympasalen, gården i norr, parkeringen, infarten och korsningen ligger nu plant på 41,6 (en tomt med slänt ut till kartans mark: bakom parkeringen, mot villorna i öster och mot väster). Planen och H1374 ligger också på 41,6. Dansutvägen faller 10 cm per meter österut från infarten till Sambavägen (egen tomt med `ramp`). Fågeldansen (H1451) står på en egen platta på 38,3, eftersom den syns bakom parkeringen på fotona (kartans 33,6 skulle gömma den bakom släntkrönet).
  - **Gympasalen (H1738):** hall 12,5 × 28,3 m (OSM-konturen är bara 8,9 m bred; fotot visar en bredare gavel, så salen går 3,6 m in i huvudbyggnadens kontur). Gult tegel till 2,95 m, ljusgul stående panel upp till takfoten på 6,6 m (ny motorfunktion `tegelTill`/`ovreFarg`), lågt mörkt sadeltak, blågrå hörnlister och vindskivor. Målningen på östra gaveln: blå vågor, gräsremsa med sju blommor, solros, röd fjäril, träd med gröna blad och en lampa i gavelspetsen. Framför gavelns norra del en låg tegeldel med gul dörr. Södra sidans höga fönster och västra gaveln är antagna.
  - **H049, södra sidan:** en högre del längst i öster (tegel till 2,35 m, gul panel upp till takfoten 3,45 m, GF-skylt och en blå skylt), mörkt skärmtak på svarta stolpar över två vita dörrar, rullburar, barncykel och grått sopkärl. Röd entréportal med svart skylt "Entré" och glasdörrar. Fönsterband med blå karmar och ljus list ovanför, djupt takutsprång med blå vattbräda och svarta stolpar. Västligast en del med röda karmar, rött tegel nederst och en mörk dörr, picknickbord framför. Fyra svarta ventilationshuvar på taket. Taket över den högre delen har inget utsprång. Rättat från utkast 87: panelen under gavelfönstren stod på tvären.
  - **Parkeringen:** asfalt mellan skolan och slingan och inne i slingan, vita rutor i två rader rygg mot rygg och en rad längs södra kanten, ett kryss på asfalten, fem höga gatlyktor, röd Volvo-sedan och vit skåpbil rygg mot rygg (som på fotot) och en vit bil. Vid infarten en beige nätstation med mörka galler och dörr, stenblock, blå kärl och två björkar (flyttade från parkeringen, där fotot inte visar några träd), blå skylt för gång- och cykelbana. Skolgårdens stenlagda yta (OSM) är indragen till fasaden, och framför entrébyggnaden H1737 är det gräs som på fotot.
  - **Minne:** +5 400 hörn totalt (H049 har nu 5 400 hörn i fasadlådor, gympasalen 2 800; den mindre stenytan sparar en del), +7 meshar, +3 texturer.

- **Utkast 87: Dansutskolan** (tre Street View-foton juli 2024 från Dansutvägen: östra gaveln, norra långsidan med gården och multisportplanen). Sök på `utkast 87`, `S_W` och `_l49`.
  - **H049 (huvudbyggnaden):** namnet Björkbacken är borttaget (även ur sökningen), huset heter Dansutskolan och har adressen Dansutvägen 30 (flyttad från den rivna förskolan). Envåningsbyggnad i ockragult tegel med ett stort, lågt, osymmetriskt sadeltak: nocken ligger 9,3 m från norra långsidan, som på fotot av gaveln. Taket och gavelspetsarna (kilar) är fasadlådor; huset har platt tak under. Gavelspetsarna och ett band överst på norra långsidan har ljusgul stående panel. Mot gården finns ett fönsterband med svarta karmar under ett mörkt skärmtak, entréer med röda karmar och DANSUTSKOLAN vid hörnet. Östra gaveln har en glasad entré och en mörk skylt med DANSUTSKOLAN. Entrébyggnaden H1737 i gul panel framför gaveln har fågeln och handen från fotot. Flygeln åt söder (H1738), södra sidan och västra gaveln är antagna.
  - **H1374:** lång envåningsbyggnad i gult tegel med lågt mörkt sadeltak och röda karmar (fönster och dörrar antagna). **H1385 och H1346:** låga förråd i gul panel med mörkt tak och vita knutar; H1385 har en blå dörr. **H1451:** heter Fågeldansen (förskola), utseendet är oförändrat.
  - **Multisportplanen (H047 riven):** röd yta (ny `idrott`) med vita linjer, sarg av grå brädor med galvade stolpar och överliggare, gallerportar mitt på långsidorna, gallermål och basketkorgar på kortsidorna.
  - **Gården:** tio björkar (ny trädsort), låga berghällar, tre picknickbord, anslagstavla, flaggstång, gungor och sopkärl. Vid infarten: övergångsställe, varning för farthinder med 10, förbud mot motordrivna fordon (gäller ej behörig trafik) och mot cykel 8–18 (nya vägmärken), och en gatlykta.
  - **Marken:** kartans rutnät lutar fyra meter över huset, men fotona visar en nästan plan skolgård. Huset står därför på en svagt lutande platta (41,3 vid norra långsidan, 4,5 cm per meter mot söder), H1374 och planen på var sin platta. Mot Dansutvägen blir det en slänt.
  - **Minne:** +29 600 hörn för sju husdelar, planen, gården och tio björkar (björkarna står för 9 500).

- **Utkast 86: Nygatan 16 (H1518) och H1526 vid Nygatans södra del** (två Street View-foton juli 2024 från Nygatan). Sök på `utkast 86`, `N18_` och `N26_`.
  - **Nygatan 16:** OSM-konturen delad i tre: främre delen mot gatan (H1518) är ett envåningshus i vitt tegel med ett 1,37 m högt band av svart liggande panel mot gatan och lågt pulpettak som faller bakåt. Gavlarna har svarta kilformade spetsar (ny form `kil`). Förstukvisten har sadeltak på bruna stolpar och bruna spjälräcken, vit dörr och husnumret 16. Där finns tre små fönster, ett stort vardagsrumsfönster med mörka fönsterbleck, två ventiler och en mörk skorsten. Bakre delen (H1734) är lägre med platt tak. Garaget (H1735) står 6 m indraget, klätt i mörk panel med vit port, litet fönster, två lampor och en liten röd skylt. Adressen Nygatan 16 är satt efter husnumret vid dörren.
  - **Tomten vid Nygatan 16:** planad till 30,55 (kartan lutar en meter upp mot baksidan). Bruna spjälstaket (ny stil `spjal`) mot gatan och uppfarten, betonggång till förstukvisten, galvad kärra, två sopkärl, moped, blå presenning, asfalterad uppfart med en bronsfärgad och en vit bil, grönt nätstängsel och grannens rödbladiga berberishäck (en låg röd `kant`).
  - **H1526:** tvåvåningshus i gult tegel (H1526, 10,2 × 18,3 m) med rött tegeltak (35 grader), svarta solpaneler på västra takfallet, en hög svart skorsten med huv och en mindre, taklucka, vita vindskivor och parabol. Entrén med glastak och trappa ligger i vinkeln mot tillbyggnaden; framför fasaden finns ett trädäck. Tillbyggnaden (H1736) har två våningar och platt tak med vit takkant: grå puts med vita glasdörrar och laddbox nere, ljusgrå stående panel med fönster och markis uppe. Tomten lutar upp mot söder; marken planas till ett lutande plan (12 cm per meter), så sockeln är en halv meter vid infarten och källaren syns mot norr (OSM har tre våningar). Gavlarnas och östra sidans fönster är antagna.
  - **Infarten vid H1526:** grusad infart med en svart elbil och en mörk halvkombi, betongkant mot gräset, låg betongmur med buskhäck mot gatan, stora buskar söder om infarten, elskåp och grön brevlåda, gatlykta och ett brunt plank. Generatorn flyttar häcken och planket upp till 1,4 m från Nygatan (de ligger nära körbanan).
  - **Motorn:** fasadlådformen `kil` och staketstilen `spjal`.
  - **Minne:** +22 500 hörn för fem husdelar, två tomter med 7 600 hörn buskar, fordon och staket.

- **Utkast 85: Rörhuset (H636 och H1733) vid Marielundsgatan** (Street View-foto juli 2024 från vägen norr om hallen nära Marielundsgatan, taget bakifrån; användaren: företaget heter Rörhuset, husvagnsparkeringen ligger på asfalten mot Marielundsgatan, skylten på taket ska synas från Västra Storgatan). Sök på `utkast 85`, `M36_` och `_husvagn36`.
  - **Hallen:** OSM-konturen är två rektanglar. Västra delen (H636, 30,4 × 10,55 m) är låg vit profilplåt med takfot på 3,0 m och lågt valmat tak (`valmLutning` 0,35). Gavelns överkant är vågrät på fotot och taket syns både över norra långsidan och västra gaveln, därför valmat. Solpaneler ligger på norra takfallet, en olivgrön list under takfoten och en betongsockel. På västra gaveln sitter en landskapsaffisch, en rund blå logga och en hög mörk affisch; på norra långsidan en blå oval logga med text, en brun skylt, en vägglampa och ett elskåp. Östra delen är en egen husdel (H1733, 36,2 × 17,75 m, 7,2 m hög) med platt tak, mörk takkant och en dörr med skärmtak mot vägen. Södra sidan syns inte; porten och entrén där är antagna.
  - **Takskylten:** RÖRHUSET i vitt på blått, 14 × 2,6 m, på tre stålstolpar på östra delens tak, vänd mot söder. Den syns från Västra Storgatan genom luckan mellan husen öster om H618 (u 38–83) och österut genom luckan väster om H1466. Ett `tradfritt`-område håller siktlinjen fri. Färgerna är antagna (loggan på väggen är blå).
  - **Gården:** asfalt runt hallen (fyra rektanglar), sänkt till 19,90 under vägen (20,25–20,60) med en slänt mot vägen som på fotot. Husvagnsparkeringen ligger i väster med två husvagnar (Hobby), två husbilar (Chausson och Dethleffs med cykelhållare) med bakänden mot vägen, och en äldre husvagn med turkos fönsterrand längre bort. Där finns också en vit skylt (baksidan) vid vägkanten, tre gårdslampor och ett stolpstängsel längs den lilla vägen norr om. Infarten från Marielundsgatan är antagen.
  - **Motorn:** `valmLutning` för valmade tak.
  - **Minne:** +17 700 hörn. Byggnaden, fordonen och stängslet står för 13 600, finrutorna för 2 900 och asfalten för 1 200; resten är slumpträd som flyttats.

- **Utkast 84: H333, H312, H286 och H328 vid Västra Storgatans västra del** (Street View-foto från parkeringsinfarten G572; användaren: de tre husen ser ut som på bilden, H328 är ett förråd/soprum i en våning i samma färger). Sök på `utkast 84`, `_lamell38` och `R38_`.
  - **Lamellhusen (H333, H312, H286):** två våningar i ljusgul stående panel med våningsband, mörkbrunt tegeltak (lutning 0,5) med snörasskydd och ventilationsrör, gröngrå vindskivor, karmar och stuprör, grå sockel. Entrésidan har ett gemensamt skärmtak av tegel på stolpar, fyra vita dörrar (två med glasrutor) och trappsteg; lägen uppmätta på H333. H286 har parabolen på taket. Byggs av `_lamell38` från rekt; entrésidan är v=0. Tidigare: H333 tre våningar med platt tak, H312 villa med valmat tak, H286 brunt tegelhus.
  - **H328:** `typ` bod, en våning, samma färger, gaveln mot väster med numret 38 och ett ventilationsgaller, mörkgrön dörr i södra långsidans östra ände. Tidigare rött tvåvåningshus. Adressen är inte satt (38 kan vara gatunumret; fråga).
  - **Gatan och gården:** asfalterad trottoar med granitkantsten på Västra Storgatans norra sida (finns inte i OSM), stor buskmassa med rosa vresrosor mellan trottoaren, infarten och H328, en silverfärgad Škoda Octavia kombi och en vit kombi med takbox vid buskarna, flaggstång och trädgårdslykta framför H333, stort lövträd bakom H333.
  - **Motorn:** `buskage` har fått `lod` (0 = grövre buskar). **Generatorn:** `staket` med `"fast": True` flyttas inte ut från körbanor.
  - Minne: +46 400 hörn (fyra hus och gården), 18 meshar, 2 texturer.

- **Utkast 83: H214 vid Mariefredsvägen** (Street View-foto från Mariefredsvägen; användaren: vitt trähus där ena halvan har sadeltak, tomten omgiven av höga täta buskar). Sök på `utkast 83`, `D14_` och `_l14`.
  - **Huset:** OSM-konturen är två överlappande rektanglar. Den norra (15,1 × 10,1 m) är huvudkroppen med brant sadeltak (lutning 1,0) och gavlar mot öster och väster, en och en halv våning, entrédörr med vit trappa mot infartens slut. Den södra (14,7 × 8,8 m) är en egen husdel, H1732 (`w660614443_syd`), i en våning med platt tak, och ett litet fönster med brun karm mot öster (det enda som syns på fotot). Vit stående panel, grå sockel. Tidigare var H214 ett brunt tegelhus i tre våningar med platt tak.
  - **Tomten:** infarten G574 är nu grus (`yta` gravel), med en hög klippt häck och en låg träkant på norra sidan, sopkärl, en vit pollare vid infartens slut och en svart brevlåda på trästolpe. Grusplan framför den låga delen med en mörkblå bil, gräsmatta med två brunnslock mot cykelbanan, buskar mot gräsmattan, fem lövträd och hög häck (grönt block) runt resten av tomten.
  - **Antaget:** nästan allt utom husets form: fönster, takfärg, entrén, häcken på de sidor som inte syns. **Inte byggt:** grässträngen mitt i infartens mynning.
  - `id_v2.json`: lade in H1729–H1732, så att husdelarnas ID inte flyttar sig.
  - Minne: +30 900 hörn, varav cirka 14 500 för fem träd och 5 000 för buskarna.

- **Utkast 82: H158, H181 och H208 vid Västra Storgatan, mitt emot Mariefredsvägens början** (Street View-foto från Mariefredsvägen, juli 2024). Sök på `utkast 82` och `M58_`.
  - **H158:** enplanshus i ljusgul liggande panel (`panel: 'ligg'`), tre gröngrå tvåluftsfönster mot gatan (lägen uppmätta), gröngrå knutar, mörkbrunt tegeltak (sadeltak, lutning 0,62) med vita vindskivor, tegelskorsten med svart huv, vägglampa vid västra hörnet. Konturen är nu bara huvudkroppen (11,3 × 7,9 m); OSM-delen i öster är ett lågt skärmtak på tre stolpar. Tidigare var huset vitt med platt tak.
  - **H181 (bod):** ljusgul med rött tegeltak, lägre väggar. Tidigare röd.
  - **H208:** två våningar (`fh` 2,1, så att övervåningens låga fönster hamnar under takfoten) i röd stående panel, breda vita knutar, sexrutade fönster nere och låga fönster uppe, vindsfönster i östra gaveln, grått plåttak (lutning 0,8), tegelskorsten nära östra gaveln, och en liten dörr med skärmtak och vitt räcke i gavelns södra del (gissad). Tidigare vitt och en våning.
  - **Marken:** terrass (tomtnivå med ramp som följer gatans fall österut) 0,6–1,05 m över trottoaren, låg betongmur (stil `kant`, 0,55 m) i trottoarens bakkant, trappa med vit grind och sopkärl väster om H158, buskar framför H158 och klippt häck framför H181 och H208, stort äppelträd mellan trappan och boden, asfaltyta med låg mur och grått elskåp öster om H158 (där den röda containern står).
  - **Gatan:** vägvisaren KATRINEHOLM →, SÖDERTÄLJE →, ← CENTRUM framför H158 (ny skylttyp), en liten gul skylt bredvid, övergångsställe över Västra Storgatan vid boden med blåvit randig stolpe (nytt alternativ). Västra Storgatans södra trottoar (G012) är borttagen öster om korsningen, där den låg ovanpå cykelbanan.
  - **Antaget:** baksidornas och gavlarnas fönster, H158:s djup, takens lutning, terrassens exakta höjd, H208:s veranda. **Inte gjort:** flaggstången och antennmasten bakom, den grå stolpen vid boden, gatlyktornas exakta lägen (motorn placerar dem).
  - Minne: +28 600 hörn, 14 meshar, 1 textur (avsnitt 0.3).

- **Utkast 81: H668 (Duheric) ombyggt efter två nya foton, och tomtnivåer i motorn.** Fotona: ett från infarten vid Backgatan (Street View) och ett ca 7 m från pizzerians entré. Sök på `utkast 81` och `T68_TOE`.
  - **Motorn:** tomtnivåer (avsnitt 6.3), 1 m-nät (`finRutor`) och staketstilen `kant`.
  - **Huset hade fel antal våningar.** Det är **två** gula våningar över sockelvåningen, inte tre, och **tre** balkongstaplar (3,6 m breda, på båda våningarna), inte fyra. Butiken ligger i **nordvästra änden** närmast Backgatan, inte mitt på fasaden. Alla lägen längs fasaden är uppmätta i fotot (kameran löstes ur husets hörn och gatans flyktpunkt; se `/home/claude/skript/kamera.py` i den sessionen).
  - Butiken: två skyltfönster med vitt galler, smal brun glasdörr, gul-vit randig markis (motorns `markiser`) under en brun list, ljuslådan PIZZERIA (vit med röda band och grön text), en liten DUHERIC-lapp innanför glaset, röd papperskorg och grå låda. Den stora röda DUHERIC-skylten från utkast 75 fanns inte på fotot och är borta. Ljus puts på butiksdelen och gaveln, mörkgrå betongsockel med källarfönster på resten. Vit dörr mitt på fasaden, stuprör, dörr med lampa i gaveln, tre skorstenar och tv-antenn på de uppmätta lägena.
  - Tomten: grusplanen ligger på 30,75, alltså 1,45 m under Backgatan vid gaveln (32,20). Infarten går ner från Backgatan 17–24 m söder om gaveln, där gatan ligger på 31,7–31,9. Mellan gatan och infarten finns en gräskil med 30-skylten, som blir en slänt mot huset med ett räcke uppe vid gatan och en låg betongkant vid foten. Kantsten mot parkeringen, betongplatta med runt bord framför vita dörren, gräsmattan på naturlig höjd (cirka 32,0–32,2) så att 1,0–1,2 m betongsockel syns, ett ungt träd och ett litet fotbollsmål på gräsmattan, en hopfälld parasoll vid södra hörnet och en grå Kia (`fastaBilar`, utan registreringsnummer) vid gaveln.
  - Borttaget: de cirka 100 höjdankarna som gjorde tomten till en grop, det gamla gruset längs hela långsidan, trädet mellan gaveln och Backgatan och tre parkerade bilar på det som nu är gräsmatta.
  - **Antaget:** nordostsidans fönster, kamerans exakta läge (OSM-lägena för huset, Backgatan och H1500 stämmer inte helt med varandra), gräskilens och kantstenens exakta sträckning, fotbollsmålets och trädets lägen (bara riktningen går att mäta), och att gräsmattan är naturlig mark. **Inte gjort:** motorvärmarstolparna, staketet längs vägen bortom gräsmattan, räcket vid södra hörnet, brunnslocken i Backgatan och mönstret i markisens delning.
  - Minne: +9 200 hörn och 5 meshar (avsnitt 0.3).
  - Adresser (efter användaren): H1498 = Backgatan 16, H1482 = Backgatan 14 (nytt, i `EXTRA_ADRESS`), båda med den gemensamma infarten G594. H668 hade felaktigt Backgatan 16; adressen är borttagen. **Lägg adresser till hus utan egna ändringar i `EXTRA_ADRESS`, inte i `ANDRINGAR`:** ett hus i `ANDRINGAR` stängs av för den automatiska stilen.
  - Användaren tyckte att huset stämmer bättre med verkligheten efter utkast 81.

- **Utkast 80: H482 och H448 i Västra Storgatans västra del** (ett Street View-foto, pinnen märkt "42 Västra Storgatan"). Lokala system `V82_W` (origo (-857.8, -195.8), u österut längs gatufasaden, v söderut in i huset) och `G48_W` (origo (-843.0, -191.6)).
  - **Här går Västra Storgatan norr om tomterna**, inte söder om som längre österut. Fotot är alltså taget söderut, och då ligger öster till vänster i bild: garaget H448 till vänster, villan H482 till höger. Kontrollera alltid sidan genom att rendera en vy innan du bygger.
  - H482: gult trähus i stående panel i två våningar med brant tegelrött sadeltak, frontespis med två fönster, vit balkong över entrén, vita knutbrädor och foder, mörkröda fönsterbågar och ljus murad skorsten. Trappstegsformad OSM-kontur utan `rekt` igen, så huvudkroppen (12,78 × 9,0 m) fick egen `rekt` och de två utskotten blev egna husdelar (`w660762362_bak` i söder och `w660762362_ost` mot garaget). Båda utskotten är antagna.
  - H448: gult garage i stående panel med två vita vipportar mot uppfarten, tegelrött sadeltak och vita knutar.
  - Tomten: hög klippt häck längs gatan (fortsätter den befintliga häcken västerut), grusad uppfart upp till garaget och en vit flaggstång.
  - **Fallgrop:** `KARTA["ytor"]` **skrivs om** längre ner i generatorn (`KARTA["ytor"] = [y_ for y_ in … ]` kring rad 3906). Nya ytor som läggs på listan `ytor` efter den raden försvinner — lägg dem på `KARTA["ytor"]` i stället.
  - **Mittposten i ett fönster ska vara lodrät:** `box(u, v, y, 0.07, h, 0.05, …)`, inte `box(u, v, y, w, 0.06, 0.05, …)`, som ger ett vågrätt streck tvärs över rutan.

- **Utkast 79: H072 vid Västra Storgatan** (Street View-foto från gatan, pinnen märkt "30 Västra Storgatan"). Långt vitt tvåvåningshus i stående panel, flackt sadeltak i brungrått betongtegel med stora takutsprång, balkong med vitt träräcke i västra änden och uteplats med trädäck under den, mörka fönsterbågar på övervåningen och vitgrå på bottenvåningen, vit spaljé på väggen. Lokalt system `H72_W`, origo i sydöstra hörnet (-577.0, -192.3), u västerut längs gatufasaden (30,43 m), v norrut in i huset (10,88 m). Grått spjälstaket och hög häck mot gatan.
  - **L-formad OSM-kontur igen:** H072 saknade `rekt`, så motorn tvingade platt tak och huset var tre våningar. Huvudkroppen får nu en egen `rekt` + `poly` via `H72_R`/`H72_P`. **Observera att `rekt` ersätter `poly` när väggarna byggs** (`spel.js` rad 1412), så den norra utbyggnaden försvann och byggs i stället som en egen husdel, `husdel("w660614422_norr", …)` strax före `# ID-ordning`; den fick id **H1729**. Den syns inte på fotot — pulpettak och fönster är antagna.
  - **Fönsterrytm:** första försöket hade smala fönster mellan de breda, och övervåningen blev ett sammanhängande mörkt band. Ett fönster per sektion med mittpost ser mycket mer ut som fotot.
  - **Vita foder syns inte mot vit vägg.** Bottenvåningens foder är därför vitgrå (`#dcd8cf`), inte rent vita.
  - **Häck:** `buskage` med `tujor` ger höga granliknande koner. Vill man ha en klippt häck, sätt `tujor: []` och höj `hojd` i stället (här 2,4 m).

- **Utkast 78: Västra Storgatans trottoarer och H107.** Två saker efter ett foto västerut från startpositionen och ett foto på H107.
  - **Trottoar bara på södra sidan.** Motorn bygger trottoar på båda sidor av en gata (`spel.js` cirka rad 1172, `for (const sgn of [1, -1])`). I stället för att ändra motorn stängs norra sidan av med remsor i `utanTrottoar`: hjälpfunktionen `_sidoremsa(pts, d0, d1, norr=True)` i generatorn lägger en polygon längs en gatas ena sida, och den körs för alla gatstycken som heter Västra Storgatan (två stycken, 15 och 11 punkter). `utanTrott` testas i trottoarens **mitt** (`bredd/2 + trottoar*0.5`), så remsan måste täcka den punkten. Norra sidan har nu asfalt direkt mot gräset. **Vit kantlinje är inte byggd** — motorn ritar bara streckad mittlinje, och bara på `primary`/`secondary`.
  - **H107 (villa norr om Västra Storgatan)** byggd efter foto. Lokalt system `V07_W`, origo i sydöstra hörnet (-624.0, -196.6), u västerut längs gatufasaden (16,21 m), v norrut in i huset (9,56 m). Vitputsat hus i en och en halv våning, `tak: "mansard"` med `brytHojd` 2.45, mörkt tak, vit frontespis med spetsig gavel (`form="gavel"`) som bryter genom takfallet, mörk träbalkong framför den, brun ytterdörr med trappa och två spaljépaneler, skorsten, vitt brädstaket mot gatan och buskage innanför.
  - **Motorn har ett eget mansardtak:** `tak: "mansard"` med `brytHojd` (och `kupor` för takkupor), `spel.js` cirka rad 1473. Bygg inte mansard för hand med `skiva` som i första försöket här — resultatet blev ett slätt mörkt fall utan brytning.
  - **Fönsterkarmar syns inte med bara `Lador.fonster`:** karmen sticker ut 7 cm runt glaset, vilket är 2 px på rendering från gatan. Hjälpfunktionen `_f07` lägger en bredare karmram (w+0.34) bakom fönstret plus en mittpost, så att de grågröna bågarna syns.
  - **Adress är inte satt** på H107; den är inte känd.

- **Utkast 77: H668:s tomt sänkt under Backgatan.** Huset låg i nivå med gatan; i verkligheten ligger hela tomten cirka 1,6 m lägre, med en gräsbeklädd slänt ner från gatan (därav gatunamnet). Höjdankare lägger nu tomten på 30,45 (Backgatan ligger på cirka 32,05), med en slänt mellan u 22 och 30 och mjuk övergång tillbaka till naturlig mark åt sidorna. Grusplanen är förlängd upp i slänten så att infarten går ner från gatan. `golvLyft` är oförändrad, så sockelvåningen syns lika mycket som förut men golvet ligger nu bara cirka 1 m över gatan.
  - **Obs:** marken närmast en gata dras ändå till gatans höjd av `bankKorr`, så slänten kan inte börja närmare än cirka 6 m från vägkanten.

- **Utkast 76: H668 rättat.** Två fel från utkast 75:
  - Balkongerna och pizzerian satt på fel långsida. Rätt sida är den **sydvästra**, den som syns från Backgatan. Kontrollera sådant genom att jämföra fasadens riktning med gatans: här är kortsidan (13,9 m) parallell med Backgatan och långsidorna (21,6 m) vinkelräta, så från gatan ser man gaveln till vänster och långsidan löpa bort åt höger. `B68_O/B68_U` vändes till (-901.4, 14.1) och (-0.4529, -0.8918).
  - Höjdankarna som höjde marken bakom huset byggde en kulle som begravde hela sockelvåningen. **Lär av det:** för att få fram en sockelvåning på plan mark, använd `golvLyft` (här 2,35) i stället för att höja terrängen. Ankare används nu bara för att hålla marken plan och ge grusplanen en svag svacka så att infarten går ner från Backgatan.

- **Utkast 75: H668, H1500 och H1498 kring Backgatan/Nygatan** (fyra foton). Sök på `utkast 75`; lokala system `B68_W`, `F00_W`, `R98_W`.
  - H668 (adress okänd; Backgatan 16 var fel och är borttagen i utkast 81): tre våningar i ljusgul stående panel över en grå sockelvåning med **kiosken och pizzerian Duheric** (skyltfönster, vit markis som `skiva`, två röda skyltar med text), rött tegeltak, tre skorstenar och fyra vita balkongstaplar. Marken höjs bakåt med ankare så att sockelvåningen bara syns mot gatan.
  - H1500 (Nygatan 13): samma typ, tre balkongstaplar, `golvLyft` 1,0 för sockeln eftersom marken är plan.
  - H1498 (Backgatan 16): falurött trähus i stående panel med brant sadeltak (lutning 0,85), vita knutar och foder, vita fönster med randiga markiser i gaveln mot Backgatan, svart rökrör. Hög häck med tuja mellan huset och gatan och fyra stora träd, eftersom huset i verkligheten är nästan helt skymt.
  - Färgerna `GUL68`, `VIT68`, `TAK68`, `RUTA68`, `SOCK68` återanvänds av både H668 och H1500.

- **Utkast 74: H1545 och H1533, lamellhusen vid Nygatan** (tre foton). Sök på `utkast 74`.
  - Funktionen **`_lamell(hid, O, U, L, D, vagg, dorrfarg)`** bygger ett helt hus och returnerar systemets `W`. Båda husen byggs med den: sex fönsterpar i två våningar på båda långsidorna, källarfönster, entréer i sockelvåningen mot gården, små gavelfönster och två tegelskorstenar. Använd den om fler hus av samma typ dyker upp längs Nygatan.
  - H1545 är ockragult, H1533 ljusgrönt; båda har rött tegeltak (lutning 0,62), grå sockelvåning (`band` + `golvLyft` 1,1) och vita fönsterkarmar.
  - Tomterna: marken planad under husen (H1545 till 24,0, H1533 till 28,5 — den naturliga marken stiger 5 m längs H1545), grusad parkering med linjer och några bilar mot Nygatan, buskage på baksidan.
  - **Förenklat:** husen trappar i verkligheten ner längs slänten; här ligger varje hus på en nivå och marken är planad i stället. **Antaget:** fönstrens exakta indelning och entréernas lägen. Adresser inte satta (fotona visar Nygatan 1 och 4).

- **Utkast 73: H1487 och H1492, mittemot varandra vid Västra Storgatan väster om Värmlandsbergsgatan** (ett foto vardera). Sök på `utkast 73`; lokala system `V87_W` och `S92_W`.
  - H1487 (söder om gatan): grönt trähus i två våningar, liggande panel, vita foder och knutar (lådor med `a = math.pi/2` i gavelns hörn), fönsterband i bottenvåningen, brant tegelrött sadeltak med gaveln mot gatan, grå stensockel (`band` + `golvLyft` 0,45) och tegelskorsten. L-formad OSM-kontur utan `rekt` ersatt av en rektangel 10,8 × 19,7 m över den västra delen.
  - H1492 (norr om gatan): brett suterränghus, ljusa skivor utan panel, mörkbruna foder, flackt mörkt tegeltak, framskjutet mittparti med egen `gavel` (nock längs v, så gaveln vetter mot gatan), två tegelskorstenar, källarentré med trappa och svart räcke. `golvLyft` 1,75 lyfter golvet så att sockelvåningen syns trots platt mark.
  - Tomterna: marken planad kring H1487, grusad uppfart väster om huset, häckar mot gatan vid båda husen.
  - **Antaget:** baksidor och gavlar som inte syns. Adresser inte satta.

- **Utkast 72: H1470 söder om Västra Storgatan, väster om Värmlandsbergsgatan** (två foton). Sök på `utkast 72`; lokalt system `K70_W` (origo i nordvästra hörnet, u österut längs fasaden mot gatan, v söderut).
  - Ljust gult tegel (`tegel: 'ljus'`), en och en halv våning, brant mörkt sadeltak (lutning 0,8) med nock i nord–syd, två takfönster på östra takfallet (`skiva` med `fall = math.pi`, som faller mot +u), tegelskorsten.
  - Garage i sockelvåningen mot gatan: huset är **inte** `sutterang`, så golvet läggs efter den höga södra sidan och den låga norra sidan mot gatan får en synlig sockel (`band` med negativ y) där garageporten sitter.
  - Vit inglasad veranda på östra sidan: bröstning, glas ovanför, hörnstolpar, `gavel`-tak och en trappa.
  - **Viktigt:** OSM-konturen var L-formad och hade därför ingen `rekt`, vilket gav platt tak (`if (!rk || h.tak === 'platt')` i motorn). För sadeltak måste en egen `rekt` sättas; här ersattes både `poly` och `rekt` av en rektangel 11,8 × 12,4 m.
  - Tomten: häck med tujor längs gatan (`buskage` med `tujor`, listor med världskoordinater), öppning och grusad uppfart ner till garaget, tre fruktträd.
  - **Antaget:** fönstren på de sidor som inte syns, och verandans exakta läge. Adress inte satt.

- **Utkast 71: H592 och H1463 på H555:s tomt** (användaren bekräftade att H592 är verkstaden). Sök på `utkast 71`; lokalt system `G92_W` (origo i nordvästra hörnet, u österut längs gaveln mot gatan, v söderut).
  - H592: gul verkstad i samma kulör som huvudbyggnaden, gavel mot gatan med vit garageport, spröjsade fönster (extra poster som lådor ovanpå `fonster`), oval skylt i gavelspetsen (`form: 'bage'`), mörkt sadeltak. Låg länga österut mot huvudbyggnaden med vit dörr, och en öppen bilplats med mörk nisch västerut. Grusad gårdsplan framför med två bilar.
  - H1463: mycket litet mörkt skjul med pulpettak, låg (`fh` 2,1).
  - **Obs:** den västra bilplatsen fick smalnas av till 4,4 m för att inte krocka med H1463:s fotavtryck.

- **Utkast 70: H555, huvudbyggnaden söder om Västra Storgatan mittemot Värmlandsbergsgatan** (tre foton). Sök på `utkast 70`; lokalt system `S55_W` (origo i nordvästra hörnet, u österut längs fasaden mot gatan, v söderut) och `VS_W` längs gatan (u österut från korsningen, v söderut).
  - Gult trähus i två våningar med liggande panel, vitt band mellan våningarna, mörkt sadeltak, röd port och röda dörrar, vit entrédörr och svart smidesbalkong.
  - **Hörntorn** i nordvästra hörnet: en fasadlåda som stomme, vitt band runt den, och en spetsig huv av **två korsade `gavel`-lådor** (a = 0 och π/2) plus en spira i `cyl`. Motorns `valm` duger inte till torn, den har fast lutning 0,5.
  - Ridningsriktningen på taket styrs av `rekt`: `along = b >= d`, och `takAxel: 'kort'` vänder den. H555:s OSM-rekt ger redan nock i öst–väst, så `rekt` och `poly` är orörda.
  - Tomten planad till 21,9 kring huset med ankare som blandar upp mot 23,4 längre söderut. Häck längs gatan med öppning för infarten, grusad infart väster om huset, två bilar, brevlåda.
  - **Inte gjort:** uthusen på tomten (den gula verkstadsbyggnaden med vit garageport och längan bredvid) är inte ombyggda, eftersom användaren bara pekade ut H555. Troligen är verkstaden **H592** (ligger rakt söder om infarten, nock i nord–syd, gavel mot gatan) — fråga innan den byggs om.

- **Utkast 69: fastigheten mittemot Värmlandsbergsgatan, norra sidan av Västra Storgatan** (H1466, H1464, H618; två foton). Sök på `utkast 69`; lokala system `S618_W`, `C64_W`, `G66_W` (origo i sydöstra hörnet, u västerut längs fasaden mot gatan, v norrut in i byggnaden).
  - H618: bostadshus med **brutet tak (mansard)**. Knepet: `van: 2` med låg `fh` (2,45) så att väggkrönet ligger i brytpunkten, mörkbrunt `band` över bottenvåningen, `tak: 'sadel'` med flack lutning (0,38) ovanför, och två branta `skiva`-fall utanpå långsidorna (lutning 1,13 rad) med en takfotslåda nederst. `takUndersida` måste sättas mörk, annars lyser gavelns undersida ljus. Ljus liggande panel (`panel: 'ligg'`) nere, tegelskorsten, skylt "44".
  - H1464: carport i mörkbrun stående panel, öppen bilplats (mörk låda indragen bakom två stolpar och en överliggare), mörkt grågrönt sadeltak.
  - H1466: lång garagelänga i ljus stående panel, tegelrött sadeltak, brun dubbelport och litet fönster i gaveln mot gatan.
  - Tomten: grusad uppfart med två bilar, soptunna, brevlåda, buskage mellan carporten och bostadshuset, lågt trästaket framför bostadshuset.
  - **Antaget:** baksidor och fönster som inte syns på fotona. Adress inte satt, trots att "44" står på fasaden. **Förenklat:** gavlarnas mansardprofil är rak (väggen smalnar inte av vid brytpunkten).

- **Utkast 68: Västra Storgatans södra sida, H065, H079 och H095** (tre foton från gatan mot söder). Sök på `utkast 68`; lokala system `R65_W`, `G79_W`, `T95_W` (u österut längs fasaden mot gatan, v söderut in i huset). Alla tre är `sutterang`.
  - H065: rött trähus i två våningar, vita knutar och foder, låglutande mörkt sadeltak, inbyggd balkong i mitten (fasadlådor utanpå väggen), framskjuten del i väster (fasadlåda med eget tak). Konturen förenklad till en rektangel. Grusplan framför, rött trästaket (`stil: 'rails'`) norr om planen, två bilplatser.
  - H079: mörkgrå bottenvåning (`band`) och ljusare övervåning, sadeltak i rött tegel (lutning 0,8) med frontespis, grön entrédörr, bruna fönsterkarmar uppe, skorsten. Asfalterad förgård med en bilplats, häck öster om huset.
  - H095 är tolkat som H079:s tillbyggnad: vit plåt med brunt fönsterband över putsad bottenvåning med vit garageport. Vitt plåtskjul med rött tegeltak väster om (fasadlådor på H095) och en röd container (`containrar`).
  - **Antaget:** baksidor och gavlar som inte syns, att H095 är tillbyggnaden. Adresser inte satta (Street View-rutorna sa 30–32, som inte är pålitligt). **Inte gjort:** klottret på containern, betongmuren och trappan öster om H079, antenn och parabol.

- **Utkast 67: H706 i hörnet Torggatan/Nygatan/Platåvägen** (foton från korsningen och från infarten). Sök på `utkast 67`; lokalt system `T706_W/R/P` (u från norra hörnet längs östra fasaden, v västerut).
  - Sutteränghus (`sutterang`), vitt tegel (`tegel: 'ljus'`) och ljust blågrå panel, låglutande sadeltak i mörka pannor. Konturen är förenklad till en rektangel; utbyggnaden mot väster är fasadlådor.
  - Mot korsningen syns en våning (marken höjd med höjdankare till 27,8), med fönsterrad, röda blomlådor och vitt skärmtak. Mot infarten två våningar med balkong, dörr och vit bänk. Gaveln mot Torggatan har grå gavelspets och ett förråd med pulpettak och fönsterband. Tegelskorsten.
  - Tomten: grusad infart, häck längs Torggatan och runt hörnet, brevlåda, soptunna, en bilplats, ett buskträd i hörnet.
  - Användaren vill inte ändra Torggatan 15 (H326); det ska vara som det är.
  - **Antaget:** södra gaveln och fönstren som skyms. Adress inte satt (Street View-rutan säger Torggatan 29). **Känt:** en liten grästuva sticker upp i grusinfarten.

- **Utkast 66: Torggatans adresser enligt användaren (gäller, ersätter utkast 63 och 65).** Södra sidan från centrum mot Thulegatan: H315 = 7, H321 = 9, H323 = 11, H325 = 13, H326 = 15 (hörnet mot Thulegatan, där körskolan ligger). Väster om Thulegatan: H310–H599 = 17–25 som i utkast 54 (fem avlånga hus med en asfaltsgång mellan varje). Användaren kallar de fem östra husen identiska, men H326 är byggt efter ett eget foto i utkast 57 (fyra våningar, inglasade balkonger) och ser inte ut som de andra fyra.

- **Utkast 65: adresserna vid Torggatan rättade** efter användarens besked: H325 (närmast Thulegatan) = Torggatan 15, H315 = 11, H321 = 13. H323 har ingen adress (15 togs bort därifrån). Användaren säger också att nummer 17 är "det långa sammanhängande huset på andra sidan Thulegatan"; 17 sitter fortfarande på H310 (södra sidan, utkast 54) tills det är klarlagt om H269 (norra sidan, 100 m långt) avses.

- **Utkast 64: Västra Storgatan 25** (H070 och garaget H1728, foto från infarten). Sök på `utkast 64`; lokalt system `V25_W/R/P` (u längs fasaden mot gatan, v bort från gatan).
  - OBS väderstreck: huset ligger sydväst om Västra Storgatan (gymmet H091 nordost om gatan), så fotot är taget mot sydväst.
  - H070: vitt trähus i stående panel, en och en halv våning, brant sadeltak (lutning 1,0) i mörka pannor, altan i trä vid västra gaveln, skorsten. Adress "Västra Storgatan 25" (numret står på garaget; Street View-rutan sa 26, som troligen hör till andra sidan gatan).
  - Garaget H1728 (`h070_garage`): ljus panel, platt tak, mörkgrå port, skylt "25", liten vit bod bakom. Finns inte i OSM; läget är uppskattat.
  - Tomten är höjd med höjdankare (huset cirka 2 m över gatan). Grusad infart, nio trappsteg med svart räcke, stenblock vid trappans fot, svart brevlåda och soptunna, hög häck väster om infarten, sex träd mellan huset och gatan.
  - **Antaget:** husets fönster och altanens form (huset skyms av träd), garagets och bodens exakta läge.

- **Utkast 63: adresser på Torggatan 11-husen** (`ADR62` i generatorn). Numren ökar västerut: H315 = Torggatan 11 (östligast, enligt användaren), H321 = Torggatan 13 (huset till höger på fotot från Torggatan 11), H323 = Torggatan 15 (antaget). H325 har ingen adress, eftersom 17 redan är satt på H310 väster om Thulegatan (utkast 54). Alla tre går att söka i Hitta.

- **Utkast 62: Torggatan 11-husen och minnesåtgärder** (foto från Torggatan 11). Sök på `utkast 62`.
  - H315, H321, H323 och H325 byggs av `_torg11(hid)`: ljusgul puts i tre våningar över en mörkgrå sockelvåning (`golvLyft` 2,3), platt tak med mörk kant, fyra garageportar i västra gaveln, hörnfönster vid nordvästra hörnet, trapphus med mörkt glasparti och port i innerhörnet, tegelskorsten och fläkthus på taket.
  - Varje hus har en asfalterad infart från Torggatan längs västra gaveln och fyra tvärställda platser väster om den, med linjer och P-skylt. Sju bilplatser är utpekade på de fyra gårdarna. Bilarna ritas ändå högst `ANTAL_BILAR` = 150 totalt, så fler utpekade platser kostar inget minne.
  - **Antaget:** fasaderna mot söder och öster, och att infart och parkering ser likadana ut vid alla fyra husen. Adresser är inte satta. **Inte gjort:** trästaketet bakom parkeringen, förbudsskylten och det unga trädet vid infarten.
  - **Minne (motorn):**
    - `packaGeo(g)`: normaler som Int8 och hörnfärger som Uint16 (normaliserade). Används i `bake()` och i `sparaMinne()`; `MB` skriver direkt i packade fält som växer.
    - `sparaMinne()` körs sist i `boot()`: packar övriga geometrier, laddar upp alla canvastexturer med `renderer.initTexture` och krymper sedan deras ritytor till 1 × 1. Sätt `texture.userData.levande = true` på en textur som ska ritas om senare. Vid `webglcontextrestored` laddas sidan om.
    - Geometrin gick från 109 till 74 MB (lika mycket till på grafikkortet), och cirka 70 MB canvasminne frigörs.

- **Utkast 61: korsningen Mosebacke/Östra Storgatan vid (386, 47) utjämnad.** Sök på `utkast 61`.
  - Felet: Mosebacke började 2–3 m över Storgatan redan i korsningen, så marken fick ett hack och gräset stack upp genom asfalten och gångbanan.
  - Motorn: `terrang.anslut` (`[[x, z, längd]]`, generatorns `ANSLUT`) låter en sidogata som börjar i den punkten starta i den större gatans höjd och tonas mot sin egen profil över längden.
  - Generatorn: höjdankare ger Mosebacke en jämn ramp (plant 6 m, sedan mjukt ökande lutning till 42 %) upp till (366.9, 77), och ett tätt nät av små ankare gör själva korsningen plan.
  - Storgatan ligger som mest 0,26 m lägre än förut just vid korsningen.
  - **Lärdomar om marken:** se avsnitt 13.

- **Utkast 60: bilens interiör, H283 och parkeringen mot Torggatan** (foto från Torggatan 5 mot söder). Sök på `utkast 60`.
  - Bilen: karossen var massiv upp till bältlinjen och ett plan låg i midjehöjd rakt genom ratten. Nu är hytten urgröpt i sidoprofilen (`buildCar`), med dörrar, golv, två säten, kardantunnel, växelspak, lägre instrumentbräda med mätarkåpa och handskfack, och en ratt med ekrar, nav och rattstång som lutar åt rätt håll. Motorhuven syns nu över instrumentbrädan i förarvyn.
  - H283: tre våningar i ljus puts över en mörkgrå sockelvåning (`golvLyft` 1,3), platt tak med mörk kant, inglasade balkonger med mörkgrå fronter i fyra staplar mot Torggatan (`_kant283` lägger lådor per fasadkant i `H283_POLY`).
  - Parkeringen: 15 tvärställda platser direkt mot Torggatans södra sida (lokalt system `P283_W/R/P`), utan trottoar där, med linjer, tio bilplatser med hög vikt, en P-skylt i östra änden, tre träd på gräset mot gångvägen och häck längs husets sockel.
  - Motorn: `detaljer.lyktFlytt` (`[{poly, d}]`) flyttar gatlyktor som hamnar i en polygon d meter bort från gatan.
  - **Antaget:** H283:s södra sida och gavlar, och exakt var balkongstaplarna sitter bakom träden. **Inte gjort:** källarfönstren i sockeln, och gatan med parkerade bilar till vänster på fotot.

- **Utkast 59: längan vid Kullagatan, norr om Torggatan** (H200, foton från Torggatan 12 och 5). Sök på `utkast 59` i generatorn (`KULLA`, `_kulla_fasad`).
  - H200 är nu tre förskjutna huskroppar i fyra våningar med sadeltak i rött tegel: H200 (västra delen, gult tegel, `adress` Kullagatan 4), H1724 (mitten, rosarött tegel) och H1725 (östra delen, gult tegel). Varje del är en rektangel efter OSM-konturens tre delar.
  - Balkongstaplar mot Torggatan med vita fronter, stålpelare och varannan balkong inglasad. Överst har västra delen vita trekantiga gavlar, mittdelen vita rundbågar och östra delen pergola.
  - H1726 och H1727 är trapphusen på norra sidan (läget från OSM, utseendet antaget).
  - Tre träd och en grön bänk på gräsmattan mot gångvägen, och `tradfritt` över gräsmattan.
  - Motorn: `tegel: 'ljus'` och `form: 'bage'`.
  - **Antaget:** fönstren mot gården, västra gaveln, antalet balkongstaplar utanför det som syns på fotona, och vilka balkonger som är inglasade. **Inte gjort:** konstverket vid entrén, parkeringen och den klottrade boden öster om huset, och lyktstolpen vid gångvägen.

- **Utkast 58: väder som växlar medan man spelar** (ingen ändring i generatorn eller `karta.js`).
  - Åtta väder: klart, växlande molnighet, mulet, regn, skyfall med åska, dimma, snöfall och snöstorm. Spelet börjar klart, byter första gången efter cirka 40 s och sedan ungefär varje till varannan minut, med mjuk övertoning. Knappen **Väder** och tangenten **V** hoppar till nästa väder.
  - Himlen har fått moln (brus i shadern) som driver med vinden och tätnar till ett grått täcke.
  - Regn ritas som streck och snö som flingor. De lyses upp i strålkastarnas ljuskäglor, och regnet ger små ringar på marken.
  - Strålkastarna tänds i mulet och sämre väder: en ljusfläck på vägen och två synliga ljuskäglor i regn, dimma och snö.
  - Våta ytor blir mörkare och blankare. Snön lägger sig gradvis på allt som vetter uppåt (mindre på körbanan, inget på sjön) och smälter igen.
  - Blixtar lyser upp hela scenen vid skyfall, med muller efteråt. Regnbrus och vind hörs när ljudet är på.
  - **Inte gjort:** väglaget påverkar inte körningen, det finns inga vindrutetorkare eller droppar på rutan i förarkameran, och gatlyktorna tänds inte.

- **Utkast 57: Thuleparken och H326** (foton från övergångsstället på Thulegatan vid planen och från Thulegatan 6). Sök på `utkast 57` i generatorn.
  - Bollplanen ligger på OSM-planens plats (37 × 21 m). Den har konstgräs med vita linjer, låg brun sarg, 4 m högt nätstängsel på stolpar och små mål med nät i kortändarna. OSM-ytan `plan` under den är borttagen.
  - Entrén vid övergångsstället har ett betongblock med gul skylt "Thuleparken", en grå bajamaja, en papperskorg, tre svarta pollare med gula band i gångvägens mynning, ett övergångsställe över Thulegatan och en P-skylt.
  - De stora sandfärgade lekplatsytorna från OSM är borttagna. Runt planen finns nu öppen gräsmatta (`tradfritt`) mot H326 med några stora träd, bänkar, papperskorgar och två picknickbord. Öster om planen ligger en lekplats med gungor, ett lektorn med rött tak och gul rutschkana, två fjädergungor och en sandlåda, och på andra sidan gångvägen en fågelbogunga. Under redskapen ligger små sandytor. **Lekredskapens och P-skyltens placering är påhittad**, eftersom fotot bara visar planen.
  - H326 har fyra våningar i ljust beige puts över en mörkgrå sockelvåning (`golvLyft` 1,6), platt tak och staplade inglasade balkonger med vita ramar på södra och västra sidorna.
  - Motorn har nya `bollplaner` och `stenskyltar`, `form: 'gavel'` i skulpturer, `tradR` på skulpturer och tunnare cylindrar (8 segment under 0,2 m).
- **Utkast 56: Torggatans norra sida** (foton från Torggatan 17 och 21).
  - H269 är 100 m långt, ljust gult, med tre våningar och en fjärde i mansardtak. Mansarden består av fasadlådor: fyra lutande skivor i grå-blå plåt, ett platt tak överst och 46 takkupor med fönster. Huset har vita balkonger på våning två och tre, en vit uteplatsbröstning längs bottenvåningen och en hög grå sockel (motorn: ny `golvLyft`). Taket i motorn är `platt` under mansarden.
  - H370 är en liten bod i ljus stående panel med platt tak och mörk takkant. Den turkosa muren mellan trottoaren och parkeringen (cirka 14 m västerut från parkeringens infart) ligger i H370:s fasadlådor, tillsammans med ett gult betongblock vid infarten.
  - H347, huset till höger på fotot från Torggatan 21, ser ut att också ha mansardtak. Det är inte ändrat, eftersom användaren inte har bett om det.
- **Utkast 55: bommarna på Torggatan och Platåvägen är borta.** Nya rutter i `RUTTER` öppnar dem i EPA-läget: "Torggatan väster" från Thulegatan till Nygatan/Platåvägen, och Platåvägen (OSM-vägarna 41644461, 1062800387 och 1062800389). Sidogator som korsar dem, bland annat Landshammarsgatan, Ringvägen och Nivågången, har fortfarande sina bommar. `verktyg/test/bom_test.js` kör en bit på båda gatorna.
- **Utkast 54: Torggatan 17–25** (foto från Torggatan 17). `_torghus` bygger fem likadana trevåningshus på södra sidan väster om Thulegatan: H310 (17), H335 (19), H380 (21), H481 (23) och H599 (25). Bara nummer 17 kommer från fotot; de andra numren är antagna.
  - Husen har ljust beige tegel utan målade fönster (`tegel: 'beige'`), låglutande mörkt tak med ljus takfot och ett ljust betongband över bottenvåningen. Mot gatan har bottenvåningen ett mörkbrunt panelband med fönster.
  - Varje hus har fyra uppgångar A–D (A längst till vänster sett från gatan) med smala lodräta trapphusfönster, entrédörr, trappa med räcken, hortensior och orange skyltar med nummer och bokstav.
  - Motorn: små textskyltar under 2 m ritas i 512 px och delar textur (`smaSkyltTex`).
- **Utkast 53: backen mellan Torggatan och Ringvägen** (foto från Torggatan 23).
  - H337 på krönet är en faluröd villa i en och en halv våning med gråbrunt tak och vita knutar. Mot Torggatan har den en brant tvärgavel (motorns nya form `gavel`) med vita vindskivor, spira och tredelat gavelfönster. Den har också en takkupa, en vit inglasad veranda och en svart skorsten. Marken är planad med höjdankare. En flaggstång står väster om huset, en låg stödmur går längs gångvägen nedanför (G355) och en bänk står vid gångvägen längs Torggatan.
  - H277 är ett sutteränghus i orangebrunt tegel (`tegel: 'brun'`) med fyra rader balkonger med mörkbruna träfronter. `sutterang: true` lägger golvet efter lägsta marken, och höjdankare höjer backen bakom huset.
  - Ny detalj `tradfritt` håller den öppna gräsbacken fri från träd.
- **Utkast 50–52: Circle K och rondellen.** Sök på `utkast 50` och `utkast 52`.
  - Rondellen vid Östra Storgatan/Dansutvägen/Nibblegatan (`RONDELL_C`, `RONDELL_R` = 12,5 m till mittlinjen) är ungefär dubbelt så stor som förut. Ringen G337 är en sluten cirkel och tillfarterna kapas eller förlängs till ringen. Rondellön är grus med en ljus kant.
  - Rondellkonsten är en egen design, en jätteplockepinn med 22 pinnar på 5–7 m i blandade färger (seed 52). Den ersatte "Röset" från utkast 51. Se avsnitt 9.
  - Circle K:
    - H046 är butiken: ljusgrå plåt, glasfasad och röd rand.
    - Taket över pumparna är husdelen H1723 med typen `bensintak`. Det har röd fris med texten CIRCLE K, två pumpöar och lysrör.
    - H1318 är tolkad som biltvätten med släpkärror bredvid; det är inte bekräftat.
    - Pylonen med priser (`prisskyltar`) och orange gatupratare (`reklamskyltar` med `typ: 'tavla'`). Lokalt system `P46_W/R/P`.
- **Utkast 49: Platåvägen efter två foton till.**
  - H736 har gavlar i rött tegel (`tegelSidorRen`) ner till en grå sockel med källarfönster.
  - H737 är lekstugan, i grå-blå panel.
  - 30-skylten är av typen `hastighet`.
  - Häckar, vitt staket och en stödmur längs Platåvägen.
  - H823 är "Villa Villekulla" (gul panel, brant ockragult plåttak, spira, burspråk, svart stålbalkong; husdelarna H1721 och H1722).
  - H867 är ett ljust trähus med 1 m takutsprång (`gavelUtsprang`) och två vita balkonger.
- **Utkast 48: namn, Hitta och Platåvägens början.**
  - Granbackavägen 108 heter **Samuels hus** (H1605, `alias: ["Samuel"]`). Kadriljvägen 1 heter **Mormor** (H1234 och delarna H1712–H1714, `alias: ["Mormors hus"]`).
  - Hus får `adress` från OSM (48 hus) och visar raden "Adress" i husfakta. `platser` innehåller 33 sökbara OSM-noder.
  - **Hitta** (knapp i HUD:en, tangent F):
    - sökruta med träfflista;
    - Dijkstra på bilvägnätet;
    - blå rutt på minikartan, som räknas om varje halvsekund;
    - målskylt med namn, sträcka och ✕, och "Framme vid …!" under 14 m kvar.
    - I EPA-läget används bara den öppna sträckan om målet går att nå därifrån. Annars visas texten "Avstängt i EPA-läget – tryck U för snabbläge".
  - Husen vid Platåvägens början (H736 med flygeln H1720, H751, H789, H823) är rättade efter foto från Nygatan 28.
- **Utkast 47:** hälften så många bilar på STOPP:s kundparkering (37 st), 50 % större hastighetsvisare, avgasrök (`buildRok`) och testet `rok_test.js`.
- **Utkast 46: STOPP Köpcentrum** (H044 med delarna H1715–H1719) efter foto från Östra Storgatan.
  - Lokalt system `ST_W/R/P`, och klassen `Lador` infördes.
  - 71 fasta bilar i rader.
  - Hastighetsvisaren vid x=522, z=198 (`fartskyltar`) visar en glad smiley till och med 40 km/h och en arg över.
  - Motorn fick `panel: 'ligg'`.
- **Utkast 45, påskägg Kadriljvägen 1** (H1234 med delarna H1712–H1714): ett 1½-plans gult tegelhus med en full gård (garage, släpvagn, båt, flaggstång, en grå Peugeot "KDR 001"). Lokalt system `KD_W/R/P` med hjälparna `kbox`, `kskiva`, `krör`, `kpinne`, `kklot` och `kfonster`. Menuettvägen och tomten är planade.
- **Utkast 44:** nya vattentornet (H1711) vid Platåvägen (−1078, 259), förhöjt med `SV = 1.45`. Radio Frösjön spelar `mera_bas.mp3` (Suno-låt av samuelwalfridsson26).
- **Utkast 40–43, påskägg Granbackavägen 108** (H1605, Samuels hus): radhuslängan (`radlanga()`), grannen H1580, cykelställ, sandlåda, studsmatta, parkeringsfickor med en grå Škoda Octavia "GNS 108", garagelängor, en grusväg till H1593 och en vändplan.
- **Utkast 36–39:** buskar vid gångvägen (−63, −3), gamla vattentornet (H032), Margretedalsvägen 15 (H385), Coops lastkaj, Gnesta Hem (H194, Thulegatan 3).
- **Utkast 34–35:** iPhone-kraschen åtgärdad (InstancedMesh för bilar, texturtak), 150 parkerade bilar, helskärm i liggande läge.
- **Tidigare:** stationshuset H006 med Pressbyrån, H008, H010, H068 med fickparkering, Bistro Barens uteservering, snedparkeringar, Torggatan 16, Harsprånget (130 steg), ikoner, delningsbild, ratt och pedaler.

## 12. Öppet och möjliga nästa steg

Användaren har inte svarat på de här frågorna. Ta upp dem bara om det passar, högst en åt gången:

- Ska H347 (till höger på fotot från Torggatan 21) få samma mansardtak som H269?
- Har fler hus i backen samma sutterängstil som H277?
- Är H1318 verkligen biltvätten vid Circle K?
- Thuleparken: var står lekredskapen och P-skylten egentligen? Ett foto av lekplatsen skulle hjälpa.
- Längan vid Kullagatan (H200): vilken del har vilken adress? Bara "Kullagatan 4" är satt, på västra delen. Ska parkeringen och boden öster om huset byggas?
- Stämmer H283 som Torggatan 5 (Street View-etiketten på fotot i utkast 60)? Adressen är inte satt.
- Väder: ska halka i snö och regn påverka körningen? Vindrutetorkare i förarkameran? Tända gatlyktor i mörkt väder?
- Vilka adresser har H107 och H072 vid Västra Storgatan? Inga är satta. Street View-pinnarna på fotona var märkta "30 Västra Storgatan" (H072) och "42 Västra Storgatan" (H482/H448), men pinnarna står på gatan, så det är inga säkra uppgifter. På fotot av H482 syns dessutom en liten husnummerskylt som ser ut att säga 45.
- Hälsohuset (utkast 89): vad står det i den lilla vita texten på skylten, vilken färg har taket, och var slutar staketet i söder? Vad står det i Dansutskolans målade linjer på asfalten längs södra fasaden (en lekmålning)?
- Dansutskolan (utkast 88): hur ser förskolan Fågeldansen (H1451) ut? Lutar Dansutvägen ner mot Sambavägen (spelet har 10 cm per meter)? Vad betyder den blå skylten bredvid GF-skylten, och vad finns vid gympasalens södra sida?
- H1526 (utkast 86): vilken adress har huset? Syns källaren mot norr i verkligheten, och vad finns på östra sidan?
- Nygatan 16 (utkast 86): adressen är satt efter husnumret vid dörren; stämmer det, och har bakre delen platt tak?
- Rörhuset (utkast 85): vilken adress har det, och hur ser södra sidan och takskylten ut i verkligheten (färger, typsnitt)? Var är infarten?
- H328 (utkast 84): ska den ha adressen Västra Storgatan 38? Vad står på den runda skylten vid trottoaren?
- H158/H181/H208 (utkast 82): stämmer terrassens höjd och H208:s veranda? Vad är det gula föremålet framför H158?
- H668 (utkast 81): stämmer grusplanens nivå (1,45 m under Backgatan vid gaveln) och infartens läge? Var står motorvärmarstolparna?
- Vilken adress har H668 (Duheric)? Användaren har sagt att Backgatan 16 är H1498 (röda huset till vänster om den gemensamma infarten G594 från Backgatan, mot Nygatan) och Backgatan 14 är H1482 (till höger om infarten). H668:s adress är borttagen tills vidare.
- `forbered.sh` hänger sig efter att ha gjort sitt (webbserverraden saknar `setsid … < /dev/null`). Användaren har inte svarat på om det ska rättas.

Kända småsaker som inte är åtgärdade:

- H555:s tomt: boden med båtarna bakom verkstaden och de blå tunnorna är inte byggda.

- H823 och H736 visar vägg ner till lägsta marken på nedförssidan (ser ut som en extra fönsterrad eller en hög sockel).
- Grannhusen runt Kadriljvägen är generiska tre våningar med platta tak; på fotona är det enplansvillor.
- Vattentornets höjd och proportioner är uppskattade.
- Att GitHub Pages har byggt om är inte verifierat härifrån, eftersom Pages-API:t är blockerat i miljön.

## 13. Fallgropar

- **Webbservern på 8772 dör** när containern startas om, och ibland mellan turer. Kör `forbered.sh` igen, eller `(cd /home/claude/epa-gnesta && setsid python3 -m http.server 8772 >/dev/null 2>&1 &)`. Kontrollera med `curl -s -o /dev/null -w "%{http_code}" http://localhost:8772/index.html` (ska ge 200).
- **Kör generatorn med `python3 -I`** och med båda argumenten (`verktyg/data/gnesta.osm karta.js`). Utan argument kraschar den med IndexError.
- `cd` följer inte alltid med mellan kommandon. Använd absoluta sökvägar.
- Använd `deviceScaleFactor: 1` vid emulering, annars tar skärmbilderna lång tid.
- **Husgolvet** läggs på högsta marken i fotavtrycket (högst 4 m över lägsta). Platta till med höjdankare, använd `sutterang` eller använd `golvLyft` med ett mörkt `band`.
- Hus som är specialbyggda (`SPECIAL_ONLY`) får inga vanliga väggar. Kollisionen mot bilen går via `rekt` om det finns, annars via `poly`.
- **Nya detaljtyper:**
  - De syns bara om motorn har en loop för dem (`DT.namn`).
  - De håller undan träd bara om de är tillagda i `buildTrees()`.
  - Transparenta nät (`depthWrite: false`) försvinner på håll när mipmappen blir för gles. Välj ett grovare mönster (staketnätet har 0,3 m upprepning).
- **Fasadlådor på en sockel med `band`:** motorn ritar banden som 5 cm tjocka lådor 3,5 cm utanför väggen, så bandets yta ligger cirka 7,5 cm ut. Fönster, dörrar och puts som ska synas på sockeln måste ligga minst 8 cm ut (se `_b68` vid H668), annars döljs de bakom bandet.
- **OSM-rektangeln är inte alltid exakt `lokal()`-systemet:** H668:s nordvästra gavel ligger 5,5 cm utanför `_L68`. Mät väggens läge ur `rekt` om lådor på en gavel försvinner.
- **Väder och nya material:** alla `MeshStandardMaterial` får snö och väta automatiskt. Egna `ShaderMaterial` får det inte, och ett material med egen `onBeforeCompile` måste anropa `vaderShader(sh)`.
- **Gräs som sticker upp genom en väg:** terrängnätet har 4 m rutor och vägarna ligger bara 7–15 cm över marken (`roadStyle().yo`), så nätet sticker igenom där marken har en tvär knäck. Lutningen får ändras högst cirka 2,5 procentenheter per meter.
  - Marken intill en gata dras till gatans utjämnade mitthöjd (`bankKorr`; den bredaste gatan vinner nära korsningar), så två gator med olika höjd i samma punkt ger ett hack. Använd `terrang.anslut`.
  - Höjdankare blandas som ett viktat medel av avvikelser; `w` skalar avvikelsen, inte vikten. Stora ankare i närheten (Storgatan har R = 15) tar över om inte de nya ligger tätt.
  - `__epa.heightNC`, `__epa.ankKorr` och `__epa.baseHeightRaw` visar råhöjd, ankarkorrektion och höjd före vägbankar i testläget.
- **Texturer efter laddningen:** ritytorna är tömda (utkast 62). En `.clone()` av en gammal textur med andra inställningar, eller `needsUpdate` på den, ger en tom textur. Skapa en ny med `canvasTex` i stället.
- **Minne:** många små `canvasTex` blir snabbt många megapixel. Använd `smaSkyltTex` och cache, och lådor i stället för klot när det går (`klot` har 16 × 12 segment).
- Plats-, väg- och husnamn i spelet kommer från OSM. Etiketten med vägnamn längst ner i bild gäller bilens position, inte kamerans, så den kan visa en annan gata i renderingar.
