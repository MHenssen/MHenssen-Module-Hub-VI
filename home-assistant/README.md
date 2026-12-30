# Home Assistant — pakketten

Twee pakketten voor `/config/packages/`:

- **`vakantie.yaml`** — vakantiemodus, aanwezigheidssimulatie en alarmreacties
  (zie hieronder)
- **`buitenverlichting.yaml`** — buitenlampen die écht uitgaan (zie onderaan)

---

# Vakantiepakket

Klaar-voor-gebruik "vakantiemodus" voor 2,5 week afwezigheid, gebouwd rond de
bestaande Alarmo-installatie, de deur-/bewegingssensoren, sirenes, camera's en
de iOS companion-apps.

## Wat zit erin (`packages/vakantie.yaml`)

| Onderdeel | Wat het doet |
|---|---|
| `input_boolean.vakantiemodus` | De hoofdschakelaar waar alles op draait |
| Script **Vakantie – vertrekcheck** | Controleert of beide deuren dicht zijn (weigert anders!), zet verwarming tuinhuis + airco + alle lampen + TV uit, schakelt vakantiemodus in en zet Alarmo op *away* |
| Avondsimulatie | Woonkamer → tafellampen → (soms) leeshoek rond zonsondergang, elke dag met andere willekeurige tijden |
| Bedtijdsimulatie | Vanaf ±22:30: slaapkamer aan, beneden uit, badkamer kort aan, daarna alles donker — met willekeurige vertragingen |
| Alarmo afgegaan | Camerasnapshot, **binnen**lampen 100%, alleen de losse sirene, **kritieke** pushmelding (doorbreekt stil/focus) naar Marks iPhone met foto. Buitenlampen en camerasirenes blijven bewust uit (burenvriendelijk bij vals alarm) |
| Automatische reset | Zodra Alarmo terugkeert uit "triggered" (of na uiterlijk 10 min als vangnet): sirene uit, binnenlampen uit, melding "alarm gereset". Alarmo herbewapent zichzelf naar *away* |
| Rookmelder | Kritieke melding naar Marks iPhone + álle lampen aan, ook buiten — bij echt brand wil je juist dat de buurt het ziet (staat áltijd aan, ook buiten vakanties) |
| Dagrapport 19:00 | Eén melding per dag: alarmstatus, deuren, backup-status, zonopbrengst, verbruik. Blijft dit bericht uit → er is iets mis met HA of internet thuis |
| Activiteit achterdeur | Melding + snapshot bij camera-events tijdens vakantie |
| Digitale waakhond (optioneel, standaard uit) | Blafgeluid op de Nest-speaker bij detectie aan de voordeur na zonsondergang |

## Installatie

1. Zet in `configuration.yaml` (eenmalig, overslaan als het er al staat):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Kopieer `packages/vakantie.yaml` naar `/config/packages/vakantie.yaml`
   (map `packages` aanmaken als die nog niet bestaat).
3. Maak de map `/config/www/snapshots` aan (nodig voor de camerafoto's in
   meldingen).
4. Herstart Home Assistant.
5. Voeg `input_boolean.vakantiemodus` en het script toe aan je dashboard.

## Alarmo-checklist vóór vertrek

Open Alarmo (zijbalk) en controleer voor de modus **Away**:

- [ ] Sensoren gekoppeld — **alleen binnenshuis**: voordeur- en
      achterdeursensor, PIR bijkeuken, PIR voordeur, PIR toilet,
      bewegingssensor wijn en de human presence sensor in de bijkeuken
- [ ] De **buiten**-presence-sensors (voordeur en achterdeur) **niet** in
      Alarmo — die zien passanten/katten en veroorzaken valse alarmen. Idem
      voor de rookmelder (die heeft z'n eigen automatisering)
- [ ] *Trigger time* van de away-modus op **5 minuten** — daarna keert Alarmo
      zelf terug naar armed_away en ruimt de reset-automatisering op
- [ ] Vertraging: *exit delay* mag kort (je armt toch via de app/het script),
      *entry delay* kort (30 s) — je komt toch pas over 2,5 week terug
- [ ] Sirene-tijd: `number.sensor_sirene_tijd` op ±5 minuten (niet maximaal —
      de reset zet 'm sowieso uit)
- [ ] Camera's mogen hun eigen sirene **niet** starten:
      `switch.bijkeuken_camera_achterdeur_auto_trigger_siren` en
      `switch.olivier_slaapkamer_camera_olivier_auto_trigger_siren` uit
- [ ] Controleer dat de meldingsactie `notify.mobile_app_iphone_van_mark`
      bestaat én je **iPhone 15 Pro** is: Ontwikkelaarshulpmiddelen → Acties →
      zoek op "mobile_app". (Er hangt ook nog een oud iPhone 11 Pro-profiel in
      HA — verwijder dat apparaat het liefst helemaal)
- [ ] Test één keer: arm *away*, loop langs een PIR, kijk of de melding met
      foto binnenkomt, de sirene afgaat én alles na 5 min vanzelf reset

## iOS: kritieke meldingen testen

De alarm- en rookmeldingen gebruiken `critical: 1` — die doorbreken
stil-/focus-modus. Test dit vóór vertrek: de companion-app vraagt eenmalig om
toestemming voor kritieke meldingen (Instellingen → Companion App →
Notificaties).

## Buiten HA om regelen (belangrijk!)

- **Externe uptime-check**: als HA of je internet uitvalt, kan HA je dat niet
  vertellen. Maak een gratis monitor aan op bijv. UptimeRobot die
  `https://ha.henssen.uk` elke 5 min aanroept en mailt bij downtime (een
  403-antwoord telt gewoon als "online").
- **Buurman/familie**: geef iemand een sleutel en zet diens nummer klaar; de
  meldingen vertellen jou *dat* er iets is, iemand ter plaatse lost het op.
- **Post/brievenbus**: geen automatisering tegen opgestapelde post — vraag de
  buren.

## Opvallende punten in de huidige setup (optimalisatie-ideeën)

1. **Gevaarlijke naamgeving**: `switch.lampen_voortuin_stopcontact_1` is in
   werkelijkheid de **verwarming van het tuinhuis**. Hernoem het entity-id
   (Instellingen → Apparaten → entiteit → tandwiel) voordat een automatisering
   die "alle voortuinlampen" aanstuurt per ongeluk wekenlang een kachel aanzet.
2. **Dubbele apparaten**: er staan twee complete setjes `iphone_van_mark`-
   sensoren (het oude iPhone 11 Pro-profiel) en dubbele lampen
   (`sweet_lampen`/`sweet_lampen_2`, `ganglamp`/`ganglamp_2`,
   `tuinlamp`/`tuinlamp_2`, drie keer `tafellamp`). Oude apparaten verwijderen
   maakt automatiseringen betrouwbaarder.
3. **Geen waterlekkagesensoren**: voor een paar tientjes leg je LSC/Tuya-
   lekkagesensoren bij wasmachine, vaatwasser en cv — juist bij 2,5 week
   afwezigheid de moeite waard.
4. **Vriezerbewaking**: een slimme plug met verbruiksmeting op de vriezer +
   automatisering "vermogen < 1 W gedurende 1 uur → melding" voorkomt een
   ontdooide vriezer bij thuiskomst.
5. **Camera Olivier**: zet tijdens de vakantie de privacy-mode uit en opname
   aan — extra binnenshuis-oog; thuis kan hij weer op privacy.

---

# Buitenverlichting gegarandeerd uit (`packages/buitenverlichting.yaml`)

## Het probleem

De oude automatisering deed één `scene.turn_on` + één `light.turn_off` en
hoopte er het beste van. Bij LSC/Tuya-lampen loopt elk commando via de
Tuya-cloud; stuur je er vijftien tegelijk, dan sneuvelen er standaard één
of twee — elke nacht een andere. Daar komt bij:

- **`scene.turn_on` schakelt alleen entiteiten die ín de scène staan.** Elke
  lamp die je later hebt toegevoegd, of die offline was toen je de scène
  maakte, zit er niet in en gaat dus nooit uit.
- **Een lamp die om 00:30 offline is** kan niets ontvangen en komt later
  gewoon brandend weer online.

## De oplossing

`script.buitenlampen_gegarandeerd_uit` stuurt het uit-commando, **controleert
daarna of het gelukt is**, en herhaalt dat alleen voor de lampen die nog aan
staan — tot zes keer, met oplopende pauzes (15 s → 30 s → 60 s). Lukt het dan
nog niet, dan krijg je één stille melding met de namen van de boosdoeners.

Twee automatiseringen roepen dat script aan:

| Automatisering | Wanneer |
|---|---|
| `Buitenlampen: automatisch uit (schema)` | zo–do 00:30, vr/za 01:30 (jouw oude tijden) — **tenzij er muziek speelt** |
| `Buitenlampen: bewaker (03:00–12:00)` | elke 10 minuten — ook de harde deadline van 03:00 |

De **bewaker** vervangt de oude watchdog op vaste tijden. Die miste hele
groepen lampen die *ná* de laatste controle aangingen: na een stroomhapering
(Tuya-lampen gaan standaard aan als de stroom terugkomt), na een
herverbinding van de Tuya-cloud, of door een timer in de Smart Life/LSC-app.
Staat alles al uit, dan stopt het script direct — geen onnodig cloudverkeer.

Grijpt de bewaker in, dan krijg je een stille melding met welke lampen aan
stonden en **sinds wanneer**. Staan ze allemaal op hetzelfde tijdstip, dan
weet je de oorzaak:

- **Allemaal hetzelfde tijdstip, midden in de nacht** → stroomhapering of
  Tuya-herverbinding. Zet in de LSC/Smart Life-app bij elke buitenlamp het
  gedrag na stroomuitval op **"Uit"** of **"Laatste status"**. Kijk ook naar
  `sensor.p1_meter_stroomstoringen_gedetecteerd`.
- **Elke dag hetzelfde tijdstip** → een timer of scène in de app. Haal die
  weg; HA hoort de baas te zijn.

Moet het buitenlicht een keer 's ochtends aan blijven (vroeg vertrek),
zet dan **`input_boolean.buitenlampen_bewaker_pauze`** aan. Die gaat om 12:00
vanzelf uit.

## Muziek = feestje bezig

Speelt er om 00:30 / 01:30 muziek op de **Nest buiten**
(`media_player.nest_audio`), de **keukenspeaker**
(`media_player.chromecastaudio1336`) of de groep **Alle speakers**
(`media_player.keuken_en_woonkamer`), dan slaat het schema over en blijft de
buitenverlichting gewoon aan. Om **03:00** gaan de lampen hoe dan ook uit —
ook als de muziek dan nog speelt.

Wil je liever dat de lampen uitgaan zodra de muziek stopt (in plaats van
wachten tot 03:00)? Dat is een extra automatisering met een `for:`-vertraging
op de mediaspeler; vraag erom als je dat handiger vindt.

## Installeren

1. Kopieer `packages/buitenverlichting.yaml` naar
   `/config/packages/buitenverlichting.yaml` (bestaat het bestand al?
   dan alles selecteren en de nieuwe inhoud erover plakken).
2. **Controleer de lampenlijst** bovenin het bestand. Hij is afgeleid uit de
   entiteitenlijst; namen als *Bar licht* en *LSC Moodlight* kunnen ook
   binnen hangen. Haal weg wat niet buiten zit.
3. Herstart of herlaad de YAML-configuratie.
4. **Schakel de oude automatisering "Buitenlampen: Automatisch uit (Schema)"
   uit** (Instellingen → Automatiseringen → drie puntjes → Uitschakelen).
   Niet verwijderen — voor als je iets wilt terugkijken.
5. Test overdag: zet een paar buitenlampen aan en voer het script handmatig
   uit via Instellingen → Automatiseringen & scènes → Scripts.

## Als het daarna nóg misgaat

Kijk in de logboekweergave van de lamp (klik de entiteit → Logboek) of hij
`unavailable` was. Structureel wegvallende LSC-lampen wijzen op zwak wifi in
de tuin — een goedkope repeater of een AP buiten lost meer op dan welke
automatisering ook. Overweeg voor die lampen op termijn Zigbee in plaats van
Tuya-wifi: lokaal, sneller en zonder cloud die commando's laat vallen.

---

# Alarmo nachtmodus (vervangt "Achterdeur alarm")

De losse automatisering "Achterdeur alarm" is omgezet naar een echte
Alarmo-modus. Voordeel: één plek voor je sensoren, entry delays die
werken, en de automatische ontwapening bij thuiskomst werkt er gewoon op.

## 1. Alarmo instellen

**Alarmo → Algemeen → Armed night** (nachtmodus inschakelen als die
uit staat):

- [ ] **Entry delay: 45–60 seconden.** Je telefoon koppelt pas aan wifi
      als je binnen bent; die tijd heeft de auto-ontwapening nodig.
- [ ] **Exit delay: 0.** Er gaat niemand naar buiten om 00:45.
- [ ] **Trigger time: 3 minuten.**

**Alarmo → Sensoren**, per sensor het vinkje bij *Night*:

- [ ] Voordeursensor (`binary_sensor.contact_sensor_deur`) — **met**
      entry delay
- [ ] Achterdeursensor (`binary_sensor.achterdeur_sensor`) — **met**
      entry delay
- [ ] **Géén binnensensoren!** Geen PIR's, geen presence sensors. Jullie
      lopen 's nachts zelf door het huis; de wc-PIR in nachtmodus is een
      gegarandeerd vals alarm.

## 2. Automatiseringen

| Automatisering | Rol |
|---|---|
| `Alarm: nachtmodus schema` | 00:45 aan, 06:00 uit — nieuw, plakken |
| `Alarm: automatisch uit bij thuiskomst` | ontwapent bij aankomst |
| `Alarm – Alarmo afgegaan` (package) | sirene, licht, melding met foto |
| `Alarm – automatische reset` (package) | ruimt op na afloop |
| ~~`Achterdeur alarm`~~ | **uitzetten** — vervangen |

Het schema stelt om 00:45 alleen scherp als het alarm *uit* staat, en
zet om 06:00 alleen de *nachtmodus* uit. Zo blijft je vakantiealarm
(`armed_away`) tijdens je afwezigheid gewoon staan.

Nieuw in `vakantie.yaml`: gaat het alarm af in **nachtmodus**, dan gaat
naast de binnenverlichting ook de buitenverlichting aan (tuin, voordeur,
buitenkeuken) — bij een deur die 's nachts opengaat wil je licht buiten.
Bij `armed_away` gebeurt dat bewust niet, om de buren niet te wekken bij
een vals alarm. De reset zet beide weer uit.

## 3. Testen

Doe dit één keer 's avonds vóór 00:45:

1. Zet Alarmo handmatig in **nachtmodus** via de app.
2. Open de achterdeur → Alarmo gaat naar `pending` (aftellen).
3. Wacht de entry delay uit → sirene, buitenlicht, melding met foto.
4. Ontwapen in de app → sirene en licht gaan uit, "🔄 Alarm gereset".
5. Zet Alarmo weer uit en de automatisering "Achterdeur alarm" op
   *uitgeschakeld*.

---

# Laadpaal zonder tag (`packages/laadpaal.yaml`)

## De harde grens

De Easee Home **kan een auto niet zelf herkennen**. De techniek die dat doet —
ISO 15118 "Plug & Charge", waarbij auto en paal elkaar over de kabel
authenticeren — zit er niet in, en Autocharge (herkenning op MAC-adres van de
auto) ook niet. De RFID-tag *is* de identificatie. Er bestaat dus geen
HA-truc die de sessie in de Easee-cloud alsnog aan de juiste gebruiker hangt.

**Gebruik je de Easee-rapportage voor een werkgeversvergoeding of
leasedeclaratie? Blijf dan de tag gebruiken.** Die administratie is dan het
hele doel en die kun je niet vanuit HA namaken.

Gaat het om je eigen inzicht in wie hoeveel laadt, dan neemt dit pakket die
administratie over.

## Instellen

1. **Easee-app → charger → Toegang → "Open"** (geen autorisatie vereist).
   Vanaf nu is kabel erin genoeg om te starten.
2. Kopieer `packages/laadpaal.yaml` naar `/config/packages/` en herlaad de
   YAML-configuratie.
3. Zet `input_select.laadpaal_bestuurder` en de twee kWh-tellers op je
   dashboard.

## Hoe de herkenning werkt

Bij twee auto's is "wie kwam er als laatste thuis" een verrassend
betrouwbaar signaal: degene wiens telefoon in de afgelopen 15 minuten in de
thuiszone aankwam, is degene die nu z'n kabel inprikt. Klopt de gok niet, dan
corrigeer je met één tik op de melding ("Mark (iX3)" / "Sophie (Q4)").

| Automatisering | Rol |
|---|---|
| `Laadpaal: bestuurder herkennen` | kabel erin → gok + melding met knoppen |
| `Laadpaal: bestuurder corrigeren` | verwerkt de knop uit die melding |
| `Laadpaal: sessie bijschrijven` | kabel eruit → kWh op de juiste teller |
| `Laadpaal: maandrapport` | 1e van de maand: verdeling + tellers op nul |

## Waterdicht maken (aanrader)

Vervang de gok door de auto zelf te vragen:

1. **Instellingen → Integratie toevoegen → "BMW Connected Drive"** met je
   My BMW-account. Je krijgt onder meer een sensor die meldt of de laadkabel
   is aangesloten.
2. Voor de Q4 via HACS: **"Volkswagen We Connect ID"** met het MyAudi-account.
3. Vervang daarna in `Laadpaal: bestuurder herkennen` de variabele `gok` door
   een controle op die twee sensoren: meldt de iX3 "kabel verbonden", dan is
   het Mark; meldt de Q4 dat, dan is het Sophie.

Dan is het geen inschatting meer maar een feit — en werkt het ook als jij de
auto van je vrouw aan de lader hangt.

## Slimmer laden per auto (volgende stap)

Zodra HA weet welke auto er hangt, kun je per auto een ander laadbeleid
draaien: de auto die pas overmorgen weg hoeft alleen laten laden op
zonne-overschot (`switch.qperez56_overschot_laden`), en de auto van morgen
gewoon in de goedkoopste nachturen volgens `sensor.energyzero_today_energy_*`.
Vraag erom als je dat wilt bouwen.

---

# Alarm: minder vals alarm bij thuiskomst + snel uitzetten

## Automatische ontwapening v2 (`automations/alarm_auto_uit.yaml`)

Versie 1 eiste GPS-thuis én wifi. 's Nachts meldt een iPhone zijn locatie
vaak te laat, waardoor de deur al open was voordat HA wist dat iemand thuis
was. Nu is GPS **of** wifi genoeg, mits de telefoon minstens 10 minuten weg
was. Korte haperingen van een telefoon die gewoon thuis ligt, schakelen het
alarm dus niet uit; een echte thuiskomst wel.

## Snel uitzetten (`packages/alarm_snel_uit.yaml`)

- **Lang drukken op de uit-knop** van een Hue-afstandsbediening → alarm uit.
- Zodra Alarmo **aftelt**: entreelamp rood + melding op beide telefoons met
  knop **"Alarm uit"** (Face ID vereist).
- Na uitzetten: entreelamp 3 s groen, daarna terug zoals hij was.

## Alarmo-instellingen (nachtmodus)

- Entry delay **90 seconden** (was 45–60).
- Controleer dat deur-sensoren in nachtmodus op *entry delay* staan, niet
  *instant*.

## Controleren op beide iPhones

Instellingen → Home Assistant → Locatie → **Altijd** en **Nauwkeurige
locatie** aan. Controleer in HA `sensor.sophies_iphone_location_permission`.

---

# NFC-stickers: muziek en TV met je telefoon (`packages/nfc.yaml`)

HomePod-achtige "handoff": houd je iPhone tegen een sticker bij een speaker en
de Spotify-muziek die op je telefoon speelt, gaat daar verder (zelfde
nummer, zelfde seconde). Nog een keer tikken = terug naar de iPhone. Een
sticker bij de TV zet Ziggo + Philips TV + Bose aan, of alles uit.

## Stickers

- Koop **NTAG215**-stickers (een paar euro voor tien). Op metaal (achterkant
  TV) heb je **anti-metaal**-stickers nodig, anders lezen ze niet.
- HA-app → Instellingen → **Tags** → *Tag toevoegen* met ID `nfc_keuken`,
  `nfc_woonkamer`, `nfc_tuin`, `nfc_tuinhuis` of `nfc_tv` → *Tag schrijven*.

## Direct uitvoeren zonder tik (aanrader)

Standaard toont iOS bij het scannen een melding waar je nog op moet tikken.
Zonder die tik:

1. **Opdrachten**-app → Automatisering → **+** → **NFC** → scan de sticker.
2. Kies **Direct uitvoeren** (en zet "Melding bij uitvoeren" uit).
3. Actie: **Home Assistant → Fire Event**, event type `tag_scanned`,
   event data `{"tag_id": "nfc_keuken"}` (het ID van die sticker).

## Controleren

- Spotify-namen in `source_list` van `media_player.spotify_mark` (ook de
  naam van je iPhone, standaard "iPhone van Mark").
- **Bose:** de acties voor aan/uit staan als placeholder in
  `script.tv_setup_aan_uit`. Zet **EasyLink (HDMI-CEC)** aan op de Philips:
  vaak gaan TV en Bose dan vanzelf mee aan als de Ziggo-box aangaat.

---

# Nachtalarm v2: pas scherp als iedereen thuis is

`automations/alarm_nachtmodus.yaml` stelt de nachtmodus niet meer blind om
00:45 in. Hij wacht tot **Mark én Sophie thuis** zijn: om 00:45 als iedereen
er is, anders 5 minuten na de laatste thuiskomst (tot 05:00). Wie laat
thuiskomt, loopt dus een huis binnen waar het alarm nog niet aan staat.

Afweging: zolang een van jullie weg is, is de ander 's nachts niet door de
nachtmodus beschermd.

De alarmmelding laat nu ook zien: modus, wie scherpstelde, en waar beide
telefoons op dat moment volgens HA waren — zo is elke volgende keer direct
te verklaren.

---

# 3D-dashboard (`dashboard3d/`)

Een eigen Lovelace-kaart (`custom:huis-dashboard-card`) in de stijl van het
Homey-voorbeelddashboard. Hij toont:

- een bovenbalk met het weer, het goedkoopste stroomuur, de klok en "Live"
- tegels voor het net nu, het verbruik van het huis, de zon nu, de laadpaal en de stroomprijs
- in het midden fotorealistische renders van het huis: Achter, Voor, en per
  verdieping met het plafond eraf. Lampen die aan zijn, geven echt licht op
  de foto, en hoe fel hangt af van de helderheid. Tik op een 💡 om de groep te schakelen.
- "Nu thuis" met alleen de meldingen die nu actief zijn
- rechts een kamerpaneel met per lamp een schakelaar en een dimmer
- onderaan wie er thuis is en of de deuren open of dicht zijn
- een 3D-knop met een vrij draaibaar model (three.js, meegeleverd en niet van internet)

Alles is aan te tikken:

| Waar | Tik | Vasthouden (0,5 s) |
|---|---|---|
| 💡 op de foto | lamp aan/uit | pop-up met helderheid, kleurtemperatuur, kleur en de losse lampen |
| naam van een lamp in het kamerpaneel | pop-up van die lamp | |
| tegel Laadpaal of label 🔌 | pop-up met Start/Pauze/Hervat/Stop, wie er laadt, kWh deze maand, instellingen en details | |
| tegels Net, Verbruik, Zon, Prijs en de energielabels | HA-venster met de geschiedenis | |
| "💡 N aan" in de bovenbalk | lijst van alle lampen die aan zijn, met **Alles uit** | |
| "Alles uit" bij een kamer | alle lampen in die kamer uit | |
| 🔊 Harman Kardon (keuken) of de scèneknop | scène aan of uit | |
| weer, personen, deuren, meldingen | HA-venster met details | |

Beneden staat elke lamp los op de foto, net als in de picture-elements-plattegrond:
tafellampen, bar (ledstrip), sweetlampen, Hue Go, Yeelight, de twee hanglampen,
leeslamp, moodlight en ambilight. Elke lamp heeft een eigen lichtlaag.

Alles draait lokaal: de bestanden staan in `/config/www/dashboard3d/` en
Home Assistant serveert ze zelf.

Onbereikbare lampen (`unavailable`/`unknown`) toont de kaart als "onbekend",
nooit als "uit". De kaart schakelt ze ook niet: de knop is uitgegrijsd.

## Installeren

1. Pak `dashboard3d.zip` (uit de projectbestanden) uit naar
   `/config/www/dashboard3d/`. Dat kan met de Samba-add-on, of met File editor
   of Studio Code Server (uploaden). Daarin horen `huis-dashboard-card.js`,
   `verdiepingen.json`, `huis.glb`, `renders/` en `vendor/`.
2. Ga naar Instellingen > Dashboards > ⋮ > Resources > Resource toevoegen:
   URL `/local/dashboard3d/huis-dashboard-card.js?v=1`, type "JavaScript-module".
   Verhoog `?v=` na elke update, anders houdt de browser de oude versie vast.
3. Maak een nieuw dashboard en plak `dashboard3d/dashboard.yaml` in de
   Raw-configuratie-editor. Vul daarin de sensoren met een `?` in.

Alleen de kaart bijwerken (zoals bij een bugfix): upload het nieuwe
`huis-dashboard-card.js` met File editor naar `/config/www/dashboard3d/` en
overschrijf het oude bestand. Verhoog daarna `?v=` bij de resource en ververs
de pagina (Ctrl+Shift+R, of in de app: Companion-app > Foutopsporing >
Frontend-cache resetten).

### Opgelost: "Configuratiefout" na lang drukken (v3, 2026-11-13)

Bij lang drukken op een lamp met meerdere losse lampen (bijvoorbeeld de
tafellampen) verscheen eerst de pop-up en na ongeveer een seconde
"Configuratiefout". De rijen in de pop-up hebben dezelfde CSS-klasse als de
rijen in het kamerpaneel. Bij de volgende statusupdate uit HA probeerde de kaart
die pop-uprijen bij te werken als kamerrijen, en dat gaf een fout. Home Assistant
vervangt een kaart met zo'n fout door "Configuratiefout". De kaart werkt nu
alleen de rijen in het kamerpaneel bij. Een fout bij het bijwerken komt
voortaan in de browserconsole terecht, en de kaart blijft gewoon staan.

### Snelknop integraties en sluitbare meldingen (v21, 2026-12-30, live aangepast)

Let op: de kaart in jouw HA (`/homeassistant/www/dashboard3d/huis-dashboard-card.js`,
ca. 183 KB) is veel verder dan de kopie in deze repo. Deze wijziging is daarom
rechtstreeks in de live kaart gemaakt, niet in `www/huis-dashboard-card.js` hier.
Backup van de versie ervoor: `huis-dashboard-card.js.bak-2026-12-30` in dezelfde map.
De resource staat nu op `?v=21`.

- **Puzzelstukje rechtsboven** in de kopbalk (naast de klok) opent
  Instellingen > Integraties (`/config/integrations/dashboard`). Ander pad kan met
  `integraties_pad:` in de kaartconfiguratie.
- **Kruisje op "Batterij bijna leeg"** in het meldingenvak. Weggeklikt blijft hij
  7 dagen weg (`verberg_dagen:` in de kaartconfiguratie), of tot er een andere
  batterij bijna leeg raakt; dan komt hij meteen terug. Onthouden gebeurt per
  apparaat/browser (localStorage): op de iPad en de iPhone klik je hem dus apart weg.
  Andere meldingen (alarm, deuren, rookmelders) hebben bewust geen kruisje.

Getest in Chrome op de pc: knop opent het integratieoverzicht, kruisje verbergt
de melding. Thuis nog checken: iPhone/iPad-app (Companion-app) na
Frontend-cache resetten, en of het puzzelstukje op de telefoon goed in de kopbalk past.
Terugdraaien: backupbestand terugzetten en de resource weer op `?v=20` zetten.

## Wat de bestanden doen

| Bestand | Doel |
|---|---|
| `www/huis-dashboard-card.js` | de kaart zelf |
| `lampgroepen.yaml` | welke `light.*` bij welke lampgroep op de render hoort (`bediening` = wat de kaart schakelt) |
| `dashboard.yaml` | voorbeeldconfiguratie van het dashboard |
| `blender/render_lampgroepen.py` | Cycles-renders per weergave: `_dag`, `_basis` (avond, lampen uit) en één lichtlaag per groep |
| `blender/dashcam.py` | de gedeelde camera, zodat de klikpunten precies op de render vallen |
| `blender/hotspots.py` | rekent per groep en per energielabel uit waar het op de render staat (in %) |
| `blender/maak_verdiepingen_json.py` | voegt alles samen tot `verdiepingen.json` |

Een render duurt in de cloud ongeveer 3 minuten (1600×1067, Cycles). De renders,
het model en de plattegronden staan bewust niet in deze repo, maar in de
projectbestanden.

## Nog niet getest (thuis controleren)

- De kaart is getest in een browser met een nagemaakte Home Assistant
  (Playwright), niet in jouw HA. Controleer of hij laadt nadat je de resource
  hebt toegevoegd. Check ook of het schakelen en dimmen echt werkt, vooral bij
  de Tuya-lampen en de lichtgroepen (`light.sweetlampen`, `light.voordeurlampen`, enz.).
- Controleer of de lichtlagen op de juiste plek vallen. De lampposities komen
  uit Floorplanner. Welke tuinlamp precies waar hangt, is nog een aanname.
- De labels op Voor: "net" bij de meterkast naast de voordeur, en "laadpaal"
  voor de garagedeur op de oprit links.
- `net_nu` is `sensor.netto_vermogen_kw`. De kaart rekent kW om naar W.
  Controleer of negatief echt teruglevering betekent.
- `zon_nu` is `sensor.solaredge_ac_power` (door Mark getest).
- De laadpaalknoppen roepen `easee.action_command` aan met `charger_id: EMCXMF2K`.
  Dat is niet getest: controleer of Start, Pauze en Stop echt iets doen. Als dat
  niet zo is, kijk dan in Ontwikkelhulpmiddelen > Acties hoe de Easee-actie bij jou heet.
- De plekken van de bar-ledstrip en het ambilight op de foto zijn geschat (de
  bar langs het keukenblok, het ambilight achter de tv).
- Personen: zonder `personen:` toont de kaart alle `person.*` uit HA.
- Lay-out getest op het formaat van een iPhone 15 Pro, een iPad Air en een laptop.
- "Goedkoopst" verschijnt alleen als de prijssensor een lijst uurprijzen in
  zijn attributen heeft (`prices`, `forecast` of `today`).
- Hoe soepel het 3D-model draait, hangt af van de tablet.

## Model maken uit Floorplanner (`dashboard3d/blender/fml_naar_glb.py`)

Het script leest de Floorplanner-ontwerpen (`.fml`, één per verdieping) en
bouwt met Blender een licht model, `huis.glb`:

- muren met uitsparingen voor ramen en deuren, vloeren per kamer
- lampen als bolletjes met vaste namen (`lamp_v1_01`, ...) plus een
  `huis_lampen.csv` om ze aan `light.*`-entities te koppelen
- zonnepanelen (`pv_v2_01`, ...), daken, schoorsteen en terrein
- binnenmeubels als eenvoudige blokken (bomen, auto's en tuinspullen weggelaten)
- elke verdieping is een eigen node (`verdieping_1` t/m `verdieping_3`) met
  groepen `muren`, `vloeren`, `lampen`, `zonnepanelen`, `meubels`, `daken`,
  `terrein`, zodat het dashboard verdiepingen los kan tonen

```bash
pip install bpy            # Blender als Python-module, geen installatie van Blender nodig
python fml_naar_glb.py --uit huis.glb --blend huis.blend \
    verdieping1.fml verdieping2.fml verdieping3.fml
```

De `.fml`-bestanden haal je in Floorplanner via de ontwikkelaarstools van de
browser (Network-tab, filter op `fml`, "Copy response", opslaan als tekst).
Ze staan bewust niet in deze repo (plattegrond van het huis).

Aannames: verdiepingshoogte = meest voorkomende wandhoogte van de verdieping
eronder (nu 2,97 m en 2,80 m); aan te passen met `--hoogtes 2.97,2.8`.
De echte Floorplanner-meubelmodellen worden niet gebruikt: die staan op een
server van Floorplanner, en voor het dashboard is een licht model beter.

## Fotorealistische renders

Voor de renders gebruiken we wél de echte meubels en materialen uit
Floorplanner, via [fml2blender](https://pypi.org/project/fml2blender/):

```bash
pip install bpy fml2blender
fml2blender harvest fp/        # map met de .fml's; haalt modellen op (Floorplanner-domeinen moeten bereikbaar zijn)
fml2blender build fp/ -o fp_verdieping1.fml.blend   # wij bouwden elke verdieping apart
# per verdieping (bovenaanzicht, zonder plafond en dak):
python blender/render_lampgroepen.py -- fp_verdieping1.fml.blend begane_grond groepen.json v1 renders/
# hele huis van buiten:
CAMERA=voor EXTRA_BLENDS=fp_verdieping2.fml.blend:fp_verdieping3.fml.blend \
  python blender/render_lampgroepen.py -- fp_verdieping1.fml.blend voor buiten.json buiten renders/
python blender/hotspots.py -- fp_verdieping1.fml.blend groepen.json v1 hotspots/ begane_grond
python blender/maak_verdiepingen_json.py lampgroepen.yaml hotspots/ renders/ www/verdiepingen.json
```

Alleen een paar lichtlagen opnieuw renderen: `ALLEEN_GROEPEN=tuin,voordeur`.
In `groepen.json` kan een groep ook `{"posities": [...], "nieuw": [[x, y, z, watt, "kleur"]]}`
zijn. "nieuw" zet een extra lamp neer die niet in Floorplanner staat, zoals een ledstrip.
`SAMPLES` (standaard 96) geldt voor de foto's, `SAMPLES_LAAG` voor de lichtlagen.
Het script zet plafondspots die Floorplanner ín een dakrand of luifel heeft
geplaatst automatisch net onder de plaat, anders geven ze geen licht.

### Model gelijk aan het echte huis (`blender/model_aanpassingen.py`, 2026-11-13)

Het renderscript past na het laden van de verdiepingen automatisch deze correcties toe:

- **Zonnepanelen gekanteld.** Floorplanner bewaart de kanteling (`rotation_x`/`rotation_y`),
  maar fml2blender negeert die. Geef de FML-bestanden mee met
  `FML_ALLE=verdieping1.fml:verdieping2.fml:verdieping3.fml`, dan worden de panelen
  op positie teruggezocht en gekanteld. Zonder `FML_ALLE` blijven ze plat.
- **Balk weg.** Losse balken van meer dan 5 m (die door de zoldergevel staken) worden verwijderd.
- **Dakkapel wit.** In `huis.glb` was het dakkapel 70% doorzichtig en leek het daardoor zwart.
  Nu is het dicht en wit.
- **Auto's.** Zilvergrijze VW T4, donkerblauwe BMW iX3 (op straat) en grijsmetallic
  Audi Q4 (op de oprit). Elke auto krijgt eigen materialen. Let op: de vormen blijven
  de Floorplanner-modellen (een T3-bus en een SUV); alleen de lak is aangepast. Echte
  modellen van een T4, iX3 of Q4 zitten niet in het model.

Renders v4 (2026-11-13): alle 36 beelden opnieuw gemaakt met deze correcties, zelfde
camera's en bestandsnamen. De klikpunten en labels staan op precies dezelfde plek als
voorheen (opnieuw berekend en vergeleken). Bij **Voor** valt het berekende gaslabel
(68.9/79.4) over het netlabel (66.9/78.3). Advies voor naast elkaar bij de voordeur:
net `x: 61, y: 78`, gas `x: 73, y: 78`. De laadpaal (22.1/52.8) staat goed bij de oprit.
Na het uploaden met dezelfde bestandsnamen kan de browser oude beelden tonen: ververs
hard (Ctrl+F5) of wis de cache van de HA-app.

Haal voor `harvest` eerst items met een `refid` die met `sym-` begint uit de
`.fml`: die bestaan niet als model. De begane grond bouwen duurt ongeveer 25 minuten.
