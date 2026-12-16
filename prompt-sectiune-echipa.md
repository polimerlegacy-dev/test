Refă de la zero secțiunea despre echipă („Oamenii XPosure” / „O echipă cu care poți vorbi.”) de pe site-ul agenției XPosure, după cele 4 imagini atașate. Fiecare imagine arată aceeași secțiune, cu alt membru activ:
- `1-activ-andrei.png`: Andrei activ (starea implicită, la încărcarea paginii)
- `2-activ-ioana.png`: Ioana activă
- `3-activ-matei.png`: Matei activ
- `4-activ-bianca.png`: Bianca activă

Reproduce cât mai fidel layout-ul, stilul și comportamentul din imagini.

## Înainte să scrii cod
1. Uită-te prin proiect și află ce stack folosește (framework, stilizare, librării de animație). Lucrează în același stil și cu aceleași convenții. Nu adăuga librării noi dacă nu e nevoie.
2. Găsește secțiunea existentă despre echipă și înlocuiește-o complet. O recunoști după:
   - eticheta „Oamenii XPosure” și titlul „O echipă cu care poți vorbi.”
   - textul „Suntem patru oameni în echipa principală…”
   - cele 4 siluete în stil bandă de film

   Păstrează id-ul sau ancora ei, dacă meniul trimite la ea.
3. Folosește culorile, fonturile și spațierile pe care site-ul le are deja definite. Valorile de mai jos sunt doar ca referință.

## Ideea
Titlul promite „O echipă cu care *poți vorbi*”, așa că secțiunea trebuie să se simtă ca și cum ai cunoaște oamenii, nu ca o listă de poze.

Toți 4 membrii sunt vizibili în același timp, ca 4 panouri verticale puse unul lângă altul.
- **Panoul activ** se lărgește și rulează un clip scurt de prezentare (intro de 10–15 s), în care omul se prezintă.
- **Celelalte 3 panouri** se strâng în fâșii înguste, cu numele scris vertical.

Utilizatorul trece cu mouse-ul (sau dă tap) pe un panou, iar acela se deschide.

## REGULĂ IMPORTANTĂ: fără scroll forțat
- **Nu** folosi scroll-jacking, secțiuni „sticky” sau animații legate de scroll care să oblige utilizatorul să treacă prin fiecare membru.
- Toți 4 trebuie să fie vizibili simultan, pe desktop și pe mobil. Schimbarea membrului activ se face doar prin hover, click, tap sau tastatură.

## Conținut (configurabil)
Pune datele într-un array de configurare clar, separat de componentă, ca să le pot edita ușor.

**Numele, rolurile și frazele din imagini sunt provizorii.** Le înlocuiesc eu cu cele reale.

```js
const TEAM = [
  { name: 'Andrei', role: 'Fondator · Strategie', quote: 'Am pornit XPosure ca brandurile mici să arate ca cele mari.',
    video: '/team/andrei-intro.mp4', poster: '/team/andrei.jpg', duration: '0:14',
    contact: { type: 'whatsapp', value: '' }, replyTime: 'Răspunde de obicei în ~1h' },
  { name: 'Ioana',  role: 'Regie · Filmare', quote: 'Dacă stai bine în cadru, e meritul meu. Și al luminii.', ... },
  { name: 'Matei',  role: 'Montaj · Motion', quote: 'Eu decid în ce secundă te oprești din scroll.', ... },
  { name: 'Bianca', role: 'Social media · Ads', quote: 'După ce clipul e gata, eu îți aduc clienții.', ... },
];
```

- Clipurile și posterele nu există încă. Până le pun eu, folosește un **placeholder elegant**: un gradient cald închis, cu o siluetă discretă, ca în imagini. Nu lăsa spații goale sau imagini stricate.
- `replyTime` e opțional. Dacă lipsește, ascunde insigna.

## Stil (referință)
- **Fundalul paginii:** `#f1ece5`. **Accent:** `#ff5a1f`. **Text:** `#141210`. **Text secundar:** `#6f6760` / `#8a827a`.
- **Fonturi:**
  - titluri și nume: Inter Tight 600, cu letter-spacing negativ
  - text: Inter
  - cuvintele accentuate și citatele: Instrument Serif *italic*
  - etichetele mici: JetBrains Mono, uppercase
- **Panourile:**
  - colțuri rotunjite de ~28px și o umbră caldă (`0 30px 60px -36px rgba(60,25,10,.6)`)
  - panoul activ are o umbră mai puternică, cu o tentă portocalie
- Fiecare membru are un „decor” care spune ceva despre rolul lui; în imagini e sugerat cu ilustrații. În realitate, decorul vine din clip sau din poza lui:
  - Andrei: birou cu lumini calde
  - Ioana: studio cu cameră și softbox
  - Matei: cameră de montaj cu monitoare
  - Bianca: ring light

## Structură, de sus în jos
1. **Antet**
   - Stânga: eticheta „● OAMENII XPOSURE” (bulina e portocalie) și titlul mare „O echipă cu care *poți vorbi*.”, cu „poți vorbi” cursiv, serif, portocaliu.
   - Dreapta, aliniat la dreapta: „Fără intermediari. **Vorbești direct cu oamenii care îți filmează, editează și promovează brandul.**”
2. **Rândul de panouri**
   - Pe desktop are ~620px înălțime și 12px spațiu între panouri.
   - Folosește flexbox: panourile închise au lățime fixă de ~186px, iar cel activ ocupă tot restul (`flex: 1`).
   - **Panou închis:**
     - fundalul e clipul sau poza, puțin stinse (`saturate(.55) brightness(.85)`), sub un gradient închis de sus în jos
     - sus-stânga: numărul „02”, în font mono, alb semitransparent
     - în centru: numele, **scris vertical**, mare (~64px), alb, citit de jos în sus (`writing-mode: vertical-rl` + `rotate(180deg)`)
     - jos: rolul, în font mono, mic, culoare piersică `#ffb48f`, și dedesubt un buton rotund mic de play, cu sticlă mată (`backdrop-filter: blur`)
   - **Panou activ:**
     - clipul rulează pe tot panoul (`object-fit: cover`), cu un gradient întunecat jos, pentru lizibilitate
     - sus-stânga: o pastilă „● Intro · 0:14”, cu bulină portocalie
     - sus-dreapta: butonul rotund de sunet
     - jos-stânga, de sus în jos:
       1. rândul cu rolul, în font mono, piersică („01 — FONDATOR · STRATEGIE”), și lângă el insigna „● Răspunde de obicei în ~1h”, cu bulină verde
       2. numele, foarte mare (~84px)
       3. citatul, cu Instrument Serif italic, ~27px
       4. două butoane:
          - **„Scrie-i lui Andrei”**: pastilă albă, cu un cerc portocaliu cu iconiță de chat în stânga. Deschide `contact` (link WhatsApp sau formularul de contact cu membrul preselectat, de exemplu prin query param).
          - **„▶ Vezi intro cu sunet”**: pastilă transparentă, cu contur. Deschide clipul cu sunet într-un lightbox sau modal, care se închide cu Esc sau click în afară.
     - foarte jos: o bară subțire de progres a clipului (albă pe alb semitransparent)
3. **Rândul de jos, pe fundalul deschis**
   - Stânga: un șir de 6 avatare mici rotunde, suprapuse, cu inițiale (colaboratorii), apoi textul „**+ 12 editori și actori** colaboratori, aleși pentru fiecare proiect”.
   - Un separator vertical subțire, apoi „Din **București**, pentru *toată țara*”, cu „toată țara” cursiv, serif, portocaliu.
   - Dreapta: butonul negru, pastilă, „Hai la o cafea cu noi”, cu un cerc portocaliu cu săgeată. Duce la secțiunea sau pagina de contact.

## Interacțiune și animație
- **Starea inițială:** primul membru (Andrei) e activ.
- **Desktop:**
  - hover pe un panou îl face activ, cu o mică întârziere (~120ms), ca să nu se schimbe la simpla trecere a mouse-ului peste rând
  - când mouse-ul iese din rând, rămâne activ ultimul membru, nu se resetează
  - click pe un panou închis îl activează și el
- **Animația:**
  - lățimea se schimbă lin (~600ms, `cubic-bezier(.2,.8,.2,1)`)
  - conținutul panoului activ (rol, nume, citat, butoane) apare cu fade + translateY, după ce panoul s-a deschis pe jumătate
  - numele vertical al panoului care se închide dispare înainte să se strângă panoul
  - nu trebuie să existe sărituri de layout sau text care se rupe pe rânduri în timpul animației
- **Video:**
  - în panoul activ, clipul pornește automat, **fără sunet** (`muted`, `playsInline`), și rulează în buclă
  - panourile închise nu rulează clipul, doar afișează posterul
  - la schimbarea panoului activ, clipul anterior se oprește
  - încarcă video-urile lazy (abia când secțiunea intră în viewport), ca să nu încetinească pagina
  - butonul de sunet din colț pornește și oprește sunetul în panou
- **Accesibilitate:**
  - fiecare panou e un buton focusabil (sau tab-uri cu `role="tablist"`)
  - tasta Tab sau săgețile stânga/dreapta mută membrul activ, iar Enter pe un panou închis îl activează
  - `aria-expanded` sau `aria-selected` reflectă starea
  - numele vertical are textul real accesibil (nu imagine)
  - butoanele au etichete clare („Scrie-i lui Andrei pe WhatsApp”)
- **La `prefers-reduced-motion`:**
  - fără autoplay video; se arată posterul cu butonul de play
  - schimbarea panourilor se face cu fade simplu, fără animarea lățimii

## Mobil (sub ~768px)
- Toți 4 trebuie să rămână vizibili fără scroll prin fiecare. Rândul orizontal devine un **acordeon vertical**:
  - panourile închise sunt fâșii orizontale de ~64px înălțime, cu numărul, numele (orizontal) și rolul pe un rând, plus butonul mic de play
  - panoul activ are ~440px înălțime și conține clipul, numele, citatul și cele două butoane, unul sub altul, pe toată lățimea
  - tap pe o fâșie o deschide; trecerea e animată pe înălțime
  - totul încape cam într-un ecran de telefon
- Antetul se așază pe verticală: titlul (~40px), apoi textul, aliniat la stânga.
- Rândul de jos se așază pe verticală, iar butonul „Hai la o cafea cu noi” ocupă toată lățimea.

## La final
- Pornește site-ul local și verifică la 1440px lățime toate cele 4 stări (fiecare membru activ). Compară-le cu imaginile atașate.
- Verifică varianta de mobil la 390px, navigarea cu tastatura și că nu există scroll forțat.
- Verifică că pagina arată bine și fără clipuri (doar cu placeholder-ele).
- Spune-mi:
  - ce diferențe au rămas
  - unde e array-ul `TEAM`
  - în ce folder să pun clipurile și pozele membrilor
