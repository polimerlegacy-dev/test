Refă de la zero secțiunea „Ce facem” de pe site-ul agenției XPosure, după cele 4 imagini atașate:
- `pas-1.png`: pasul 1 activ
- `pas-2.png`: pasul 2 activ
- `pas-3.png`: pasul 3 activ
- `final.png`: starea finală, cu toți pașii activi

Imaginile sunt cadrele unei animații legate de scroll. Reproduce cât mai fidel layout-ul, stilul și comportamentul din ele.

## Înainte să scrii cod
1. Uită-te prin proiect și află ce stack folosește (framework, stilizare, librării de animație deja instalate). Lucrează în același stil și cu aceleași convenții. Nu adăuga librării noi dacă nu e nevoie. Dacă proiectul are deja GSAP sau Framer Motion, folosește-le. Altfel, scrie cod JS/CSS simplu.
2. Găsește secțiunea „Ce facem” existentă (titlul „De la idee la execuție”, acordeonul cu Social media & video / Meta & TikTok Ads / Website-uri & aplicații) și înlocuiește-o complet. Păstrează id-ul sau ancora ei, dacă meniul trimite la ea.
3. Folosește culorile, fonturile și spațierile pe care site-ul le are deja definite. Valorile de mai jos sunt doar ca referință.

## Ce trebuie să transmită secțiunea
Secțiunea nu e o listă de servicii. Spune povestea unui om care ajunge de la un clip văzut pe telefon la o rezervare la client. Fiecare din cele 3 servicii XPosure este un pas din drumul ăsta:
1. Clientul final **te descoperă** printr-un clip: serviciul Social media & video.
2. **Vine spre tine** printr-o reclamă: serviciul Meta & TikTok Ads.
3. **Devine client** pe site sau în aplicație: serviciul Website-uri & aplicații.

## Stil (referință)
- Fundal: `#f1ece5`, cu glow-uri radiale foarte slabe, portocalii, în spatele telefoanelor
- Text principal: `#141210`. Text secundar: `#6f6760`. Etichete: `#8a827a`
- Accent: `#ff5a1f`. Linii fine: `rgba(20,18,16,.1)`
- Fonturi:
  - titluri: Inter Tight 600, cu letter-spacing negativ
  - text: Inter
  - cuvintele accentuate din titluri: Instrument Serif *italic*
  - etichetele mici: JetBrains Mono, uppercase, cu letter-spacing

## Structură, de sus în jos
1. **Antet**
   - Stânga: eticheta „● CE FACEM” și titlul „De la idee *la execuție*.”, cu „la execuție” cursiv, serif, portocaliu.
   - Dreapta: „Trei servicii care lucrează împreună, ca să transformăm *un simplu scroll* într-un client nou.”
2. **Scena: 3 telefoane, cu un traseu portocaliu punctat care le leagă de la stânga la dreapta**
   - **Telefon 1**, rotit -4°: un reel vertical (clip de restaurant), cu @gustbistro, descriere, bară de progres și aprecieri/comentarii. Lângă el: un chip „VIZUALIZĂRI 1.2M” și pastila „① Ana vede clipul”.
   - **Telefon 2**, drept și puțin mai sus: o postare sponsorizată în feed (gustbistro · Sponsorizat), cu poză și butonul portocaliu „Rezervă o masă →”. Lângă el: un card închis la culoare „ROAS CAMPANIE 4.8×” cu un mic grafic, chip-ul „META · TIKTOK”, un cursor și pastila „② Dă click pe reclamă”.
   - **Telefon 3**, rotit 4°, cu o fereastră de browser în spate (gustbistro.ro/rezervari): ecranul „Rezervare confirmată” cu bifă verde, detalii (Vineri, 19:30 · 4 persoane · Gust Bistro) și butonul „Adaugă în calendar”. Lângă el: notificarea „ACUM 1 MIN · Rezervare nouă!” și chip-ul „REZERVĂRI ONLINE +38%”.
   - Telefoanele sunt construite în HTML/CSS: ramă `#141210`, colțuri rotunjite, notch.
   - Imaginile din telefoanele 1 și 2 vor fi materiale reale ale agenției. Folosește un `<video autoplay muted loop playsinline>` în telefonul 1 și o imagine în telefonul 2, cu placeholder-e ușor de înlocuit. Ilustrațiile din cadre sunt doar temporare.
   - Ecranul din telefonul 3 e UI real, scris în HTML.
3. **O bară cu 3 pași (1 — 2 — 3)**, care se umple cu portocaliu pe măsură ce avansezi.
4. **Câte un text sub fiecare telefon:**
   - **PASUL 01: Te *descoperă*.** „Ana dă peste clipul tău pe TikTok și se uită până la final.” Etichetă: **NOI FACEM** Social media & video
   - **PASUL 02: Vine *spre tine*.** „A doua zi vede reclama ta, cu buton direct de rezervare.” Etichetă: **NOI FACEM** Meta & TikTok Ads
   - **PASUL 03: Devine *client*.** „Rezervă o masă de pe site în 30 de secunde. Tu primești notificarea.” Etichetă: **NOI FACEM** Website-uri & aplicații
5. **Subsol**
   - Stânga, font mono: „Poți lua un singur serviciu sau toate trei, cu aceeași echipă.”
   - Dreapta: „**Vrei drumul ăsta** pentru brandul tău?” și butonul negru „Hai să vorbim →”, care duce la contact.

## Animație (desktop)
- Secțiunea e `sticky`. Pe un container de aproximativ 300vh, progresul scroll-ului trece prin stările: pas 1 → pas 2 → pas 3 → final. Tranzițiile durează cam 600ms, cu easing lin.
- **Pasul activ:** telefonul, elementele lui flotante și textul de dedesubt sunt complet vizibile.
- **Pașii care urmează:** `filter: blur(4px) saturate(.85)` și `opacity: .38`.
- **Pașii deja parcurși:** `filter: saturate(.45) brightness(1.06) contrast(.92)`, fără transparență pe telefoane. Textul lor are `opacity: .5`.
- **Starea finală:** toate cele 3 sunt complet vizibile.
- **Traseul:** un SVG cu linia punctată ca bază și o linie portocalie plină deasupra, care se desenează progresiv (stroke-dasharray / stroke-dashoffset).
- **Bulina „A” (Ana)** merge pe traseu și se oprește după telefonul 1, apoi după telefonul 2, apoi lângă telefonul 3. Poziționeaz-o cu `getPointAtLength` sau `offset-path`. În starea finală dispare.
- **Pasul 2:** cursorul face un click, cu un efect de undă (ripple) pe butonul „Rezervă o masă”.
- **Pasul 3:** notificarea „Rezervare nouă!” apare cu slide și fade.
- Nodurile 1, 2, 3 din bară devin portocalii pe rând, iar nodul activ are un halo.
- La `prefers-reduced-motion`, afișează direct starea finală, fără sticky și fără animații.

## Mobil (sub ~768px)
- Fără sticky. Pașii stau unul sub altul: telefonul (mai mic), apoi textul pasului.
- Traseul devine o linie verticală portocalie, pe stânga sau între pași.
- Fiecare pas se activează când intră în ecran, cu IntersectionObserver: trece din blur în clar.
- Elementele flotante mai puțin importante se pot ascunde, ca să nu se suprapună.

## Cerințe tehnice
- Semantic și accesibil:
  - `section` cu `h2` pentru titlu (dacă `h1` e deja folosit pe pagină) și `h3` pentru pași
  - textele pașilor citibile de screen readere în orice stare
  - `aria-hidden` pe elementele pur decorative
- Animațiile folosesc doar `transform`, `opacity` și `filter`, cu `will-change` unde ajută. Să nu existe layout shift.
- Cifrele și numele (Gust Bistro, Ana, 1.2M, 4.8×, +38%) trebuie definite într-un singur loc, ca date ușor de înlocuit.
- La final:
  - Pornește site-ul local și verifică cele 4 stări la 1440px lățime, comparându-le cu imaginile atașate.
  - Verifică și varianta de mobil la 390px.
  - Spune-mi ce diferențe au rămas.
