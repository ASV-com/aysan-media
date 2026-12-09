# aysan-media: werkafspraken voor agents

Deze repository is OPENBAAR. Alleen beeldmateriaal voor social media.
Nooit code van het voorraadsysteem, prijslijsten, klant- of ordergegevens, budgetten of tokens.

## Klanttekst (geldt voor beeld EN posttekst/caption)
Alles wat de klant ziet is klanttekst. Nooit interne planning of formatnamen: geen "DAF-week", "Volvo-week", "thema van de week", "DAF-editie", "Merk in beeld", "Waarom Aysan", "Achter de schermen", "pijler", "weekfocus". Begin de caption met de haak (probleem of vraag), niet met een label (besluit V 27-11-2026).

## Structuur
- `posts/` : een JPEG per post (of mp4 + cover-JPEG bij een reel), naam `JJJJ-MM-DD-onderwerp.jpg|mp4` (kleine letters, koppeltekens). Alleen eindbeeld, nooit ruw materiaal.
- `brand/` : logo's, profielfoto, omslagfoto. Niet overschrijven zonder opdracht van V. `brand/music/`: EIGEN composities (tools/make_music.py, eigendom Aysan, vrij te gebruiken). Muziek van derden nooit in deze repo.
- `tools/make_post.py` : maakt merk-afbeeldingen (navy/oranje) uit een JSON-spec, 4:5 post of 9:16 story.
- `tools/edit_media.py` : bewerkt ruwe video/foto (knippen, 9:16, kleur, geluid, ondertitels, logo, eindkaart, scenes, stabiliseren, ruisonderdrukking, muziek met ducking, woord-voor-woord ondertitels, inzoomen, productfoto-kaart, vervagen van gezichten/kentekens, slim 9:16-uitsnijden (OpenCV: pip install "opencv-python-headless<5"); alleen ffmpeg; transcriptie via de Action in de privé-repo ASV, nooit audio hier). `edit_media.py check <bestand>` = verplichte technische keuring van elk eindbestand voor het in `posts/` komt voor de Mediabewerker (ASV-skill `media-studio`). Bronnen lokaal, nooit in de repo.
- `tools/make_reel.py` + `reels/` : 9:16-reel (mp4, ~10-11 s, v3: product vrijstaand op lichte studio-achtergrond, haak vanaf frame 0, rustige push/slide en continue detail-zoom, gemixte eigen muziek, loop) uit 1-4 Shopify-foto's. Rendert via GitHub Actions (de sandbox kan cdn.shopify.com niet bereiken).

## Werkwijze afbeelding -> post
1. `python3 tools/make_post.py spec.json posts/<naam>.jpg`
2. Bekijk de JPEG zelf (Read-tool) voordat je hem gebruikt: tekst mag niet buiten beeld vallen of overlappen.
3. Commit + push naar `main`.
4. Openbare URL: `https://raw.githubusercontent.com/ASV-com/aysan-media/main/posts/<naam>.jpg`
   (controleer met curl dat die 200 geeft).
5. Plan de post in via Metricool (`createScheduledPost`, blogId 7170456).

Productfoto's van Shopify (cdn.shopify.com) zijn al openbaar en mogen direct als media in Metricool.

## Werkwijze reel (1x per week, gewone Reel)
1. Schrijf `reels/JJJJ-MM-DD-onderwerp.json`: {"images": [1-4 cdn.shopify.com-URL's], "hook": probleem of vraag, max 6 woorden (eerste beeld, bv. "Zijlamp kapot?"; NIET de productnaam), "kicker": "OUTLET" of leeg, "title": productnaam, max 6 woorden, "music": "werk" (default)|"drive"|"rustig", "price": exact Shopify-prijs + " excl. btw", "line": leeg of een korte toegestane zin (NOOIT "Op = op." en geen schaarste/voorraadtekst, ook niet bij outlet: besluit V 30-11-2026), "cta": "aysantruckparts.com"}. Alleen toegestane claims.
   FORMAT (besluit V 9-12-2026, na evaluatie: beste reel = 1 product + concreet probleem, slechtste = meerdere producten / "welke rijd jij?"): 1 product per reel (1-3 foto's van DAT product), hook = concreet probleem met vraagteken ("AdBlue-dop kwijt of kapot?"), price verplicht. Geen reels met meerdere producten, geen "Welke ... rijd jij?"/"Rij jij ...?". Caption ook over dat ene product. make_reel.py weigert afwijkingen.
   KEUZE EN AFWISSELING (besluit V 9-12-2026): onderwerp kiezen op echte vraag (Shopify-zoekopdrachten + productbezoeken, zie de taak van het social-team). Zelfde product max. 1x per 8 weken (check `reels/`), zelfde merk max. 2x per week, max. 1 verlichtingsreel per week, alle 7 merken binnen 4 weken.
   TEKST IN BEELD = KLANTTEKST (incident 27-11-2026: "Merk in beeld: DAF" stond als titel in een live reel). Nooit interne formatnamen of pijlers ("Merk in beeld", "Waarom Aysan", "Achter de schermen", "Tip voor...") en nooit "op voorraad" in hook/title/line. make_reel.py weigert zulke tekst (geen mp4 = reel overslaan en melden). Bekijk voor het inplannen 3 frames (0,5 s, 3 s, 8 s) met de Read-tool en lees alle tekst.
2. Commit + push naar `main`. De Action `render-reels` maakt `posts/<naam>.mp4` en cover `posts/<naam>.jpg`.
3. Wacht tot `https://raw.githubusercontent.com/ASV-com/aysan-media/main/posts/<naam>.mp4` 200 geeft (poll elke 30 s, max 10 min; `git pull` en bekijk de cover met de Read-tool).
   Keur daarna: `python3 tools/edit_media.py check posts/<naam>.mp4` (continu beweging: ZONDER --foto). AFGEKEURD = niet inplannen en melden.
4. Metricool `createScheduledPost`: providers instagram, instagramData {"type": "REEL", "showReelOnFeed": true} (NOOIT TRIAL_REEL: Instagram weigert die zolang het account de volgerseis niet haalt, besluit V 7-10-2026), media [mp4-URL], videoThumbnailUrl [cover-URL], tekst + hashtags zoals een productpost. Geen mp4 binnen 10 min: sla de reel deze week over en meld het.

## Media van het team (Google Drive, map "Aysan Media")
Efe maakt de media, Aydin zet ze direct in Drive `1-ruw`. Mediabeheer (assistent van V, ASV-com/ASV skill `media-beheer`) haalt ze op verzoek van V op (Google Drive-tools); de geplande social-agent heeft GEEN Drive-toegang en leest alleen deze repo.
Mappen: `1-ruw` (nieuw, naam zonder datum), `3-gepubliceerd` (live geweest), `4-archief` (niet meer in gebruik), `brand`.
Keten: 1-ruw -> bewerkt -> `posts/JJJJ-MM-DD-onderwerp.jpg|mp4` -> social plant in en meldt GEPUBLICEERD op het teambord -> Mediabeheer zet een kopie in `3-gepubliceerd` -> ongebruikt/oud naar `4-archief`. Nooit definitief verwijderen. In `posts/` alleen eindbeeld, nooit ruw materiaal.
Niet gebruiken en eerst V vragen: herkenbare personen (ook tevreden klanten: schriftelijke toestemming, zet geen bestand met personen in de openbare repo voor V akkoord geeft), kentekens, klantgegevens, prijslijsten of documenten in beeld.
