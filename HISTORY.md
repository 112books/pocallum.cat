# HISTORY — pocallum.cat

Registre de sessions de treball i canvis rellevants.

---

## 2027-01-02 (vespre) — Desplegament fallat per `ssh-keyscan`

- El desplegament del commit `f7ca1ab8` (només documentació) va fallar al pas d'rsync als 5 segons,
  sense cap missatge. Causa deduïda: `ssh-keyscan` no va connectar amb Dinahosting, els errors anaven
  a `/dev/null` i `bash -e` va avortar abans dels reintents d'rsync. Reexecutat, va passar.
- `deploy-prod.yml`: `ssh-keyscan` amb 3 reintents, `-T 15` i errors visibles (`a7daad48`).
- Pendent: `actions/checkout@v4` avisa que Node.js 20 està obsolet.

## 2027-01-02 — Auditoria amb `far`: CSP, imatges 404, sitemap i contrast

- **CSP (el més greu, no sortia com a tal a l'informe):** `style-src 'self'` bloquejava tots els
  `style=""`. El camp trampa anti-spam es veia a `/contacte/`, i es perdien el fons de les capçaleres
  de servei i de la 404. Afegit `style-src-attr 'unsafe-inline'` a `static/.htaccess` (`613592b7`).
- **404:** 3 pàgines de servei en castellà apuntaven a 6 imatges inexistents; ara fan servir les
  mateixes fotos que les catalanes.
- **Sitemap:** les taxonomies buides (`/es/equip/`, `/es/tags/`, amb noindex) ja no hi surten.
- **Accessibilitat** (`c61c5a0e`): grisos a `#808080` sense opacitat, text `#080808` sobre taronja,
  logo sense `aria-label` contradictori i camp de cerca etiquetat. `axe` a producció: 0 problemes
  crítics o greus a `/`, `/cerca/`, `/com-funciona/`, `/contacte/`, `/el-blog/` i `/qui-som/`.

**Pendent:** títols duplicats (sobretot fotos de galeria), LCP de `/cerca/` (3,7 s), Brotli
(Dinahosting), `404.html` serveix JPEG grans sense WebP (un de 3,9 MB), passar `far` de nou.
A `far`: «no hi ha WebP» és fals (`<picture>`) i el «falta CSP» no desa quina URL l'ha fet saltar.

---

## 2026-12-21 — Pipeline únic de propostes i client nou: Amanda Delfo (ABBA Golden Dream)

**🗂️ `clients/_index.md` — pipeline de propostes (tot en un sol lloc)**

- Fins ara hi havia dos controls que no es parlaven: la pestanya **Missatges** del dashboard
  (`/stats/`, leads del formulari amb estat `nou`/`llegit`/`fet`) i les fitxes de client al
  directori privat. Les consultes que arribaven per mail no entraven enlloc.
- `clients/_index.md` passa a ser el **pipeline únic**: totes les consultes amb origen, estat,
  pressupost, hores, propera acció i data. Dues taules (Obertes / Tancades), llegenda d'estats
  i regles de seguiment (respondre en < 24 h hàbils; primer toc als 3–4 dies; descartat als 15).
- El dashboard queda com a **bústia crua** del formulari: el `fet` només vol dir «ja ho he atès».
  El que entra pel formulari i val la pena es copia al pipeline el mateix dia.
- `clients/README.md` documenta el flux (registrar → `nou-client.sh` → pressupost → seguiment).

**👤 Client nou: Amanda Delfo / ABBA Golden Dream**

- Directori `clients/amanda-delfo/` amb fitxa, correus, pressupostos, full de ruta i control horari.
- Consulta per mail (2026-12-21): sessió d'estudi amb els **4 cantants** del grup tribut ABBA,
  amb vestuari d'escena i **sense fons blanc**, per a cartelleria, dossier i xarxes.
- Quatre versions de la proposta el mateix dia, cada una més afinada:
  - **v1** (descartada): 4 h a estudi, 40–50 finals, 1.800 € + IVA.
  - **v2** (descartada): dues opcions — digital color 1.600 € / analògic 1.950 €.
  - **v3** (descartada): tres camins — digital, analògic i sessió casual a l'exterior.
  - **v4** (actual): **escala per looks** i preus per tancar («millor pardal a la mà que cent
    volant»).
- **v4 — escala de looks** (cada bloc de 2 looks = 1,5 h de sessió; 4 individus + grup junts):

  | Looks | Sessió | Digital | Analògic |
  |---|---|---|---|
  | 2 | 1,5 h | 500 € | 650 € |
  | 4 | 3 h | 800 € | 1.000 € |
  | 6 | 4,5 h | 1.100 € | 1.350 € |

  Amb ~30 fotos digitals / ~20 analògiques per bloc de 2 looks. **Sessió extra a l'exterior
  +300 €** (cotxe d'època —cal trobar-lo—, parc, pont, lloc singular amb Barcelona al
  darrere). No inclou perruqueria ni maquillatge. Disponibilitat a partir de l'11 de gener.
- PDF v4 amb la marca: `clients/amanda-delfo/pressupostos/2026-12-21-proposta-abba-golden-dream.pdf`
  (+ HTML editable) — portada fosca, Syne/Chicago/IBM Plex, accent `#FF5500`, 4 pàgines,
  **sense tecnicismes**: nombre d'imatges i «TIFF + JPG (alta i baixa per a xarxes)», res de píxels.
- Plantejament: els 4 membres per separat i després el grup; vestuari i look com a
  protagonistes; fons segons els vestits (recomanació: blanc, pel joc posterior).
- Mail de resposta en esborrany (per enviar amb el PDF adjunt): respon les cinc preguntes
  del seu mail —durada, fotos, termini, llicència i **espai per canviar-se**— i demana les tres
  dades que falten: quants looks, referències visuals i dates a partir de l'11 de gener.
- **Espai per canviar-se:** l'estudi és just per a quatre; per canviar de vestuari, els espais
  de la Nau Bostik. No prometre cap camerino propi (corregit al PDF i a la fitxa).
- **ENVIAT el 2026-12-21** amb el PDF adjunt. Estat del pipeline: `pressupostat`. Seguiment
  marcat el 2026-12-29 (després de Nadal) i descartat automàtic el 2027-01-05 si no contesta.
- Text net per copiar del mail: `clients/amanda-delfo/correus/2026-12-21-mail-per-enviar.md`.
- Referència de preus que ja havíem fet servir: **Ciutat Flamenco 2026** (directe: 10 fotos
  200 € · galeria fins a 100, 350 €) i **Martí Osuna** (estudi analògic, 1.500 €).

**📌 Pipeline: Martí Osuna vençut**

- La propera acció del 19/11 ha caducat: queda marcat amb ⚠️ (darrer toc o descartat).

---

## 2026-11-23 (vespre) — La fitxa de Google alinea el web, i un formulari de tres camps

**📍 Fitxa de Google Business Profile**

- La fitxa ja existia (es va crear el 20/11), però el web deia una altra cosa. Alineat: la fitxa
  dins del `sameAs` del schema, l'horari del `OpeningHoursSpecification` de 09:00–20:00 a
  16:00–20:00 (el de la fitxa), i l'adreça de les quatre pàgines legals de «Ferran Turné, 16,
  08031» a «1-11, 08027».
- Paràmetre nou `googleBusiness` a `hugo.toml`. Ara apunta a Maps; quan tinguis l'enllaç
  «Comparteix» del perfil, es canvia aquest valor i prou.
- Secció nova a `docs/seo/AUDIT-2026-11-captacio-visites.md` amb les dades de la fitxa i les cinc
  coses que encara li falten (https, dates 2002/2010, fotos, ressenyes, publicacions).

**📝 Formulari de contacte**

- `/contacte/` obre ara amb **tres camps** (nom, email, què necessites) i un enllaç «Vull afinar
  el pressupost» que desplega el wizard de quatre passos. El wizard no s'ha tocat: és un formulari
  germà, amb ids propis (`q-*`) i el mateix endpoint.
- `formulari.php` desa `formulari: rapid|complet` al lead, i el correu de notificació només mostra
  els camps plens: amb el formulari ràpid arribaven cinc línies buides.
- Provat en viu contra el servidor: `{"ok":true}` en tots dos modes.

**📚 Documentació**

- `CLAUDE.md` actualitzat: el castellà ja no hi consta com a desactivat (actiu des del 21/11 i
  només a les pàgines comercials), el formulari nou a la taula d'stack, i «Castellà activat» fora
  de la llista de fora d'abast.

---
## 2026-11-22 (vespre) — Castellà complet, contingut nou i enllaçat intern

**🌍 Selector d'idiomes i menú ES**

- El selector mostra **sempre CA, EN i ES** a totes les pàgines; si una pàgina no té traducció,
  l'enllaç porta a la portada d'aquell idioma (mai un 404). Implementat amb Site.Sites i un mapa
  de traduccions.
- Menú ES amb rutes explícites i paràmetre no_lang al header i al footer: relLangURL generava
  /es/es/serveis/. translationKey afegit a portada, serveis, contacte i a les sis seccions.
- /es/ passa a usar la **plantilla de portada comuna** (index.es.html eliminat): hero, graella,
  serveis, obra, notícies i CTA com CA i EN. Fallback al català a notícies i obra.

**🧩 Seccions ES**

- content/es/{galeria,festivals,noticies,obra,qui-som,el-blog}/_index.md amb títol i text en
  castellà. Les plantilles de llistat (festivals, notícies, obra) fan fallback a ca si l'idioma no
  té contingut propi — mateix patró que ja feia la galeria.

**📝 Contingut nou**

- **Jazz, flamenc i circ** en CA, EN i ES (9 pàgines) amb FAQ i enllaçat creuat des de concerts i
  teatre-dansa.
- **Guia** «Què mira un programador de festival quan rep les fotos d'un grup» (CA + EN).
- **Pàgina «Com funciona»** en tres idiomes (/com-funciona/) amb FAQPage: 30-50 imatges, 72 h
  concert / 1 setmana book / festival al final, drets per escrit, bestreta 30%, desplaçament a part.

**🔗 Enllaçat intern**

- Cada fitxa de festival enllaça al servei de la seva disciplina (jazz, flamenc, circ, teatre,
  concerts o festivals i sales), en els tres idiomes.
- Dades de serveis i testimonis traduïdes (_es) i enllaços dels blocs cap a les pàgines ES.

**🐞 Correccions**

- main.js: les 8 frases rotatòries del hero només existien en CA i EN; afegides en ES.
- process-analytics.py: el català no porta prefix a les URLs i **no es comptava**; ara qualsevol
  ruta sense codi d'idioma compta com a ca. El gràfic d'idiomes de /stats/ ja és fiable.
- 16 enllaços interns morts (URLs velles de 9 Barris) i 2 falsos positius de /pagefind/.

**✅ Verificació**

- 878 pàgines: 0 títols buits, 0 enllaços interns trencats, hreflang complet amb x-default.
- Sitemaps: CA 533 · EN 279 · ES 22 — enviats a Search Console.
- main i develop sincronitzats i desplegats.

---

## 2026-11-22 — Castellà: pàgines de servei (fase 1)

**🌍 Idioma ES activat, només per serveis**

- `hugo.toml`: `languages.es` desactivat → **actiu**, amb menú propi que enllaça la galeria, els
  festivals, les notícies i el blog **en català** (URLs absolutes, perquè `relLangURL` no hi afegeixi
  el prefix `/es/` i generi 404).
- `i18n/es.yaml`: 180 línies, traducció completa (navegació, portada, CTAs, formulari de 4 passos,
  peu, legal, 404, cerca).
- `content/es/`: portada pròpia (`layouts/index.es.html`, 4 targetes de servei + CTA),
  `serveis/` amb **4 pàgines**: conciertos, teatro y danza, book actoral i festivales.
  Slugs amb paraula clau (`/es/serveis/fotografo-conciertos-barcelona/`) i `translationKey`
  compartit amb CA i EN → hreflang automàtic triple.
- `content/es/contacte/` (el formulari funciona en castellà) i `content/es/legal/` (3 pàgines
  resumides que enllacen a la versió catalana, que preval).
- `head.html`: `noindex` a les taxonomies buides (`/es/tags/`).
- `static/.htaccess`: **retirada** la regla que redirigia `/es/` a la portada — ara és una
  versió real del web.

**📍 NAP corregit**

- L'adreça real és **Carrer de Ferran Turné, 1-11, 08027 Barcelona** (La Sagrera), no la que hi
  havia (Ferrocarrils Catalans 2-14, 08020). Corregit al JSON-LD (`head.html`),
  a `/contacte/` CA i EN, i coordenades noves: **41.424277, 2.192916** (verificades a OSM).

**🔎 Recerca**

- Cap fotògraf individual publica tarifes; només les plataformes. Es manté «pressupost a mida».

**Pendent**: pàgines de jazz, flamenc i circ (CA+ES), guia informacional, i veure si `/es/` capta
tràfic en 2-3 mesos abans de traduir la resta.

---

## 2026-11-22 — Captació, bloc 1 i 2: galeria, títols i 301

**✅ Bloc 1 — tècnic (commits `a2c9eba0`, `fdda702c`, `ea6faed6`, + fix https)**

- **Fitxa de galeria** (`themes/pocallum/layouts/galeria/single.html`, nova): les 250 fitxes no
  mostraven **cap imatge** (la plantilla per defecte només pintava el títol). Ara: foto, data,
  servei, enllaç a la galeria i CTA a contacte. Les 152 amb `title: ""` generen títol i H1 propis.
- **`head.html`**: títol i meta description propis per tipus `galeria` (data completa) i per a
  les pàgines de taxonomia. El sufix «— Pocallum» s'omet si el títol passa de 68 caràcters.
- **Descriptions genèriques**: de 661 pàgines a 217.
- **CTA** (`partials/cta-band.html`, nou): sota la graella de la galeria i a cada fitxa de festival.
- **301** (`static/.htaccess`): `/servicios-fotograficos/`, `/servees-fotografics-2/*`,
  `/bienvenidos-pocallum/`, `/node/*/track`, `/content`, `/es` → destinacions absolutes https.
  Verificat en viu. `/blog/` **no** es pot redirigir (el serveix el vhost del blog): resolt traient
  el `Disallow` de `robots.txt` perquè Google llegeixi el canonical.

**✅ Bloc 2 — on-page (commit `adcb22c9`)**

- Títols de les 10 pàgines de servei en CA i EN amb «fotògraf/fotógrafo» + Barcelona.
- H1 de `/serveis/` → «Serveis fotogràfics a Barcelona»; títol de `/galeria/` amb context.

**🔎 Recerca**

- **Preus**: cap fotògraf individual publica tarifes (3 de 4 competidors no en diuen res; un diu
  «depèn del format»). Només les plataformes. Es manté el «pressupost a mida».
- **Adreça**: Nau Bostik és al barri de **La Sagrera** (districte de Sant Andreu, segons l'Ajuntament).
  El GBP l'ha de mostrar així.

**Pendent**: castellà de les pàgines de servei, pàgines de jazz/flamenc/circ, buidar Varnish.

---

## 2026-11-20 — Sincronització + auditoria de captació de clients

**🔄 Sync amb el remot**
- `git pull --ff-only`: `main` 79dfcda1 → 196b6ca0 (6 commits, només analytics), `develop` 8da3965e → 8c21969b (76 commits). Arbre net, cap conflicte ni stash.

**📊 Auditoria de captació — `docs/seo/AUDIT-2026-11-captacio-visites.md`**
- Dades reals de GoatCounter (8/5/2026 → 19/11/2026, 194 dies): **2.013 visites**, ~10/dia, ~310/mes i **plana** (257→365→310). 42 s de mitjana al lloc. **6 formularis enviats** en tot el període. 59 visites a `/contacte/`.
- Referents: directe 2.366, **Google 301 (15%)**, Instagram 136, **ChatGPT 57**, Facebook 32, translate.goog 30, blog 22.
- Pàgines: `/` 597, `/galeria` 224, `/festivals` 104, `/serveis` 82, guia d'exposicions 48 + 53 (EN), `/serveis/books-per-actors` 32.
- **Prova de SERP** (DuckDuckGo, 10 cerques d'intent comercial, 20/11): només `fotògraf de dansa Barcelona` (#2). Zero per concerts, teatre, book actoral, jazz, flamenc, circ, festivals.
- Competidors que hi surten: Nuria Aguadé, Daniel López Art, Mattia Sedda, Muse Estudio, Carles Cardelús, Abel Jurado, Pep Casadevall. Tots amb **landing page en castellà** i la paraula «fotógrafo» al `title`.
- **Diagnòstic**: el coll d'ampolla no és tècnic (TTFB 50-80 ms, schema i hreflang correctes) sinó de distribució i idioma. Ordre d'impacte: GBP → castellà → 4 pàgines de servei que falten (jazz, flamenc, circ, com funciona/preu) → jus del blog → galeria com a pàgina de conversió.
- Defectes trobats: **152 fitxes de galeria amb `<title>` i `<h1>` buits** (`title: ""`), **661 de 856 pàgines amb la mateixa meta description** genèrica, `/blog/` duplicat i blocat a robots, 404 heredats de WordPress amb tràfic, i el bug de `//contacte/`.

**🔧 Correcció — fallback del formulari de contacte**
- `themes/pocallum/layouts/contacte/list.html:341`: `'/{{ .Site.LanguagePrefix }}/contacte/'` generava `//contacte/` (domini inexistent) quan el formulari no tenia `action`. Ara `{{ "contacte/" | relLangURL }}` → `/contacte/`.

**Notes**
- Accions que depenen de decisions de Joan (no aplicades): crear el Google Business Profile (pendent des del juny), decidir si s'activa el castellà, i si es publica una pàgina de preus/franja.

---

## 2026-11-18 — 40 Anys de Blues: presentació i llibre a la venda

**📘 Pàgina d'obra actualitzada — `/obra/40-anys-blues/` (CA + EN)**
- Tret `en_preparacio: true`: ja no surt el badge «En preparació» ni a la fitxa ni a la graella.
- `web: https://40anysblues.112books.eu` + `cta: "Web del projecte"` → botó «Web del projecte →» a la fitxa (nou paràmetre `cta` a `obra/single.html`; si no hi és, es manté «Veure a {editorial}»).
- `enllac_intern: true` → la targeta de `/obra/` continua portant a la fitxa explicativa, no al web extern. Nou paràmetre a `obra/list.html`: la targeta només és externa si l'obra no té fitxa (`and (not $prep) (not $intern) .Params.web`). Les altres 21 obres segueixen enllaçant fora.
- Text nou al cos: presentació el **6 de novembre del 2026**, [vídeo resum a YouTube](https://www.youtube.com/watch?v=7_6aDeOZyhQ) i enllaç per comprar el llibre i veure tot el projecte (músics, història i temples) a 40anysblues.112books.eu.
- `date: 2026-11-06` (abans 2026-12-01, data futura): la fitxa s'ordena per la data de presentació.

**🖼️ Portada — la definitiva**
- La coberta bona és la que publica el web del projecte: `40anysblues.112books.eu/llibres/40anysbluesbarcelona.png` (855×1209; també n'hi ha una versió webp de 800×1131). Convertida a `static/images/obra/40-anys-de-blues-a-barcelona.jpg` (JPEG q92, 177 KB) perquè serveixi també com a `og:image` a qualsevol plataforma.
- La imatge anterior (`40-anys-blues.png` i el PNG de 931×1280 de la fitxa de producte de 112books) **no** és el disseny definitiu: comparades, difereixen clarament (RMSE 62/255). El PNG no definitiu introduït el mateix dia s'esborra del repo.
- Com que la portada surt del camp `image`, queda actualitzada a la fitxa `/obra/40-anys-blues/`, a la graella de `/obra/`, a la tira d'obra de la portada i a `og:image`/`twitter:image`.

**📐 Fitxa de l'obra: amplada de la portada**
- `.obra-single` era un grid de `160px 1fr` però s'aplicava a l'article, que només té un fill (`.obra-single__layout`): la portada quedava clavada a 160 px.
- Ara el grid viu a `.obra-single__layout`: `clamp(220px, 34vw, 440px)` + `minmax(0, 1fr)`, `align-items: start` i gap fluid. A `max-width: 768px` passa a una columna amb la portada a 280 px màxim.

**📰 Notícia de la publicació — `/noticies/2026-11-40-anys-de-blues/` (CA + EN)**
- Crònica curta de la publicació: fitxa del llibre (150 retrats analògics), presentació del 6 de novembre al Centre Cultural Collblanc – La Torrassa, vídeo de Bad Music Blues, preu (38 € / 33 € socis SBB), data d'edició i enllaç a 40anysblues.112books.eu per comprar-lo o veure el projecte.
- Crèdits tècnics al capdavant: mig format (Hasselblad 500CM) i gran format (Horseman 8×10"), revelat manual al laboratori de Llumàtics, digitalitzat i editat per Joan Linux, edició a 112Books.eu.
- Enllaços d'autor: [Manolo Poy](https://www.112books.eu/autors/manuel-lopez-poy/), [David Moreu](https://davidmoreu.com) i [Joan Linux](https://about.pocallum.cat/).
- **Vídeo incrustat** amb iframe de `www.youtube-nocookie.com/embed/7_6aDeOZyhQ` (sense galetes fins que es reprodueix) dins un `.video-embed` 16:9 (CSS nou a `main.css`), amb `loading="lazy"`.
- **CSP ampliada:** `frame-src` ara inclou `https://www.youtube-nocookie.com` a `static/.htaccess` (producció) i a `static/_headers` (referència GitHub Pages). Sense això el navegador bloquejava l'iframe en silenci.
- Imatge de capçalera composta expressament: `static/images/noticies/40-anys-de-blues-llibre.jpg` (1920×1080, fons fosc amb la coberta centrada) + variants `.webp`, `-800.webp` i `-1600.webp` per `partials/picture.html`. Una coberta vertical dins l'hero de 62 vh i dins les targetes 16/9 es retallava massa; així es veu sencera a tots dos llocs.

**🛒 `Preses Falses`
- `web` ara apunta a la fitxa de producte `112books.eu/product/preses-falses-40-anys-de-blues-a-barcelona/` (l'antic `112books.eu/preses-falses` servia un PNG solt, no una pàgina).
- `cta: "Comprar el llibre"` / `"Buy the book"` via el paràmetre `cta` de la fitxa.

**🤖 `static/llms.txt`**
- Afegit el títol a les publicacions (seccions CA i EN): *40 Anys de Blues a Barcelona* (2026, 112books.eu), edició definitiva del projecte.

---

## 2026-11-16 — Clients: directori privat per client

**🗂️ `clients/` — repositori privat (fora del repo públic)**
- Un directori per client amb cinc documents: `fitxa.md` (contacte i perfil), `correus.md` (registre de mails), `pressupostos.md`, `full-de-ruta.md` i `control-horari.md`, més `correus/`, `pressupostos/` i `adjunts/`.
- Plantilles a `clients/_plantilles/` i script `clients/_scripts/nou-client.sh` per crear-ne de nous.
- `clients/` afegit al `.gitignore` del repo de pocallum.cat; el directori és un repositori git propi (com `ressona-docs`).

**👤 Primer client: Martí Osuna (management de Judit Garuz)**
- `clients/marti-osuna/`: fitxa completa, mail rebut registrat, concepte creatiu (B/N analògic, Hasselblad 6x6 + Leica, 4 h a la Nau Bostik, 3–4 looks), full de ruta i pressupost.
- Proposta: **1.500 € + IVA**, un sol escenari. Perruqueria i maquillatge a càrrec del client, 35–40 imatges finals i llicència de 2 anys.
- PDF corporatiu generat amb WeasyPrint (HTML + Syne/Chicago/IBM Plex, portada fosca): `clients/marti-osuna/pressupostos/2026-11-16-proposta-catwalk.pdf`.
- Resposta enviada el 2026-11-16 amb disponibilitat (18/11 o setmana del 23–27) i el PDF adjunt.
- Temps: 2 h registrades a `.taques/pocallum.cat/2026-11-16.md` amb el tag `[marti-osuna]`.

**🔧 Eines**
- Flux de PDF documentat a `clients/README.md`: `weasyprint` amb `XDG_CACHE_HOME` temporal i tipografies del repo.
- `.gitignore`: `clients/` exclòs del repo públic.

---

## 2026-11-09 — Imatges trencades a serveis i a la notícia 112 Revelats

**🖼️ Rutes antigues amb `%20` — commit `5fd337d8`**
- Les fotos de galeria es van renombrar (espais → guions) però algunes pàgines de serveis encara apuntaven als noms antics → 404.
- `content/ca/serveis/books-per-actors.md`: 6 rutes (Adrià Bernal, Ariadna, Tierry Torniquet, Majo, Hoochie Coochie, Kimberly Boldewijn).
- `content/ca/serveis/books-artistics.md`: 5 rutes (Koko C, Nadia Otshudi, Berta Corts, Aixhia, Hoochie Coochie).
- `content/en/serveis/artistic-portfolios.md`: 1 ruta (Berta Corts).

**🧩 `picture.html` i PNG — commit `fix: picture.html accepta png…`**
- El partial `themes/pocallum/layouts/partials/picture.html` només treia `.jpg/.jpeg` per derivar els WebP; amb PNG generava `112-revelats.png-800.webp` (404). Amb `<picture>` el navegador **no fa fallback** al `<img>` → imatge en blanc a 34 pàgines (llistat de notícies i relacionades).
- Regex ampliada a `(jpg|jpeg|png)` i generats `static/images/noticies/112-revelats{,-800,-1600}.webp` amb `magick` (q85, `800x>` / `1600x>`), mateixos paràmetres que l'script.

**✅ Verificació**
- Escaneig de tot `public/` (846 pàgines, sense `/stats/` ni `/admin/`): 1.422 refs d'imatge úniques, 0 trencades. Comprovat en viu a producció després del deploy: 1.422 × 200.

**Notes**
- `scripts/convert-images.sh` només accepta JPG → per a PNG nous cal generar els WebP a mà o adaptar l'script.
- Encara queda un fitxer amb espais: `static/images/serveis/concerts/2025-07-05- LM6- Foma800@1600 - Avishai Cohen - 0014.jpg` (funciona; referenciat a `concerts.md` i `live-music.md`). Si es renombra, actualitzar les dues rutes.

---

## 2026-10-30 — Guia d'exposicions: títol, festival Panoràmic i tags

**📰 Guia d'exposicions, Festivals i espais fotogràfics a Barcelona**
- `content/ca/noticies/guia-exposicions-espais-fotografics-barcelona.md` i `content/en/noticies/photo-exhibitions-spaces-barcelona-guide.md`: títol actualitzat per incloure Festivals; entrada de Panoràmic (Granollers) apuntant ara a l'URL canònic https://festivalpanoramic.cat (abans panoramicgranollers.cat).
- Tags ampliats a ambdues versions: festivals, arts visuals/visual arts, cultura visual/visual culture, tallers/workshops, conferències/conferences, xerrades/talks (més els existents).
- Build Hugo verificat sense errors; canvis commitats i pujats a `main` (deploy automàtic a producció).

---

## 2026-10-27 — Ciutat Flamenco 2026: fitxa, notícia i galeria

**🎭 Fitxa del festival — commit `7aeef75a`**
- `content/{ca,en}/festivals/ciutat-flamenco-barcelona.md`: `anys: "2025 – 2026"`, `date: 2026-10-24`, secció nova «2026: hi hem tornat» (majoria d'espectacles vistos: Nau Bostik, SAT!, Ateneu Popular de Nou Barris, Tradicionàrius) i 6 enllaços nous a les cròniques del blog.

**📰 Notícia `2026-10-ciutat-flamenco-2026` (CA+EN) — mateix commit**
- Destaca Ana Morales («Más que baile», 22/10, SAT!) i Jordi Latorre («Después del diluvio electrónico», 23/10), amb foto, vídeo Vimeo (`vimeo-embed`), fitxa artística i enllaç a la crònica. La resta (Esperanza Garrido, Districte Flamenco, Ciutat Batalla, Yoel Vargas) en llista breu.
- Imatges copiades del repo local del blog (`../blog.pocallum.cat/static/media/`) a `static/images/noticies/2026-10-ciutat-flamenco/` amb noms descriptius. No fixada (`pinned`).
- El web ciutatflamenco.com retorna 403 a curl → a l'EN s'enllacen les pàgines `/ca/` del festival (les `/en/` no s'han pogut verificar).

**🖼️ Galeria — commits `ee6c93e1`, `184d88cb`, `d02ac6ac`, `ddd8194b`**
- 5 fotos principals dels posts del blog (Esperanza Garrido, Ana Morales, Jordi Latorre, Ciutat Batalla, Yoel Vargas) + 6 de Districte Flamenco (2 per artista: Daniela Martín Heras, Adrián Gómez, Marina Walpercin). Totes `servei: "cultura"`, prefix `ciutat-flamenco-2026-`.
- Les fotos de «Cara A y Cara B» d'Adrián Gómez mostren la ballarina **Lucía Fernández** → títol: «Lucía Fernández a «Cara A y Cara B», d'Adrián Gómez».
- La foto genèrica de Districte Flamenco es va treure de la galeria (sobrava amb les 2 per artista); continua a la notícia (còpia pròpia).
- Districte Flamenco datat el **18/10** (diumenge, segons la crònica), encara que alguns fitxers originals deien 19.

**Nota:** l'script `scripts/convert-images.sh` només accepta un fitxer per crida → cal un bucle per a diverses imatges.

---

## 2026-10-21 — Propostes i missatges per als artistes del Ciutat Flamenco 2026

**📄 Documents de venda de fotografies — `docs/artistes/ciutat-flamenco-2026/`**
- Nova carpeta amb `_plantilla-ca.md` (text definitiu de Joan) i `_plantilla-es.md`, `_build.py` que genera MD + PDF (pandoc + WeasyPrint: Syne, IBM Plex, Chicago, accent #FF5500) i `missatges/`.
- Quatre documents: Adrián Gómez («Cara A y Cara B»), Daniela Martín Heras («A la sombra de un poeta»), Marina Walpercin («De tu libertad») i Esperanza Garrido («Firmamento»). Tots el 18/10/2026 a la Nau Bostik (Ciutat Flamenco, Taller de Músics).
- Condicions: 200 € (10 fotografies editades) i 350 € (fins a 100). Previsualització en galeria privada de Google Fotos a 1.000 px; l'alta resolució només amb l'opció confirmada. IVA no inclòs. Signatura amb el malnom «Pocallum» i https://pocallum.cat.
- Versió castellana completa per a Adrián (`adrian-gomez-es.md` / `.pdf`).

**💬 Missatges per Instagram — `missatges/`**
- Text pla (sense markdown) i per sota de 1.000 caràcters, el límit d'Instagram.
- To càlid per a Marina Walpercin (ella havia escrit primer); to formal amb vós per a la resta, que és contacte a porta freda i no hi ha confiança.
- Versió castellana del DM i del peu de foto per a Adrián.
- Cada missatge enllaça el passi de l'actuació al blog: post de *Districte Flamenco* (els tres primers) i post de *Firmamento*.
- Correcció preparada per a Marina Walpercin (`missatges/marina-walpercin-correccio.md`): el DM que se li va enviar deia 50 fotografies i l'opció de 200 € és de 10.
- Missatges enviats als quatre artistes el 21/10. Creat `seguiment.md` amb l'estat de cada conversa i el flux a seguir si algú compra.

**Decidit:** l'opció de 200 € és de **10 fotografies editades** (confirmat). Queda pendent aclarir-ho amb Marina Walpercin, que va rebre un missatge amb 50.

---

## 2026-09-21 — Eliminació workflow update-blog-stats obsolet

**Diagnosi i neteja — commit `b28c9d7`**
- El workflow "Update Blog Stats" fallava cada dilluns amb 404 al cridar `https://blog.pocallum.cat/wp-json/wp/v2/posts`. Causa arrel: el blog va ser migrat a Hugo estàtic i ja no hi ha cap API de WordPress.
- A més, el workflow intentava escriure a `content/ca/blog/` i `content/en/blog/`, paths que no existeixen (la landing del blog viu a `content/ca/el-blog/`).
- Eliminats `.github/workflows/update-blog-stats.yml` i `scripts/update-blog-stats.py` — sense utilitat futura.

---

## 2026-09-17 (migdia) — Accessibilitat WCAG arreglada + visites per dia de la setmana al dashboard

**♿ Accessibilitat: 0 controls sense nom accessible — commit `a70cd580`**
- L'auditoria externa donava 79/100 amb dos fails WCAG 2.2 AA: 4 enllaços sense nom accessible i 4 amb text genèric. Eren els mateixos 4: les imatges-enllaç de les targetes de notícies de la portada i l'email ofuscat del peu.
- Fix: `aria-label` amb el títol a l'enllaç d'imatge de `index.html`; text de reserva dins `<span data-contact-text>` a tots els enllaços d'email ofuscat buits (peu, contacte ×2, avis legal CA/EN, privacitat CA/EN) — el JS substitueix el span per l'email real, sense JS hi ha nom accessible i l'adreça no es filtra als scrapers.
- Creades les claus i18n `contact_email_label` / `contact_tel_label`. Corregit també `renderBars` del dashboard (max calculat sobre tots els items, no el primer).
- Verificat amb parser propi: 0 enllaços sense nom a portada, contacte, legal, notícies i EN; el desxiframent JS segueix funcionant.

**📊 Dashboard: bloc «Visites per dia de la setmana» — commit `7bf58a4d`**
- Nova secció a la pestanya Temporal, sota la gràfica: barres Dilluns→Diumenge amb el percentatge sobre el total del període sempre visible, més línia de resum («Dia amb més impacte: X (N% de les visites)»).
- Reacciona al període seleccionat (7d/30d/3m/1a), calculat al client des de `hits_by_day` — sense canvis al pipeline d'analytics.
- Verificat en navegador (bypass del login via CDP): ordre, percentatges i amplades correctes.

**🖼️ Galeria: 2 retrats de Kaori — commit `5df71ef4`**
- `Kaori-2011-IMG_0850.jpg` (2011-08-03, apaïsada) i `Kaori-2016-IMG_4278.jpg` (2016-06-28, vertical) de l'escriptori → `static/images/galeria/` amb la convenció de data-EXIF + nom, pipeline WebP (800/1600), i dues entrades `servei: "artistes"` a `content/ca/galeria/`. Detalls i variants webp verificats en viu (200).
- Nota: el grid de la galeria fa shuffle aleatori (Fisher-Yates, `js-shuffle` de main.js) en UNA sola pàgina sense paginació — les dues fotos hi són sempre, només canvia la posició a cada càrrega.
- L'auditoria d'accessibilitat que encara marcava 4 fails era una còpia caché de Varnish: verificat amb parser propi contra la variant edge que serveix el test — 58 controls, 0 sense nom. L'HTML en viu (last-modified del deploy) ja porta `aria-label` a les imatges de notícies i el span de reserva als emails ofuscat.

## 2026-09-17 (tarda) — Miniatures CMS arreglades + pestanya Missatges al dashboard

Sessió de continuïtat. Dos blocs: fix de les miniatures del CMS Sveltia a `/admin/` i nova pestanya "Missatges" al dashboard de `/stats/` que llegeix el registre de leads del formulari.

- **Miniatures CMS — causa arrel:** els camps `image:` del contingut apunten a `/images/...`, però el `config.yml` de Sveltia tenia `media_folder: "static/media"` / `public_folder: "/media"` → els fitxers carregats pel CMS i els resolts pel lloc no es trobaven → cap miniatura als llistats. Fix: alinear a la ubicació real — `media_folder: "static/images"`, `public_folder: "/images"` (els hints CA/EN dels camps d'imatge també actualitzats de `/media/` a `/images/`). Com que la CSP de `/admin/` ja permetia `*.githubusercontent.com`, les miniatures es carreguen de GitHub directament. Commit `f8d1a75`.
- **Pestanya Missatges a `/stats/`:** nova pestanya que llista els leads del formulari (nous/llegits/fets) amb botó per marcar-los com a llegits, tot sense sortir del dashboard. El login del dashboard guarda la contrasenya a `sessionStorage` i s'envia com a `X-Auth-Token`.
- **Endpoint privat `static/missatges.php`:** GET llista els leads (parseja frontmatter + `_cos`, ordena per data desc, comptador de nous), POST marca `llegit`/`fet` modificant la línia `estat:` al fitxer. Auth server-side estricta, rate-limit 20/h per IP, headers no-store contra la cache de Dinahosting.
- **Auth sense secret extra:** l'endpoint accepta com a token la dues vegades sha256 de la contrasenya del dashboard; el servidor en guarda el hash públic (`hash_equals`), inútil per preimatge. Ambdues capes (server-side 401 + client-side al dashboard) usen la mateixa contrasenya.
- **Trags de producció resolts sobre la marxa:**
  - Dinahosting/PHP-FPM **no** exposa `Authorization` a `$_SERVER` → capçalera custom `X-Auth-Token` (commit `195364b`).
  - Els fitxers de leads es diuen `data-YYYYMMDD-HHMMSS-slug.md` → la cerca per prefix de nom del fitxer fallava; ara cada MD es parseja i es cerca pel frontmatter `id:` (commit `5779c21`).
- **Verificació end-to-end a producció:** 401 sense token, 401 amb el hash sol (cal la contrasenya real), 200 + llista de leads amb token, POST `llegit` 200 i fitxer actualitzat. Token de prova esborrat, `pwHash` real restaurat, lead de prova i fitxers de rate-limit netejats del servidor.
- **Config secrets al servidor:** `~/leads/.control/.missatges-token-hash` (mode 660) conté el `pwHash` — és l'única credencial que necessita l'endpoint, i és pública sense risc (preimage resistance).
- **Canvi d'uploads CMS pels editors:** els fitxers pujats des de `/admin/` ara van a `static/images/` (no a `/media/`).
- Commits: `f8d1a75`, `195364b`, `5779c21`.

---

## 2026-09-17 (vespre) — Fix: estils del dashboard `/stats/` no carregaven (CSP)

El dashboard es veia sense estils. Causa: en moure'l de `/admin/` a `/stats/` (commit `84a296c`) va quedar sota la **CSP global estricta** del site (`style-src 'self'`), que bloqueja els 2 blocs `<style>` inline de `index.html`; i `script-src` no permetia `cdn.jsdelivr.net`, que és on es carrega **Chart.js** → gràfiques trencades. Abans vivia a `/admin/`, que té un `.htaccess` propi amb CSP ampliada.

- **Fix:** creat `static/stats/.htaccess` que fa `Header unset Content-Security-Policy` + `Header set` amb una CSP específica per al directori (mateix patró que `/admin/.htaccess`):
  - `style-src 'self' 'unsafe-inline'` → permet els blocs d'estil inline del dashboard.
  - `script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net` → permet Chart.js i els scripts inline.
  - `connect-src 'self' *.goatcounter.com https://raw.githubusercontent.com` → API en viu de GoatCounter + fallback de `analytics.json`.
  - `font-src 'self'`, `img-src 'self' data:`.
- **Verificació:** build local OK (`public/stats/.htaccess` present); deploy `deploy-prod.yml` ✓ 43s; header CSP nou servit a producció per a totes les variants de compressió (`identity`/`gzip`, `age: 0`). El primer curl tornava la CSP vella pel caché edge de Varnish, que es refresca sol.
- Commit `56b0158`.

**Sync i neteja (canvis fets des de fora):** `git pull --ff-only` va incorporar 6 commits externs (accessibilitat WCAG, retrats de Kaori a la galeria, visites per dia de la setmana al dashboard). `develop` fusionada amb `main` i pujada (arbre idèntic). Esborrada la branca `feat/comunicacio-narrativa` (ja totalment fusionada i eliminada al remot) i el seu worktree; tret el **gitlink accidental** `.worktrees/feat-comunicacio-narrativa` que estava versionat tot i haver-hi `.worktrees/` al `.gitignore` (commit `01ee24c`).

---

## 2026-09-17 — Formulari de contacte propi (fi de Formspree)

Sessió llarga. El wizard de `/contacte/` deixa d'enviar a Formspree i passa a l'endpoint propi `static/formulari.php`, allotjat a Dinahosting. Resposta JSON `{ok:bool}`, filtres anti-spam en capes (honeypot, `_ts` ≥4 s, rate-limit 5/60 min per IP, validació email + dominis temporals + heurística URLs), registre de leads en Markdown a `~/leads/` i notificació per mail. Aprovació explícita de l'usuari: leads al servidor, sense tercers, casella de consentiment no premarcada (obligatòria), retenció 24 mesos, finalitat només contacte directe.

- **Risc trobat:** el proxy de Dinahosting cacheja respostes POST per URL — primeres proves amb `formulari.php` retornaven sempre el mateix `{ok:true}` del cau. Resolt amb headers `no-store`/`no-cache`/`must-revalidate` + `Pragma: no-cache` (al PHP i al `.htaccess` dins `<FilesMatch formulari\.php$>`).
- **Incident 500:** un `</IfModule>` sobrant al `.htaccess` va provocar 500 a totes les peticions del formulari (log: `<IfModule> without matching section`). Corregit, verificat end-to-end: 422 sense consentiment, 200 silenciós (honeypot/temporal), 200 + registre `.md` per enviament real. Lleads de prova netejats del servidor.
- **Legals:** `privacitat.md` i `cookies.md` (CA+EN) actualitzats — endpoint propi, retenció 24 mesos, finalitat clara, sense Tally.so ni tercers.
- **Docs:** `CLAUDE.md`, `AGENTS.md`/`AGENTS.en.md` i `MIGRACIO-DINAHOSTING.md` actualitzats (nova secció "Formulari de contacte (leads)").
- Nota: durant les proves es van enviar 2 correus reals a `hola@pocallum.cat` (subject "Nou pressupost — pocallum.cat", Reply-To dels tests) — descartables.

---

## PENDENT — Llegibilitat resultats de cerca (anotat 17/09/2026)

Als resultats de la cerca (Pagefind) cal posar un **fons semi-transparent** perquè es llegeixin bé sobre el fons de la pàgina, amb **marges dret i esquerra**.

- Espera aprovació explícita del disseny abans d'implementar (regla del projecte).

---

## PENDENT — Notícia festivals (anotat 16/09/2026)

Escriure una/unes notícia nova al web amb els concerts coberts de:

- **MASiMAS Balkan Reunion** (Festival MASiMAS 2026)
- **Recordant el Paral·lel** (Merche Mar Emporium / Parallel 62)

**✔ FET (16/09/2026):** `content/ca/noticies/2026-07-masimas-balkan-reunion.md` + `content/en/` i `content/ca/noticies/2026-09-el-parallel-oblidat.md` + `content/en/` creats.

---

## 2026-09-16 (tarda) — Cerca trencada per la CSP, auditoria de seguretat i neteja del servidor

**🔍 Cerca (`/cerca/`) no trobava res — causa arrel: CSP sense `'wasm-unsafe-eval'`**
- Símptoma: la UI de Pagefind es queda penjada a «Cercant…» per sempre, 0 resultats. Reproduït en producció i en local (Chrome headless + CDP).
- Diagnosi: el worker de Pagefind (`/pagefind/pagefind-worker.js`) fa `WebAssembly.instantiate()` del seu índex; la CSP del `.htaccess` no permetia WASM → `CompileError` dins el worker (invisible a la UI, que fa polling infinit). L'índex sempre ha estat ben desplegat (495 pàgines ca + 259 en).
- Fix: `'wasm-unsafe-eval'` afegit a `script-src` a `static/.htaccess` (font de veritat, desplegada per rsync) i al `~/www/.htaccess` del servidor (ja en viu). `static/_headers` (referència GH Pages) sincronitzat.
- **Lliçó edge cache**: Dinahosting té un caché edge per variant de compressió que servia els fitxers `immutable` amb la CSP VELLA encara que l'origin ja la tenia nova (curl sense `Accept-Encoding` → CSP nova; amb `gzip/br` → CSP vella, `age:` creixent). Sense purga HTTP (PURGE→405, BAN→501). **Cal buidar el caché des del panell de Dinahosting.**
- Prevenció: fitxers de `/pagefind/` (noms estables: `pagefind.js`, `pagefind-worker.js`, `wasm.*.pagefind`, `*.pf_meta|pf_fragment|pf_index`, `pagefind-entry.json`) ara amb `Cache-Control: public, max-age=3600` en comptes d'`immutable` 1 any (regla `FilesMatch` específica DESPRÉS de la general css/js per sobreescrivir-la). Els css/js amb hash del tema segueixen immutable.
- **✔ Resolt (16/09, tarda):** purga del caché Varnish feta des del panell de Dinahosting (l'edge és **Varnish**, preset «WordPress», TTL 15 min — gestionable a Administració del domini → caché). Commit `54848d1` desplegat (deploy ✓ 36s) i **verificació final en producció** amb navegador verge: «96 resultats trobats per jazz». L'entry.json i els pf_meta coincideixen post-deploy. Visitants que hagin usat la cerca durant el període trencat tenen el worker a la caché `immutable` del navegador → un refresh fort un cop; a partir d'ara ja no passa (cache 1h).

**🔒 Header injection (CRLF) al formulari — commit `4be5c46`**
- El camp `nom` entrava a la capçalera `Reply-To` sense netejar `\r\n` →possible injectar capçaleres (probablement explotable per spam). Test en viu amb `\r\nBcc:` retornava 200.
- Fix a `static/formulari.php`: funció `h()` (elimina `\r`, `\n`, `\0`) aplicada a tots els camps que van a capçaleres (`subject`, `to`, `From`, `Reply-To`). `php -l` OK, desplegat i retestejat.

**📧 Ofuscació d'email completada — commit `936c8b2`**
- Eliminat tot l'email en clar del build: FAQ de serveis (CA+EN, prosa + JSON-LD), avis legal i privacitat (CA+EN), notícies (CA+EN), `contacte/_index.md` (filtrava a l'RSS global), fallback JS del wizard (`mailto:` literal → redirecció a `/contacte/`).
- `main.js` refinat: el desxifrador `[data-contact]` només omple `textContent` si hi ha `[data-contact-text]` o element buit.

**🧹 `~/arxiu-imatges` esborrat (2,3 GB)**
- Baixat via rsync per revisar-lo (antic `wp-content/uploads` 2010–2026), confirmat amb el propietari i esborrat del servidor i de local. `~/www` (2 GB) intacte.

**🛡️ Auditoria de seguretat externa: 100/100, grau A**
- Headers (CSP, HSTS, XFO, nosniff, Referrer-Policy, Permissions-Policy), TLS 1.3, redirect HTTPS, fitxers sensibles inaccessibles: tot PASS.
- Queden pendents d'accessibilitat de la mateixa auditoria: **4 controls sense nom accessible** i **4 enllaços amb text genèric** (WCAG 2.2 AA).
- Troballes pròpies pendents de decidir: `/admin/` (Sveltia CMS) públic amb `config.yml` exposat (sense secrets — el PAT viu al navegador); residuals a la CSP (`frame-src tally.so` sense ús, `connect-src`/`img-src` de vimeo — vimeo sí que s'usa a notícies via iframe de `player.vimeo.com`); `formulari.php` sense rate-limit ni CSRF (mitigat pel honeypot).

**CMS operatiu:** `https://pocallum.cat/admin/` amb Sveltia + PAT fine-grained de GitHub (Contents RW) — verificat funcionant.

---

## 2026-09-16 — Landing del blog a /el-blog/, GA4 for a, humans.txt i robots.txt

**Landing del blog /blog/ → /el-blog/**
- La pàgina de presentació del blog es mou de `/blog/` a `/el-blog/` (CA + EN) — commit `db0ac79`.
- El directori del layout s'ha de dir EXACTAMENT com la secció: `themes/pocallum/layouts/blog/` → `themes/pocallum/layouts/el-blog/`. El camp `layout:` del frontmatter no és suficient.
- Menús (CA + EN) actualitzats a `/el-blog/`. `/blog/` ara es bloqueja a `robots.txt` (`Disallow: /blog/`).

**Google Analytics 4 eliminat — commit `84c074d`**
- Fora `ga4Id = "G-ZV007Q0CKG"` (GA4 cross-domain amb blog) de `hugo.toml` i tot el bloc `{{ with .Site.Params.ga4Id }}...{{ end }}` de `themes/pocallum/layouts/partials/head.html` (línies 296-307).
- Motiu: era codi mort — el CSP de `static/.htaccess` no inclou `googletagmanager.com` i Brave el bloqueja de sèrie. GoatCounter (pròpies estadístiques) es manté.

**humans.txt actualitzat — commit `cba96c2`**
- `Technology: GitHub Pages` → `Dinahosting`; `Last update: 2026-05` → `2026-09`.

**⚠️ robots.txt: el controla el panell de Dinahosting, NO el rsync**
- El rsync puja `static/robots.txt` al docroot, però el **SEO Toolkit del panell** el regenera/sobreescriu amb `User-agent: *` (o el contingut del seu camp).
- Evidència: marca `# SIGNAT-PROVA-20260916` afegida al `static/robots.txt` (commit `bf986ba`), desplegada i → **no va aparèixer en viu**; el `Last-Modified` quedava al moment del darrer toc del panell.
- Flux del panell: SEO Toolkit → robots.txt → editar el camp amb el contingut DESITJAT i clicar **Subir** (puja el text del camp a la ruta marcada, `www`). El botó **Restaurar** torna a la versió generada per ell.
- La marca de prova es treu de `static/robots.txt` (commit `cb9cee4`), però el contingut en viu segueix depenent del panell.

---

## 2026-09-14 — Redirect de la notícia Jazz I Am

Aplicada i validada la correcció de la URL morta detectada a analytics:

- `/en/jazz-i-am-2026-when-a-small-festival-has-more-to-say-than-a-big-one/`
- Redirect cap a `/en/noticies/2026-03-jazz-i-am-2026/`

L’alias del frontmatter anglès s’ha definit sense el prefix `/en`, perquè Hugo ja l’afegeix per a aquest idioma. Amb el prefix duplicat es generava erròniament `/en/en/...`. Build de producció validada amb `hugo --minify`.

---

## 2026-09-16 — Formulari de contacte: Formspree → PHP mail() propi

**Canvi:** el formulari de contacte (wizard natiu 4 passos) ja no depèn de Formspree. Ara envia des del mateix hosting.

- Creat `static/formulari.php` — rep el POST del wizard, valida (honeypot `_gotcha` + email obligatori) i envia amb php `mail()` (sense credencials, MTA de Dinahosting). Retorna JSON `{"ok":true}` per mantenir el contracte del JS.
- `hugo.toml`: `formspreeContact` eliminat → `contactEndpoint = "/formulari.php"`.
- `themes/pocallum/layouts/contacte/list.html`: l'`action` del form apunta ara a `contactEndpoint`.
- **Docs legals actualitzats** (`privacitat.md`, `cookies.md`, CA+EN): del Tally.so/Formspree (que ja no s'usaven) a "formulari propi del lloc, dades enviades per email des del nostre allotjament".
- Compte amb la CSP: el fetch a `/formulari.php` és same-origin → permès per `connect-src 'self'`.
- Veure també secció "robots.txt — el controla el panell" d'aquesta data.

---

## 2026-09-13 — Filtre antispam Formspree a Dinahosting

Sessió curta. Emails de `formspree.io` (recordatoris de curs) anaven a spam. Creat filtre des del Panel de Control de Dinahosting per whitelistar el domini `formspree.io`. El formulari de `pocallum.cat` és Tally.so i no estava afectat.

---

## 2026-09-12 — WebP image pipeline complet

Implementació completa del pipeline WebP per a totes les imatges de contingut.

**Script de conversió**
- `scripts/convert-images.sh` — converteix JPEGs a WebP (full + 800px + 1600px, q85)
- Idempotent, suporta `--force` i argument de fitxer individual
- Dep: ImageMagick (`brew install imagemagick`)

**Partial `picture.html`**
- Nou partial que substitueix tots els `<img>` de contingut
- Genera `<picture>` amb `<source type="image/webp">` i srcset responsive
- Fallback JPEG automàtic per a navegadors antics
- El lightbox continua apuntant al JPEG original (màxima qualitat)

**Templates actualitzats**
- `partials/foto-card.html` — galeria
- `festivals/single.html` + `festivals/list.html`
- `noticies/single.html` + `noticies/list.html`
- `index.html` — secció notícies preview

**JS: `toWebP()`**
- Funció `toWebP()` a `main.js` per al hero, grid de portada i switcher de notícies
- El `data-lb-src` del lightbox continua sent JPEG

**Conversió d'imatges**
- 1066 fitxers WebP generats (235 JPEGs × 3 variants)
- Reducció estimada de pes per visita: 35-45%

**Fitxers de referència**
- Spec: `docs/superpowers/specs/2026-09-12-webp-pipeline-design.md`
- Pla: `docs/superpowers/plans/2026-09-12-webp-pipeline.md`

---

## 2026-09-12 — Manteniment: .gitignore i tracking d'hores

Sessió curta de manteniment.

- Verificat l'estat del repo i del workflow d'analytics
- Afegit `.taques/` al `.gitignore` (directori de tracking de temps, no ha d'anar al repo)

---

## 2026-09-08 — Certificat SSL Dinahosting: diagnosi i pla d'acció

Sessió de diagnosi i decisió sobre l'avís de caducitat de certificat SSL rebut de Dinahosting.

Situació analitzada: `pocallum.cat` és a GitHub Pages (cert Let's Encrypt gestionat per GitHub, automàtic). `blog.pocallum.cat` és a Dinahosting. El cert que caduca és el del hosting de Dinahosting, però el seu panel no pot validar `pocallum.cat` perquè el DNS apunta a GitHub Pages.

Decisió: sol·licitar a Dinahosting un certificat Let's Encrypt únicament per al subdomini `blog.pocallum.cat`. Redactat el correu de sol·licitud en castellà explicant la problemàtica.

`pocallum.cat` es queda a GitHub Pages. `blog.pocallum.cat` es queda a WordPress/Dinahosting per ara (eina adequada per a blog d'edició freqüent amb Yoast SEO). La migració del blog a Hugo es deixa com a projecte futur, sense urgència.

---

## 2026-09-07 — Redirect 301: URL morta amb tràfic

Correcció de 404 detectada via analytics: la URL `/en/jazz-i-am-2026-when-a-small-festival-has-more-to-say-than-a-big-one` tenia 7 visites sense pàgina de destí.

Solució: afegit `aliases` al frontmatter de `content/en/noticies/2026-03-jazz-i-am-2026.md`. Hugo genera automàticament el redirect 301 cap a la URL canònica `/en/noticies/2026-03-jazz-i-am-2026/`.

---

## 2026-07-06 — 24è Festival de Blues de Barcelona: notícia, galeria i fitxa

### Notícia nova (CA + EN)
- `content/ca/noticies/2026-07-festival-blues-barcelona.md`
- `content/en/noticies/2026-07-festival-blues-barcelona.md`

Crònica de les 3 jornades (3–5 juliol 2026): dues nits a la Seu del Districte de Nou Barris (Balta Bordoy & SirJo Cocchi, Ster Wax amb The Soulful Trio, Ubangi Stomp el divendres; Quique Gómez & His Vipers, Lluís Coloma Musical Troupe 5 i Kirk Fletcher el dissabte) i jam session de clausura al capvespre a l'Anfiteatre de Roquetes (traslladada des del Castell de Torre Baró per pesta porcina africana). Organitzador: Capibola Blues.

Imatge de portada: `static/images/noticies/festival-blues-barcelona-2026.jpg` (descarregada de blog.pocallum.cat).

### Fitxa festival actualitzada (CA + EN)
- `content/ca/festivals/festival-blues-barcelona.md`
- `content/en/festivals/festival-blues-barcelona.md`

Afegit bloc **2026 — 24è Festival** amb les 4 entrades del blog (organització/voluntaris, divendres, dissabte, jam session). Dues fotos inline afegides al cos (`bcnbluesfestival2024-01/02`). `date` i `lastmod` actualitzats a 2026-07-06.

Imatge de portada/fons actualitzada: `static/images/festivals/festival-blues-barcelona.jpg` substituïda per la nova foto de l'edició 2026.

### 13 fitxes de galeria noves
`content/ca/galeria/bcnbluesfestival2024-gal-01` a `gal-13` — fotografies individuals per artista amb dates per jornada:
- 3 jul: Balta Bordoy (×2), Santi Ursul, Ster Wax, Homero / The Soulful Trio (×2), Fede Álvarez
- 4 jul: Quique Gómez, Lluís Coloma (×2), Kirk Fletcher (×2)
- 5 jul: foto general (gal-01)

### Imatges estàtiques afegides
- `static/images/festivals/bcnbluesfestival2024-01.jpg` + `…-02.jpg`
- `static/images/galeria/bcnbluesfestival2024-gal-01` a `gal-13` (13 JPEGs)
- `static/images/noticies/festival-blues-barcelona-2026.jpg`

---

## 2026-07-03 — Guia d'espais i festivals fotogràfics: ampliació de contingut

### La Virreina Centre de la Imatge
Afegida a la secció "Espais expositius destacats" de `/noticies/guia-exposicions-espais-fotografics-barcelona/`, just després del MACBA. Espai municipal dedicat a la cultura visual i la imatge contemporània.

### 4 nous festivals a la secció de Festivals
Resultat d'una sessió de recerca activa sobre festivals a Catalunya, Balears, País Valencià i sud de França:

- **Les Rencontres d'Arles** (Arles, juliol–setembre) — el festival de fotografia més influent d'Europa. Omissió clara que ja queda coberta.
- **ValenciaPhoto** (València, juny–juliol) — 5a edició, festival de fotografia i debat amb temàtica mediterrània. Presència també a Arles.
- **PHOF – Mallorca PhotoFest** (Mallorca, abril–agost 2026) — biennal promoguda per Art Palma Contemporani, hereu del Palma Photo (2001–2015). Primera edició.
- **Raw Photo Fest Menorca** (Alaior, maig 2026) — trobada internacional de fotografia documental i de carrer organitzada per The Raw Society. Primera edició.

### Descartats (amb criteri)
- Experimental Photo Festival BCN — descartat per l'autor.
- FUJIKINA — descartat per ser un event comercial de marca.
- Certamen Villa de Andorra (Teruel) — és un concurs, no un festival; i és a Andorra de Teruel (Aragó), no el Principat.
- L'Alguer i Principat d'Andorra — cap festival fotogràfic trobat.

---

## 2026-06-24 — SEO fase 2: rendiment, schema i contingut

### M1 — `/serveis/festivals-i-sales/` CA+EN
De ~80 a 450+ paraules. Credencials des del 2002 (Blues de Barcelona, ViJazz, Nou Barris Meets New Orleans), cobertura en 5 capes, lliuraments amb volums típics (150–400 imatges), secció relació a llarg termini. Alt text descriptiu a les 24 imatges CA / 15 EN.

### C3 — Hero LCP
`<img id="js-hero-img">` sense src inicial (opacity:0). JS injecta imatge aleatòria i fa fade-in via `.is-loaded`. L'element `<img>` és candidat LCP (el `background-image` anterior no ho era). Revertit flash "imatge fixa → aleatòria" que apareixia en primera versió.

### A8 — Dates festivals 2030
6 CA + 6 EN festivals amb dates de pinning substituïdes per dates reals + `weight: 1–6`. Template `festivals/list.html` usa sort híbrid (pinned per weight, resta per date desc). Sitemap ja no mostra lastmod 2030.

### A10 — og:image fallback seccions
Pàgines de secció sense `image` explícita ara prenen la imatge de la primera pàgina filla en lloc del logo del lloc.

### M5 — LocalBusiness schema a /serveis/ i /contacte/
Schema `LocalBusiness + Photographer` condensat (NAP, areaServed, priceRange, sameAs amb Instagram + Facebook + blog) afegit a `head.html` per a totes les seccions de serveis i contacte.

### M6 — Festival schema dinàmic
Detecta disciplina (jazz, blues, flamenc, saxofon, harmònica, funk, soul, canya) → `MusicFestival`; circ, teatre, cultura comunitària, tatuatge → `Festival`.

### M8 — Bloc "Sobre l'autor" a les notícies
Bloc al peu de cada notícia: foto, nom, rol, bio ~55 paraules amb credencials verificables (2002, festivals específics). Strings a `ca.yaml` + `en.yaml`. Estils CSS `.author-bio`.

### B3/B4/B8 — Items de backlog
- B3: `sitemap: disable: true` a les 3 pàgines legals CA
- B4: Eliminat `<link rel="shortcut icon">` deprecated
- B8: Facebook afegit a `sameAs` del schema LocalBusiness de la portada

### Pendent (proper sessió)
- B7: Verificar coordenades geo a Google Maps (`41.40879, 2.19004` → Nau Bostik)
- C1: Crear i verificar Google Business Profile (acció manual, màxim impacte local)
- B5: Canal YouTube (off-site, alta correlació citació IA)
- **Notorietat off-site**: doc complet a `docs/notorietat-directoris.md` — Habitissimo, Cronoshare, Behance, ANPF, Núvol, Barcelona Activa, European Jazz Network, strategy de notes de premsa via festivals

---

## 2026-06-23 — Audit SEO complet + quick wins

### Audit
7 agents SEO especialitzats en paral·lel (Tècnic, Local, Schema, Sitemap, Performance, GEO/IA, SXO). Resultats a `docs/seo/FULL-AUDIT-REPORT.md` i `docs/seo/ACTION-PLAN.md`.

Scores: Tècnic 78/100 · Local 54/100 · GEO/IA 74/100 · SXO 61/100 · Performance ~55/100.

### Fixes aplicats

**Template / On-page**
- Capçaleres de serveis buides corregides: `.nom` → `.titol` a `index.html` i `contacte/list.html`
- `og:type` corregit per a pàgines de secció: ara emeten `website` en lloc d'`article`
- `hreflang x-default` corregit: ara apareix a totes les pàgines (CA i EN), sempre apuntant a CA
- `disableHugoGeneratorInject = true` a `hugo.toml`

**Contingut**
- `/serveis/` CA+EN: title i description amb "Barcelona" i "a Barcelona"
- Meta descriptions millorades (+ "Barcelona", + keywords) a `/contacte/`, `/festivals/`, `/galeria/`, `/noticies/` — CA i EN
- `translationKey` afegit als 10 parells de serveis CA/EN (hreflang cross-links al sitemap)

**Contingut editorial (landing pages)**
- `/serveis/concerts/` CA+EN: de ~80 a 350+ paraules — credencials, lliuraments, alt text descriptiu
- `/serveis/teatre-dansa/` CA+EN: de ~100 a 400+ paraules — companyies, espais, modalitats, lliuraments

**IA / GEO**
- RSL 1.0 afegit a `static/llms.txt`

**Performance (CLS)**
- Galeria: `.js-mosaic { opacity: 0 }` + `grid.style.opacity = '1'` post-shuffle — elimina layout shift visible
- `foto-card.html`: `width="900" height="600"` per defecte (sobreescrivible per frontmatter)
- `__heroData` inline script mogut al final del block `main` (allibera el parser HTML)

**Sitemap**
- `<changefreq>` i `<priority>` eliminats (Google els ignora des de 2023)
- Hreflang self-tag condicionat: ara no s'emet en pàgines sense traducció

### Pendent (proper sessió)
- C1: Google Business Profile (acció manual, no de codi)
- C3: Hero server-rendered (LCP -1.5–2s) — canvi de template + JS
- A8: Dates futures al sitemap (festivals amb `date: 2030`)
- A9: Testimonis de clients (requereix contingut de Joan)
- A10: `og:image` fallback dinàmic per a seccions
- M1: Ampliar `/serveis/festivals-i-sales/` CA+EN
- M5: Schema LocalBusiness a `/contacte/` i `/serveis/`
- M6: Schema festivals no musicals (`Festival` en lloc de `MusicFestival`)
- M8: Bloc "Sobre l'autor" a les notícies
- B3: Excloure pàgines legals del sitemap
- B5: Canal YouTube (off-site, correlació alta amb citació IA)
- B6: Uniformitzar dates 2002/2010 a `llms.txt`

---

## 2026-06-01

### Festival Nou Barris meets New Orleans — actualització + SEO

**Contingut**
- Nou Barris meets New Orleans: afegit vol. 5 (2024) i vol. 7 (2026) a la llista d'edicions documentades al blog
- Text actualitzat de "Sis edicions, sis volums" a "Set edicions, set volums" (CA + EN)
- Rang d'anys actualitzat a "2020 – 2026" i `date` a `2026-05-30` (CA + EN)

**SEO**
- Meta `description` afegida als 26 festivals en versió EN que no en tenien
- Schema MusicFestival: corregit `addressLocality` — ara usa el camp `city` del frontmatter o "Barcelona" per defecte en lloc del camp `lloc` complet (que és el nom del venue)

---

## 2026-05-10 (sessió 4)

### Header, menú blog i galeria portada amb animació slot machine

**Header més gran**
- `--nav-h`: 4rem → 5rem
- `.nav-link font-size`: 0.78rem → 0.95rem
- `.nav-lang font-size`: 0.75rem → 0.9rem

**Menú blog restaurat**
- Flux correcte: menú → `/blog/` (pàgina de presentació) → CTA "Visitar el blog" → `https://blog.pocallum.cat`
- Error anterior: menú apuntava directament a URL externa, saltant-se la pàgina de presentació

**Galeria de portada — layout 3×2**
- Portada: `first 6` fotos (era 8), 3 columnes a tots els viewports (mobile, tablet, desktop)
- `.foto-grid--home { grid-template-columns: repeat(3, 1fr) }` al base + overrides a 768px i 480px
- Resultat: 2 files de 3 fotos consistents a totes les mides

**Animació slot machine al shuffle**
- `@keyframes slot-spin`: la imatge entra des de dalt, rebota amunt-avall amb amplitud decreixent fins parar (9 keyframes, lineal)
- S'aplica a `.js-shuffle .foto-item img` — el contenidor queda fix (com un tambor de màquina), la imatge gira dins
- JS: delay escalonat 70ms × posició en ordre aleatori; s'aplica a l'`img`, no al contenidor
- Durada total: ~0.9s per carta, darrera carta acaba a ~1.3s
- Funciona a la galeria de portada i a la galeria completa

---

## 2026-05-09 (sessió 3)

### Pàgina de serveis — redisseny "capítols cinematogràfics" + noves seccions

**Pàgina de serveis (redisseny complet)**
- `layouts/serveis/list.html` reescrit: 5 capítols amb número `01`–`05` en taronja, títol enorme (fins 5rem), descripció del grup, llista d'ítems en dos columnes (nom + desc), foto full-width, CTA "Parlem-ne →"
- `data/serveis.yaml`: camp `image` afegit als 5 grups, paths actualitzats a `/images/services/`
- Fotos a `static/images/services/`: `instant.jpg`, `produccio.jpg`, `peper.png` (paper), `persona.jpg`, `empresa.jpg`
- Capítols alternats entre `--bg` i `--bg2` per ritme visual
- Foto oscurida per defecte (brightness 0.75), s'aclareix lleugerament al hover
- CTA final destacat: eyebrow + títol gran + botó primari taronja
- `i18n/ca.yaml` + `en.yaml`: strings `serveis_chapter_cta`, `serveis_final_pre`, `serveis_final_title`

**Secció Blog — pàgina de presentació**
- `layouts/blog/list.html` creat: page-header → estadístiques animades → presentació amb foto autor
- Estadístiques: 2.317 posts, 411.227 paraules, 93 categories, 2.939 tags, 94 comentaris
- Animació count-up: IntersectionObserver + requestAnimationFrame + easeOutCubic (1.6s)
- Foto de l'autor: `joan-blog.jpg` (blanc i negre analògic), sense crop forçat
- Menú: Blog afegit CA+EN (weight 5), Contacte bumped a weight 7
- `content/ca/blog/_index.md` + `content/en/blog/_index.md` creats

**Tira de navegació a pàgines individuals**
- Noticies single: tira horitzontal scrollable al final de l'article, ítem actual apagat
- Festivals single: tira de targetes 2:3 (format cartell), mateixa mecànica
- Ambdues: botons prev/next, scroll automàtic fins a l'ítem actual

**Nous festivals (6 nous continguts CA+EN)**
- Ramadà a Nou Barris (2023), Any Nou Xinès (2026), Jornades 9 Barris Acull (2030-order), Pícnic de Blues (2025), Carnestoltes Nou Barris (2026), ESMUC Concerts Fi de Curs (2030-order)
- Sopar d'Entitats actualitzat: 11 edicions 2015–2025 amb links al blog
- Ordre dels 9 festivals destacats: dates 2030-01-09 a 2030-01-01
- `hugo.toml`: `buildFuture = true` per mostrar festivals amb dates de 2030

**Qui som**
- Foto de l'autor afegida (retrat color): `joan-qui-som.jpg`
- Trajectòria corregida: Prollema → 2024, Lomography → "Cameras & Films"
- Links a entitats i projectes a la secció "L'arrel"

---

## 2026-05-09 (sessió 2)

### Secció Festivals — implementació completa

**Disseny "Paret de Cartells"**
- `layouts/festivals/list.html`: graella 3 columnes, sense header — el mur de cartells ocupa tot l'ample des del primer píxel
- Primer festival (hero): `grid-column: span 3`, aspect-ratio 21:9, títol fins a 7rem
- Resta: aspect-ratio 2:3 (format cartell de concert), 2 columnes
- Gap de 2px negre entre targetes — efecte galeria / press wall
- Imatge molt fosca per defecte (brightness 0.22), il·luminada al hover (0.6) + zoom 1.08x
- Títol passa de translúcid a blanc pur al hover
- Línia accent taronja que s'extén des de 0 a 4rem al hover
- Disciplina com a eyebrow amb `letter-spacing` animat

**Single de festival**
- `layouts/festivals/single.html`: hero full-viewport (100svh), nom del festival enormous (fins 10rem) al peu de la imatge
- Barra de metadades horitzontal: back link + pills de disciplina / lloc / anys / web
- Pill de disciplina en accent, pill web amb hover accent
- Prose body amb padding generós

**Contingut (10 fitxers)**
- 5 festivals CA + 5 EN: VijazZ, Blues de Barcelona, Arundo Donax, I'm Jazz, Flamenco de Barrio
- Copy amb veu punyent i directa, en primera persona, sense màrqueting
- Cadascun amb slug, disciplina, lloc, anys, web (si aplica)
- Imatges referenciades a `static/images/festivals/` (pendents d'afegir)

**Infraestructura**
- `archetypes/festivals.md` creat
- `hugo.toml`: Festivals afegit al menú CA+EN (weight 2, entre Galeria i Serveis)
- `i18n/ca.yaml` + `en.yaml`: strings `festivals_eyebrow`, `festivals_title`, `back_to_festivals`, `festival_web`
- CSS: ~170 línies noves per a festivals list + single + responsive

---

## 2026-05-09

### Secció Notícies — UI Filmin, lightbox, fidelitat de continguts i tags

**Lightbox per a galeries d'articles**
- Shortcode `{{< gallery >}}` actualitzat: cada `<figure>` porta `data-lb-src` i `data-lb-alt`
- `main.js`: handler de click que obre el lightbox existent amb navegació prev/next dins de cada galeria

**Llista Notícies — UI estil Filmin (redisseny complet)**
- `layouts/noticies/list.html` reescrit: article destacat gran a dalt + filmstrip horitzontal de miniatures a sota
- Clicar una miniatura canvia l'article destacat (transició suau 180ms)
- Botons prev/next per navegar el filmstrip
- Totes les notícies mostrades sense paginació (`.Pages.ByDate.Reverse`)
- `hugo.toml`: `pagerSize = 6` (per a altres llistats de taxonomia)

**Refinaments visuals**
- Article destacat en bloc vertical (imatge full-width, info a sota) — no costat a costat
- `padding-inline: var(--space-24)` a la zona de text (espais laterals generosos)
- `padding-bottom: var(--space-24)` per separar text del filmstrip
- `margin-bottom: var(--space-24)` al `.noticies-showcase` per separar del footer
- Efecte hover exagerat al filmstrip: `brightness(0.15)` a les no-hover (efecte grup)
- Overlay de color accent via `::after` a la miniatura activa/hover
- `transform: scale(1.1)` a la imatge en hover

**Línia del temps (CRONOLOGIA)**
- Label `CRONOLOGIA` amb línia horitzontal que s'extén (`::after`)
- Data visible a cada miniatura (`Jan '06`)
- Separadors d'any injectats per JS: text vertical en accent, línia divisòria
- Punt indicador (6px dot) a cada miniatura, gris → accent + `scale(1.5)` quan actiu

**Fidelitat de continguts vs WordPress original**
- 10 articles CA + 10 articles EN revisats i actualitzats
- Tags actualitzats per coincidir exactament amb els de WordPress (13–26 tags per article)
  - Noms d'artistes: Endless Trio, Cris Lopezz, Barencia, Joe Lovano, Makaya McCraven, etc.
  - Tècniques: tècnica zooming, velocitat lenta, efecte moviment, fotografia experimental
  - Localitzacions i festivals: Nau Bostik, Flamenco de Barrio, Jazz I Am, VijazZ
- Jazz I Am 2026: 4 vídeos Vimeo (`{{< vimeo-embed >}}`) afegits en posició correcta (CA + EN)
- Ciutat Flamenco Barcelona: imatge inline + 6 links a blog.pocallum.cat afegits (CA + EN)
- Imatge `festival-general.jpg` descarregada de WordPress i afegida a `static/images/noticies/`

**i18n**
- `ca.yaml` + `en.yaml`: strings `timeline_label`, `pagination_label`, `pagination_prev`, `pagination_next`, `read_article`

---

## 2026-05-05

### Construït des de zero (migració WordPress → Hugo)

**Sessió inaugural.** Creació completa del projecte Hugo a partir de zero, basant-se en l'estètica de malditasmaquinas.com.

**Infraestructura**
- Repositori GitHub creat: `112books/pocallum.cat`
- GitHub Actions: deploy staging (develop → staticrypt) i producció (main → GitHub Pages)
- Fitxer `CNAME` per al domini `pocallum.cat`
- Script interactiu `sync-pocallum.sh` per a gestió del projecte

**Tema custom `themes/pocallum/`**
- CSS vanilla amb custom properties, sense cap framework
- Tipografies: Chicago FLF (logo), Syne variable (títols), Inter (cos), IBM Plex Sans Condensed (labels)
- Color accent taronja `#FF5500` afegit (logo dot, CTA, botons primaris)
- Galeria mosaic: grid 6 columnes, mides aleatòries per càrrega (tall, wide, big, hero) amb Fisher-Yates shuffle
- Lightbox natiu amb navegació per teclat
- Nav mòbil amb aria-expanded
- Logo làmpara al header (`mix-blend-mode: screen`)

**Contingut**
- 152 fotografies de galeria migrades de WordPress
- Dates corregides: 105/152 fotos amb data real (EXIF + nom de fitxer)
- Contingut multilingüe CA (defecte) + EN, ES preparat

**Disseny aprovat (pendent d'implementar)**
- Secció Festivals: content type propi, pàgines individuals, menú principal
- Copy serveis reescrit: veu punyent i directa
- Formulari pressupost wizard 4 passos (Tally.so)
- Spec: `docs/superpowers/specs/2026-05-05-festivals-serveis-formulari-design.md`

---
