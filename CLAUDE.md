# Project Mandaten: Peninei Halakha - Sjavoe'ot Website Project

Dit document bevat de afspraken en instructies voor het project "Peninei Halakha: Sjavoe'ot - Nederlands".

## 1. Project Doelstelling
Het creëren van een uitgebreide Nederlandstalige website gebaseerd op het boek "Peninei Halakha: Zemanim" (hoofdstuk 13: Sjavoe'ot) van Rabbijn Eliëzer Melamed. De website dient als een digitaal naslagwerk en leesplatform.

## 2. Website Richtlijnen
*   **Design:** Warm, academisch en overzichtelijk. Gebruik van het 'Libre Baskerville' lettertype voor een klassieke boek-uitstraling.
*   **Kleurschema:** Blauw/goud thema voor Sjavoe'ot (onderscheidend van Pesach rood): `--accent-color: #2563a8`
*   **Gebruiksvriendelijkheid:** De site moet 'responsive' zijn (goed leesbaar op zowel laptop als mobiel).
*   **Navigatie:** Een duidelijke hoofdpagina (`website/index.html`) met links naar alle secties.

## 3. Vertaling & Inhoud Richtlijnen
*   **Bron:** [Peninei Halakha - Shavuot (hoofdstuk 13)](https://ph.yhb.org.il/en/12-13-01/) t/m 12-13-15
*   **Stijl:** Volledige, onverkorte en verhalende vertalingen van de Engelse brontekst naar het Nederlands.
*   **Terminologie:** Cruciaal is het behoud van de Hebreeuwse/Joodse terminologie. Gebruik de Asjkenazische Nederlandse spelling:
    - Shavu'ot → **Sjavoe'ot**
    - Torah → **Thora**
    - Shabbat → **Sjabbat**
    - Hashem → **Hasjem**
    - Gemara → **Gemara**
    - Mishna → **Misjna**
    - Midrash → **Midrasj**
    - Zohar → **Zohar**
    - Matan Torah → **Matan Thora**
    - Sefirat Ha-omer → **Sefirat Ha-omer**
    - Yom Tov → **Jom Tov**
    - Kohen/Kohanim → **Kohen/Kohaniem**
    - Mitzva/Mitzvot → **Mitswa/Mitswot**
    - Shemot → **Sjemot**
    - Vayikra → **Wajikra**
    - Bamidbar → **Bamidbar**
    - Devarim → **Devariem**
    - Bereishit → **Bereisjiet**
    - Bikurim → **Biekoeriem**
*   **Nauwkeurigheid:** Geen samenvattingen; de volledige diepgang en alle citaten van de brontekst moeten behouden blijven.

## 4. Workflow Afspraken
1.  **Extractie:** Ophalen van de volledige Engelse tekst per sectie van de officiële website.
2.  **Vertaling:** Volledige Nederlandse vertaling met focus op terminologie en leesbaarheid.
3.  **Opslag:** Vertalingen worden als Markdown opgeslagen in `/translations/` (naamgeving: `12-13-XX_Titel.md`).
4.  **Publicatie:** De vertaling wordt direct omgezet naar een HTML-pagina in `/website/sections/ch13/`.
5.  **Index:** De hoofdpagina (`website/index.html`) bevat links naar alle 15 secties.

## 5. Structuur
- Alle 15 secties vallen onder hoofdstuk 13 (Sjavoe'ot) van boek 12 (Zemanim)
- URL-patroon bron: `https://ph.yhb.org.il/en/12-13-XX/`
- HTML-bestanden: `website/sections/ch13/XX_titel.html`
- CSS-pad vanuit sectiebestanden: `../../style.css`
- Index-pad vanuit sectiebestanden: `../../index.html`

## 6. HTML Template
```html
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Sectienummer]. [Titel] - Peninei Halakha: Sjavoe'ot</title>
    <link rel="stylesheet" href="../../style.css">
    <link href="https://fonts.googleapis.com/css2?family=Libre+Baskerville:wght@400;700&family=Source+Sans+Pro:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>
    <header>
        <div class="container">
            <h1>Peninei Halakha: Sjavoe'ot</h1>
            <p class="subtitle">Hoofdstuk 13: Sjavoe'ot</p>
        </div>
    </header>
    <main class="container">
        <a href="../../index.html" class="back-link">&larr; Terug naar overzicht</a>
        <article class="content-section">
            <h2>[Sectienummer]. [Sectietitel]</h2>
            <!-- inhoud -->
        </article>
        <nav class="section-navigation">
            <!-- prev/next links -->
        </nav>
    </main>
    <footer>
        <div class="container">
            <p>&copy; 2026 Sjavoe'ot Project - Peninei Halakha in het Nederlands</p>
        </div>
    </footer>
</body>
</html>
```

---
*Aangemaakt op: 3 april 2026. Gebaseerd op het Pesach project (PesachHalacha).*
