# Jobtavle - HANDOVER

Lille webside der viser Torbens job fra Postgres-databasen (`job_opslag` paa Pixa).
Del af jobagent-opsaetningen: jobagenten (n8n) samler job i Postgres; denne side
er overblikket. Erstatter den gamle Jobtavle-artifact.

## Adgang
- **http://192.168.1.18:8090** (paa hjemmenettet). Port mapping `8090:3000` i Coolify.
- Den offentlige sslip.io-adresse virker IKKE indefra (rammer routeren - NAT/hairpin).

## Status
- **Bid 1: vis job.** FAERDIG og live. Siden henter alle job fra databasen og
  viser dem grupperet efter bane (FM / Indkoeb / HR / Koordinator), nyeste
  foerst, klikbare.
- **Bid 2: status.** FAERDIG. Hvert jobkort har en statusvaelger (dropdown):
  Ny / Interesseret / Ansoegt / Til samtale / Ingen interesse. Valget gemmes
  straks i `status`-kolonnen (+ `status_aendret`). De positive statusser faar
  en farvemarkering (groen/blaa/lilla venstrekant + badge) = pipeline-overblik.
  "Ingen interesse" skjuler jobbet fra standardvisningen; en "Vis afviste"-knap
  oeverst henter dem frem igen. Titlen er linket til opslaget; vaelgeren ved siden
  trigger ikke linket.
- **Bid 3: "Byg CV"-knap.** FAERDIG. Hvert jobkort har en "Byg CV"-knap. Klik
  bygger en FASE 1-tekst (stilling, virksomhed, bane, link til opslaget + RSS-
  uddrag), kopierer den, og aabner CV-projektet paa claude.ai i en ny fane. Saa
  paster Torben teksten ind og starter jobsagen. IKKE fuldautomatisk - mennesket
  bliver i loopet, API-vejen bevidst fravalgt.
  - **Fuldt opslag hentes automatisk (naar muligt).** Databasen har kun RSS-
    uddraget. Nyt endpoint `GET /api/jobs/:id/opslag` henter Jobindex-siden,
    finder linket videre til virksomhedens ansoegningssystem og henter det FULDE
    opslag derfra, renset til ren tekst. Knappen lægger saa hele opslaget i
    FASE 1-teksten. **Kun hr-manager er bekraeftet** (bruges af bl.a. regioner/
    kommuner - godt for FM-banen). Andre, JavaScript-tunge systemer kan ikke
    hentes server-side; dér falder knappen automatisk tilbage til RSS-uddraget +
    link. Toasten siger hvad der skete ("Fuldt opslag hentet" vs. "Uddrag
    kopieret"). Afhaenger af at jobtavle-containeren selv har udgaaende
    internetadgang (det har n8n-containeren, saa den har den sandsynligvis ogsaa).
  - **Clipboard-faelde:** siden koerer paa http (ikke secure context), saa
    `navigator.clipboard` virker ikke. Kopiering sker derfor med den aeldre
    `document.execCommand("copy")` (synkron, virker paa http). Gaar selv den galt,
    vises en manuel kopi-boks med teksten valgt. `window.open` kaldes i samme
    klik-tick som kopieringen, saa den ikke popup-blokeres.
  - **Projekt-URL** staar som konstanten `PROJEKT_URL` oeverst i `public/index.html`
    - ret den ene linje hvis projektet flyttes.
  - `raw_tekst` (RSS-uddraget) kommer med i `GET /api/jobs` som fallback.
  - **Tilfoej flere ansoegningssystemer:** i `server.js` leder endpointet efter
    `hr-manager` i Jobindex-HTML'en. Vil man dække fx Emply, skal man bekraefte at
    deres opslag staar i raa HTML (ikke JS), og saa udvide det ene regex.
- **Bid 4: match-score.** FAERDIG. Hvert job faar en grov match-score baseret paa
  noegleord fra Torbens profil (loeft-ord) og anti-ord for fag han ikke har
  (koek/kok/sosu/haandvaerker-fag osv.). Vist som en lille farvet prik pr. kort
  (groen=staerk, okker=middel, graa=svag; score i hover-title). En skifter oeverst
  vaelger visning: **"Nyeste foerst"** (som hidtil, grupperet pr. bane) eller
  **"Bedste match foerst"** (flad liste, hoejeste score oeverst, bane som maerkat).
  - **VIGTIGT princip:** scoren SORTERER kun - den skjuler ALDRIG noget. Alle job
    er altid synlige; de svage ligger bare nederst. (Kun den manuelle "ingen
    interesse" skjuler, og det kan hentes frem igen.)
  - **Noegleordslisterne staar oeverst i `server.js`** (LOEFT_KERNE, LOEFT_KOMPETENCE,
    LOEFT_MAAL, LOEFT_BRANCHE, SAENK) + vaegtene i `VAEGT`. Bevidst lette at rette.
    Score beregnes server-side ved hver load (ingen DB-aendring), paa titel +
    RSS-uddrag. Korte ord (fm/hr/sla) kraever helt-ord-match; laengere maa matche
    ord der starter med dem (saa "indkøb" ogsaa fanger "indkøber").
  - **Farvetaersklerne** (staerk >=8, middel >=1, svag <=0) staar i `scoreNiveau`
    i index.html.
  - **Gennemsigtighed:** hvert kort viser en signal-linje "Match <score>" + de
    loeft-ord (groen) og saenk-ord (roed) der udloeste den. GET /api/jobs
    returnerer `loeft` og `saenk` pr. job, saa Torben kan se HVAD scoren bygger
    paa og justere listerne derefter.
  - **Begraensning:** scoren bygger pt. KUN paa titel + RSS-uddrag, ikke hele
    opslaget. Oplagt opgradering: gem fuldteksten pr. job (ny kolonne, fyldt ved
    indsaettelse eller lazy) og score paa den - saa ser matchet hele
    kravsteksten, ikke kun overskriften.
  - Naeste mulige opgradering (hvis for upraecist): semantisk match med embeddings
    + pgvector paa Supabase - kan koere paa Pixas CPU, ingen GPU noedvendig.
    (Lagt paa hylden 28.10: den grove score + manuel vurdering i CV-projektet er
    nok; profilen er for bred til at et "top-5" er realistisk. Embedding-API ville
    koste faa kroner/aar - ikke samme regnestykke som generativ LLM - men ikke
    bygget.)
- **Bid 5: bred agent + "Øvrige"-side.** En femte, BRED jobagent paa Jobindex
  UDEN titelsoegning (kun geografi: 40 km fra Lejre, fuldtid, fast) fanger
  stillinger hvor Torbens kompetencer passer under en utraditionel titel. De
  vises paa en separat **"Øvrige"-side** paa tavlen - og dubletter med de fire
  skarpe baner undgaas.
  - **Dedup-model (vigtig):** den brede agents upsert saetter `bred=true` og
    **roerer ikke `bane`**. De fire skarpe feeds saetter bane som hidtil. Saa et
    job der KUN er bredt faar bane=NULL -> Øvrige; et job der OGSAA fanges skarpt
    faar sin bane -> den bane, ikke Øvrige. Rækkefoelge-uafhaengigt, fordi de to
    aldrig roerer hinandens felter.
  - **Tavlen:** "Mine baner / Øvrige"-skifter oeverst. Baner-siden =
    bane IN (fm,indkøb,hr,koordinator). Øvrige-siden = alt andet (bane NULL), vist
    som flad liste (ingen baner at gruppere). Match-score + sortering gaelder begge
    sider - "Bedste match først" er isaer nyttig paa Øvrige, som er stor/stoejende.
  - **Ny kolonne:** `job_opslag.bred boolean DEFAULT false`. SELECT i /api/jobs
    henter den defensivt (falder tilbage hvis kolonnen mangler).
  - **`bane` gjort NULLABLE:** den havde en NOT NULL-constraint, saa brede job
    (bane=NULL) fejlede foerst. Rettet med
    `ALTER TABLE job_opslag ALTER COLUMN bane DROP NOT NULL;`.
  - **Digest (Telegram):** den brede agents upsert skal IKKE forbindes til digest,
    og digest-SQL'en skal have `AND bane IS NOT NULL` i `nye`-CTE'en, saa de mange
    brede job ikke tælles i morgenbeskeden. (Se Digest-node-afsnittet.)
  - **RSS-loft:** Jobindex RSS giver max 20 opslag pr. feed, saa den brede agent
    henter kun de 20 nyeste pr. koersel - den akkumulerer over tid, men bliver
    aldrig "alle job i 40 km" (hverken muligt via RSS eller oenskeligt - for meget
    stoej).
- **Bid 6: repost-dedup.** Jobindex reposter job med NYT guid, saa guid-dedup
  fanger dem ikke. Loest i VISNINGEN (klient, ikke-destruktivt): job med samme
  normaliserede titel (`normTitel`: lowercase, fjern "Genopslag:"-forstavelse,
  kollaps mellemrum) vises som ét. En markeret dublet (status != ny) vinder - saa
  et afvist job ikke dukker op igen som nyt; ellers vises nyeste. Kortet viser
  "+N genopslag" naar der er skjulte. Gaelder begge sider. Intet slettes.
  - **Grænse:** kan i sjaeldne tilfaelde skjule et aegte nyt job med identisk
    titel (falsk positiv). Lav risiko, da titler oftest har firmanavnet i sig.

- **Bid 7: kilde-maerkat + kildefilter.** FAERDIG. `GET /api/jobs` returnerer
  `kilde` (COALESCE til 'jobindex'). Job fra andre kilder end Jobindex faar et
  okkerfarvet maerkat ("Jobnet") i meta-linjen; Jobindex-job faar intet (standard,
  undgaar stoej). Ny knapgruppe oeverst: **Alle kilder / Jobindex / Jobnet**.
  Filteret virker paa begge sider og sammen med sortering og "Vis afviste".
  Filtreres FOER repost-dedup, saa "Jobnet" viser alle Jobnet-job, mens "Alle"
  samler samme job fra begge kilder til ét kort (+N genopslag).
  `KILDE_NAVN` i index.html har ogsaa 'linkedin' klar til senere.

- **Bid 8: banefilter.** FAERDIG. Knapgruppe **Alle baner / FM / Indkøb / HR /
  Koordinator** oeverst, saa listen kan snaevres ind til én bane. Kun paa "Mine
  baner"-siden (skjules paa Øvrige, hvor job ikke har bane). Kombinerer med
  kildefilter, sortering og "Vis afviste". Filtreres foer repost-dedup.

- **Bid 9: "Skævt fund" + fundet_via.** FAERDIG. Feedback paa SYSTEMETS fejl,
  bevidst ADSKILT fra status (status = Torbens proces; "ingen interesse" kan ogsaa
  betyde "passer, men gider ikke"). Knap "⚑ Skævt fund" paa hvert kort aabner et
  lille panel (ingen browser-dialoger): *Forkert kategori -> [FM/Indkøb/HR/
  Koordinator/Øvrige]* eller *Passer slet ikke til mig*, plus valgfri note.
  Panelet viser ogsaa "Fundet via" (hvilket feed/soegeord fandt jobbet).
  - Nye kolonner: `skaev` ('forkert_bane' | 'irrelevant' | NULL), `rigtig_bane`
    (fm/indkøb/hr/koordinator/oevrige), `skaev_note`, `skaev_tid`, `fundet_via`.
  - **Rettet kategori overlever n8n:** n8n skriver kun i `bane`; visningen bruger
    `COALESCE(rigtig_bane, bane)` ('oevrige' -> NULL -> Øvrige-siden). Kortet faar
    maerkatet "⚑ Flyttet fra <fundet bane>".
  - "Passer slet ikke" skjules ligesom afviste (samme "Vis afviste"-knap) og faar
    maerkatet "⚑ Skævt fund". "Fjern markering" i panelet fortryder.
  - Endpoint: `POST /api/jobs/:id/skaev` body `{skaev, rigtig_bane, note}`
    (skaev=null fjerner). Validerer type, bane og UUID; note max 500 tegn.
  - `fundet_via`: Jobnet-noden gemmer "jobnet: <soegeord>". For Jobindex-job er
    kolonnen tom og API'et udleder "jobindex: <bane>" / "jobindex: bred agent"
    (hver RSS-feed svarer 1:1 til en bane).
  - **Brug:** `SELECT fundet_via, skaev, count(*) FROM job_opslag WHERE skaev IS NOT
    NULL GROUP BY 1,2 ORDER BY 3 DESC;` viser hvilke feeds/soegeord der giver flest
    skaeve fund -> grundlag for at stramme soegeord (og facit for Claude-vurdering).

- **Bid 10: frist + udloebne opslag.** FAERDIG.
  - **Jobnet:** n8n-noden `Jobnet til raekker` gemmer `frist` (applicationDeadline;
    '1900-01-01' = ingen frist -> NULL). Kortet viser "Frist 11. jan".
  - **Jobindex:** RSS'en har ingen frist. Nyt n8n-workflow **"Udloebstjek Jobindex"**
    (se nedenfor) aabner opslaget og leder efter "Annoncen er udløbet!" (404/410 =
    slettet). Resultat i `udloebet` (true/false/NULL=ukendt) + `udloeb_tjekket`.
  - **API:** `udloeb_grund` = 'tjekket' | 'frist' | 'alder' | NULL. 'alder' er
    fallback: Jobindex-job > 30 dage som IKKE er tjekket (udloebet NULL). Et job der
    er tjekket og aktivt (udloebet=false) faar ingen 30-dages-markering.
  - **Tavle:** maerkat "Udløbet" / "Sandsynligvis udløbet" (hover = grund), kortet
    nedtones. Udloebne skjules som standard bag ny knap **"Vis udløbne"**; taeller i
    undertitlen. **Kun job med status "ny" skjules** - har Torben sat en status
    (interesseret/ansøgt/til samtale), forbliver jobbet synligt med maerkatet.
    Intet slettes.

## Udloebstjek Jobindex (n8n) - reference
Eget workflow "Udloebstjek Jobindex" (ikke i "Trigger jobindex"). **Torbens valg
11-12-2026: kun én gang om maaneden, og kun job han ikke har sat status paa.**
Schedule `23 5 1 * *` (den 1. kl. 05:23, n8n-tid) + manuel trigger ->
`Find kandidater` (SQL: kilde jobindex, url /vis-job/, > 14 dage, status = 'ny',
skaev IS NULL, ikke allerede udloebet, ikke tjekket de sidste 25 dage; LIMIT 400,
laengst-ikke-tjekkede foerst) -> `Hent Jobindex-side` (HTTP GET, full response,
text, never error, **4 s** mellem kald) -> `Vurder udløb` (Code: "Annoncen er
udløbet!" eller 404/410) -> `Gem udløbsstatus` (Postgres update, match paa id).
- **Hvorfor skaansomt:** Blokerer Jobindex Pixas IP, stopper ogsaa RSS-feedsene og
  "Byg CV" (samme IP). Jobindex' robots.txt har regler om /vis-job/ som ikke er
  gennemgaaet i detaljer. Hold volumen lav - ikke dagligt.
- Foerste (manuelle) koersel 11-12: 100 tjekket, 69 udloebet, heraf 38 under 30
  dage gamle (30-dages-reglen alene ville overse mange).
- Mellem koerslerne daekker 30-dages-reglen ('alder') de utjekkede.

## Huller i Jobindex-feedet (RSS-loft paa 20) - reference
Jobindex' RSS giver kun de 20 nyeste pr. side, men **kan bladres med `&page=N`**.
Er n8n nede i en periode (fx 25-11 til 11-12-2026, da Supabase var stoppet), bliver
opslag fra perioden skubbet ud af side 1 og aldrig hentet.
- **Vaerktoej:** n8n-workflowet **"Engangs - hent Jobindex-hul 25-11 til 11-12"**
  (manuelt, ikke udgivet): `Feed-sider` (Code: de fem feed-URL'er x side 1-6) ->
  `Hent RSS-side` (RSS Read) -> `Til raekker` (Code) -> `Gem` (upsert paa
  jobindex_guid). Kan genbruges efter et nyt nedbrud - kør manuelt.
- **VIGTIGT:** kilde-feedet skal findes med `$('Feed-sider').itemMatching(i)`.
  Foerste version brugte pairedItem-indeks og gav ALLE job foerste feeds bane
  (indkoeb) - ogsaa eksisterende job. Rettet og repareret (se aendringslog).
- **Pas paa:** upsert overskriver `bane` paa eksisterende job der optraeder i
  feedene. Tag backup foer, og saet evt. eksisterende jobs bane tilbage bagefter.

- **Bid 11: dubletter paa tvaers + udelukkelsesliste.** FAERDIG. Erstatter Bid 6.
  - **Ét job ét sted** (Torbens ønske): `grupperDubletter()` i index.html koerer paa
    ALLE job foer filtrene, saa samme job ikke staar paa baade Jobindex og Jobnet,
    i to baner eller paa baade Mine baner og Øvrige. Noegle = titel uden ", Firma"
    (normaliseret). Firmanavne staves forskelligt paa tvaers af kilder (fx "Greve
    Kommune" vs "Stab for Økonomi og Indkøb", "KAB" vs "Boligforeningen 3B"), saa
    **titler >= 4 ord samles alene paa titlen**; kortere titler ("Strategisk indkøber"
    findes hos flere firmaer) kraever ogsaa samme foerste firmaord. Reposts samles ogsaa.
  - Vinder: har status > har skævt-markering > ligger i en bane > Jobindex > nyest.
    Kortet viser "også på Jobnet" (andre kilder) eller "+N genopslag".
    Kildefilteret matcher hvis BLOT én kopi er fra kilden.
  - Maalt foer: kun 6 af 93 Jobnet-job blev samlet (krav om ens firmanavn); med
    titel-reglen ca. 19 (heraf flere i en anden bane).
  - **Udelukkelsesliste `UDELUK` i server.js** (alle kilder, kun paa TITLEN):
    butik, frugt og grønt, føtex, salling, netto, bilka, rema, børnehave, vuggestue,
    dagtilbud, dagpleje, kkfo, sfo, fritidshjem, pædagog, lægesekretær,
    sundhedsadministrativ. Bygger paa Torbens 16 skæve fund 11-12 (11 af 17
    "teamkoordinator"-fund var butik/institution). API'et returnerer `udelukket`
    (de ramte ord). Tavlen skjuler dem som afviste (vises med "Vis afviste", maerkat
    "Udelukket: ...") - men KUN mens status er 'ny'. Udvid listen naar nye
    skæve-moenstre dukker op (se forespoergslen under Bid 9).

## Teknik
- Node + Express. `server.js` serverer `public/index.html` og to endpoints:
  - `GET /api/jobs` - laeser alle job fra Postgres (nu inkl. `id` og `raw_tekst`).
  - `POST /api/jobs/:id/status` body `{status}` - saetter status (+ `status_aendret
    = now()`). Validerer baade id og status mod en hvidliste; ugyldigt = 400.
    Gyldige statusser: ny, interesseret, ansøgt, til samtale, ingen interesse.
  - `GET /api/jobs/:id/opslag` - henter det fulde jobopslag (Jobindex ->
    ansoegningssystem -> renset tekst). Bruger KUN jobbets egen url fra databasen,
    aldrig en url fra klienten (ingen SSRF). Returnerer `{ok, fuldtekst, kilde}`
    eller `{ok:false, grund}`. Timeout 12s pr. fetch. Pt. kun hr-manager.
- Taler med databasen som n8n: direkte Postgres, indefra Pixas docker-net.
  Ingen Kong/anon-noegle/ekstern adgang. Kun PGPASSWORD skal saettes; resten
  har standard i koden.

## Deploy (Coolify paa Pixa)
1. Ressource i Coolify ud fra GitHub-repo `Tmat-code/jobtavle` (branch `main`),
   kilde = eksisterende GitHub App. **Auto-deploy sker via n8n-poller**, IKKE
   Coolifys egen webhook (GitHub kan ikke naa Coolify paa Pixa - lukkede porte).
   Se "Auto-deploy" nedenfor.
2. **Build strategy = Dockerfile** (IKKE Railpack/Nixpacks - Pixas Docker mangler
   buildx/BuildKit, saa Railpack fejler). Node 20 alpine, port 3000.
3. Environment Variables: **PGHOST** = `1s2amal3jpblrbnvdjkvkajw` og **PGPASSWORD** =
   password fra Coolifys PostgreSQL-ressource (`postgresql-database-1s2amal3jpblrbnvdjkvkajw`).
4. Port mapping `8090:3000` (Edit Networking -> Port mappings).

## Docker-netvaerk
**Siden 11-12-2026:** databasen er en Coolify-PostgreSQL paa `coolify`-nettet, ligesom
jobtavlen. Saa naar de hinanden direkte, og netfix-servicen nedenfor er ikke laengere
noedvendig (den koerer stadig og er harmloes - kan slaas fra med
`systemctl disable --now jobtavle-netfix.service`). n8n (egen container, ikke i
Coolify) er koblet paa `coolify`-nettet med `docker network connect coolify n8n`.
OBS: genskabes n8n-containeren, skal den kommando koeres igen.

Historik (Supabase-tiden):
App-containeren starter paa `coolify`-nettet og kan ikke naa `supabase-db-...`
(fejl `getaddrinfo EAI_AGAIN`). Loesning: en systemd-service paa Pixa-vaerten,
`jobtavle-netfix.service`, lytter paa docker-events og kobler containeren paa
Supabase-nettet (`asmzli3ytzonaxou4fmfalee`) i samme sekund den starter - ved
hvert deploy og hver genstart. Ingen manuel kommando laengere.
- Script: `/usr/local/bin/jobtavle-netfix.sh` (matcher container-navn der starter
  med `hogqj4ujuvdnfgvsvslv7mxc`).
- Unit: `/etc/systemd/system/jobtavle-netfix.service` (enabled, Restart=always).
- Tjek: `systemctl status jobtavle-netfix.service`. Manuel engangs-fallback:
  `docker network connect asmzli3ytzonaxou4fmfalee <container>`.
- Samme docker-net-faelde gaelder n8n; permanent loesning for n8n udestaar stadig.

## Auto-deploy (n8n-poller)
GitHub kan ikke naa Coolify paa Pixa (lukkede porte), saa Coolifys webhook-deploy
virker ikke. I stedet koerer et separat n8n-workflow, **"Jobtavle auto-deploy"**
(kopi af bugherrer-polleren, egen staticData-hukommelse):
Schedule (hvert 3. min) -> GitHub GET commits/main -> JS-node sammenligner sha mod
sidst sete (`$getWorkflowStaticData('global')`) -> ved nyt commit: POST
`http://192.168.1.18:8000/api/v1/deploy?uuid=hogqj4ujuvdnfgvsvslv7mxc&force=false`
(Bearer: Coolify API-token `n8n-deploy`). Push til `main` er live inden for ~3 min,
uden manuelt Redeploy-klik. Kraever at repoet er **public** (ellers 404 fra GitHub).

## Jobnet-feed (n8n) - reference
Femte kilde ud over de fem Jobindex-RSS-feeds, i samme workflow ("Trigger jobindex"),
som en separat gren fra Schedule- og Manual-triggerne (IKKE koblet paa Merge/digest):
`Jobnet soegninger` (Code: 22 soegeord fordelt paa fm/indkoeb/hr/koordinator - samme
ord som Jobindex-feedsene; HR har egne ord, da HR-RSS'en bruger kategori) ->
`Jobnet soeg` (HTTP GET `https://jobnet.dk/bff/FindJob/Search`, header `x-csrf: 1`,
postalCode 4320, kmRadius 50, 20 pr. soegning, nyeste foerst, 0,7 s mellem kald,
fejl stopper ikke resten) -> `Jobnet til raekker` (Code: dedup paa jobAdId, titel =
"titel, virksomhed" som Jobindex' format saa visningens repost-dedup virker paa tvaers,
raw_tekst = HELE opslagsteksten renset for HTML, max 4000 tegn) OBS url: ca. halvdelen af Jobnets
opslag er "eksterne" (hoestet fra andre sider, `isExternal=true`) og har INGEN side
paa jobnet.dk (giver "siden eksisterer ikke"). For dem bruges `jobAdUrl`
(arbejdsgiverens/ATS'ens egen side); kun interne faar `https://jobnet.dk/find-job/<id>`. -> `Gem Jobnet-job`
(Postgres upsert, auto-map, match paa `jobindex_guid` = `jobnet-<jobAdId>`, kilde='jobnet').
- API'et er UDOKUMENTERET (jobnet.dk's egen frontend bruger det). Kan aendres uden varsel.
- **Score-skaevhed:** Jobnet-job scores paa hele opslaget, Jobindex-job kun paa
  titel + RSS-uddrag. Jobnet-job faar derfor typisk hoejere score og flere falske
  positive (fx en restaurantchef-stilling der naevner indkoeb). Kendt; Claude-vurdering
  (koereplanens trin 5) er tænkt som loesningen.

## Database (reference)
Tabel `job_opslag`. Relevante kolonner her: id (**UUID**, ikke heltal), bane,
titel, virksomhed, url, oprettet, status, status_aendret, **bred** (boolean,
default false - sat af den brede agent), **kilde** (text, default 'jobindex';
'jobnet' for Jobnet-feedet). bane-vaerdier: `fm`, `indkøb` (med oe!),
`hr`, `koordinator`, samt **NULL** for rent brede job. status-vaerdier siden
bruger: ny (default), interesseret, ansøgt, til samtale, ingen interesse.

Tilfoej bred-kolonnen (engang):
```
docker exec -i 1s2amal3jpblrbnvdjkvkajw psql -U postgres -d postgres \
  -c "ALTER TABLE job_opslag ADD COLUMN IF NOT EXISTS bred boolean DEFAULT false;"
```

## Bred agent (n8n) - reference
Femte RSS-feed UDEN titelsoegning (bredt sikkerhedsnet). URL:
`https://www.jobindex.dk/jobsoegning.rss?address=Degnejorden+83%2C+H%C3%B8jby%2C+4320+Lejre&employment_type=1&radius=40&workinghours_type=1`
Ny RSS Read-node + ny upsert-node ("Insert or Update", table job_opslag,
**Column to match on = jobindex_guid**). Mapping: jobindex_guid<-guid, titel<-title,
url<-link, raw_tekst<-contentSnippet, indrykket<-isoDate, **bred = true (fast)**.
VIGTIGT: map IKKE `bane` i denne node - saa bevarer faellesjob deres skarpe bane.
Haeng paa Schedule- og Manual-triggerne som de fire andre.

## AEndringslog
- 2026-10-27: Foerste version (bid 1 - vis job). Oprettet af Claude.
- 2026-10-27: Tilfoejet Dockerfile. Pixas Docker mangler buildx/BuildKit, saa
  Railpack-build fejlede. Byg i stedet med build strategy = **Dockerfile**
  (klassisk docker build, ingen buildx noedvendig). Node 20 alpine, port 3000.
- 2026-10-27: Docker-netvaerk loest permanent med systemd-servicen
  `jobtavle-netfix.service` paa Pixa-vaerten. Adgang via port mapping
  `192.168.1.18:8090`. Bid 1 i drift.
- 2026-10-28: Auto-deploy via n8n-poller paa plads (repo gjort public). Pushes
  deployer nu selv inden for ~3 min. Se "Auto-deploy".
- 2026-10-28: Bid 2 - statusvaelger pr. job (ny/interesseret/ansøgt/til samtale/
  ingen interesse), gemt i `status` + `status_aendret`. Afviste skjules, "Vis
  afviste"-knap. Farvemarkering pr. status. Nyt endpoint POST /api/jobs/:id/status.
- 2026-10-28: Bid 3 - "Byg CV"-knap pr. jobkort. Kopierer en FASE 1-tekst og
  aabner CV-projektet i ny fane. Kopiering via execCommand (siden er paa http, saa
  navigator.clipboard virker ikke), med manuel kopi-boks som fallback. `raw_tekst`
  tilfoejet til GET /api/jobs. PROJEKT_URL-konstant oeverst i index.html.
- 2026-10-28: Bid 3 udvidet - knappen henter nu det FULDE opslag server-side.
  Bevist i drift: Jobindex har kun uddrag, men hr-manager har hele opslaget i raa
  HTML (ingen JS), og jobtavle-containeren KAN naa ud paa nettet. Nyt endpoint
  GET /api/jobs/:id/opslag: Jobindex -> hr-manager-link -> renset opslagstekst
  (klipper menu vha. jobtitlen som anker). Falder tilbage til RSS-uddrag for
  systemer der ikke kan hentes. Kun hr-manager bekraeftet.
- 2026-10-28: Renseren strammet - fjerner template-mergefields
  (`[Project.ContactPerson...]`) og kollapser tomme linjer. Den generiske
  arbejdsgiver-footer (fx Region H's "Det handler om liv") staar bevidst tilbage:
  dens markoer skifter pr. virksomhed, saa auto-klip ville risikere at skaere
  aegte opslag vaek paa andre job.
- 2026-10-28: Bid 4 - match-score pr. job (noegleord fra profil, loeft/saenk),
  vist som farvet prik. Skifter oeverst: "Nyeste foerst" / "Bedste match foerst".
  Scoren SORTERER kun, skjuler intet. Noegleordslister + vaegte oeverst i
  server.js; farvetaersklerne i index.html (scoreNiveau). GET /api/jobs
  returnerer nu ogsaa `score` pr. job. Salg ladt neutralt (ude af begge lister)
  som udgangspunkt - kan tilfoejes til SAENK hvis oensket.
- 2026-10-28: Bid 4 - gennemsigtighed: signal-linje pr. kort viser score + de
  loeft-/saenk-ord den bygger paa. GET /api/jobs returnerer `loeft`/`saenk`.
- 2026-10-28: Bid 5 - bred agent + "Øvrige"-side. Ny kolonne `bred`. Den brede
  agent saetter bred=true og roerer ikke bane, saa dubletter med de skarpe baner
  loeser sig selv (faellesjob beholder deres bane -> vises paa banen, ikke Øvrige).
  "Mine baner / Øvrige"-skifter paa tavlen. n8n-node bygget og i drift (RSS Bred
  + Upsert Bred, 20 items testet groen). bane gjort NULLABLE (havde NOT NULL).
  Digest-SQL faar `AND bane IS NOT NULL` saa Telegram ikke tæller brede job.
- 2026-10-28: Bid 6 - repost-dedup i visningen. Reposts (nyt guid, samme titel)
  samles paa normaliseret titel og vises som ét ("+N genopslag"). Markeret/afvist
  dublet vinder. Ikke-destruktivt.
- 2026-10-29: SAENK udvidet med rene haandvaerker-/teknikerstillinger
  (koeletekniker, ventilationstekniker, servicetekniker, montoer, blikkenslager,
  maler). Aarsag: fx "Koeletekniker, Four FM" scorede 6 paa firmanavnet "Four FM"
  (maal-ord fm) + "drift" + titelbonus - falsk positiv. Nu 6->2. BEVIDST ikke
  "tekniker" alene: det ville ramme "Teknisk driftskoordinator" (et godt match,
  uaendret 10->12). Testet mod de faktiske FM-opslag: teknikerne faldt, alle gode
  match uroert. Kun SAENK-listen i server.js aendret, intet andet.
- 2026-12-11: **Database flyttet fra Supabase til ren Postgres.** Supabase-stakken
  (`supabase-asmzli3ytzonaxou4fmfalee`, "Jobtavle og lejesyn") var stoppet pga.
  RAM paa Pixa (16 GB, tre Supabase-stakke). Jobtavlen og n8n brugte kun Postgres
  (ingen auth/Kong/API), saa ny ressource: Coolify PostgreSQL 17
  (`1s2amal3jpblrbnvdjkvkajw`, privat, coolify-nettet). `job_opslag` kopieret med
  pg_dump fra det gamle volume via en midlertidig container: alle 795 job, heraf
  466 med status. Gamle volume `asmzli3ytzonaxou4fmfalee_supabase-db-data` er
  bevaret urort. Ny kolonne `kilde` (default 'jobindex'). PGHOST-standard i
  server.js rettet. n8n koblet paa coolify-nettet. Mangler: PGPASSWORD i jobtavlen
  og n8n's Postgres-credential (host + password) - saettes af Torben.
- 2026-12-11: **Jobnet som ny kilde.** Fire noder i n8n-workflowet "Trigger jobindex"
  (se "Jobnet-feed"). Foerste koersel: 22 soegninger -> 260 unikke job (indkoeb 95,
  fm 82, hr 50, koordinator 33). Tavlen viser nu 1142 job. Udgivet som version
  "Jobnet-feed tilfoejet".
- 2026-12-11: Bid 7 - kilde-maerkat ("Jobnet") paa kortet + kildefilter (Alle kilder /
  Jobindex / Jobnet) oeverst. /api/jobs returnerer `kilde`.
- 2026-12-11: Bid 8 - banefilter (Alle baner / FM / Indkøb / HR / Koordinator).
- 2026-12-11: Rettet doede Jobnet-links. Eksterne opslag (128 af 260) linkede til
  jobnet.dk/find-job/<id>, som ikke findes for dem. Code-noden `Jobnet til raekker`
  bruger nu `jobAdUrl` naar `isExternal`. Grenen koert igen (upsert opdaterede url),
  udgivet som "Jobnet: eksterne opslag linker til arbejdsgiveren". Begge linktyper testet.
- 2026-12-11: Jobnet-filter: kun job hvor soegeordet (ordstammer) staar i titel eller
  Jobnets `occupation`. Maalt: flere ord gav 0/20 praecise (workplace/supplier/vendor/
  category manager, recruiter). 260 -> 93 Jobnet-job; 260 gamle Jobnet-raekker med
  status 'ny' slettet (backup taget foerst) og grenen koert igen.
- 2026-12-11: Daglig backup af databasen i Coolify (17 3 * * * UTC, lokalt paa Pixa).
  Foerste backup testet OK (513 KB).
- 2026-12-11: Bid 9 - "Skævt fund" (forkert kategori / passer slet ikke + note) og
  `fundet_via`. 5 nye kolonner (ALTER TABLE koert).
- 2026-12-11: Bid 10 - frist (Jobnet) + udloebstjek (Jobindex, nyt n8n-workflow
  "Udloebstjek Jobindex") + "Vis udløbne" paa tavlen. Kolonner `frist`, `udloebet`,
  `udloeb_tjekket` (ALTER TABLE koert).
- 2026-12-11: Udloebstjekket aendret efter Torbens valg: maanedligt (den 1.), kun
  status 'ny' og ikke skaeve fund, 4 s mellem kald. Workflow udgivet/aktivt. Tavlen
  skjuler nu kun udloebne job med status 'ny'.
- 2026-12-11: **Jobindex-hul hentet** (job fra 25-11 til 11-12 manglede pga. RSS-loft
  + nedbrud; fx "Driftskoordinator ... Easyhousing" h1720304). Engangs-workflow
  bladrede side 1-6 af de fem feeds: 171 nye job (Øvrige 89, HR 29, FM 25, Indkøb 25,
  Koordinator 3). **Fejl undervejs:** foerste koersel satte bane='indkøb' paa alle
  hentede job, inkl. 119 eksisterende (12 med status). Repareret: bane (og bred) sat
  tilbage fra backuppen kl. 13:19 via sidetabellen `job_opslag_backup1319`
  (bevaret som sikkerhedskopi - kan droppes: `DROP TABLE job_opslag_backup1319;`),
  nye job koert igen med rettet kode. Status og skaeve fund var ikke beroert.
- 2026-12-11: Bid 11 - dubletter samles paa tvaers af kilder/baner/sider (titel-regel)
  + udelukkelsesliste (butik/institution/lægesekretær) ud fra Torbens skæve fund.
