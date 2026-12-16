Refă de la zero secțiunea de prețuri „Pachete video” de pe site-ul agenției XPosure, după cele 5 imagini atașate. Fiecare imagine arată aceeași secțiune, cu slider-ul în altă poziție:
- `1-10-clipuri.png`: 10 clipuri, pachetul Start
- `2-25-clipuri.png`: 25 de clipuri, pachetul Creștere
- `3-40-clipuri.png`: 40 de clipuri, o valoare între pachete (personalizat)
- `4-60-clipuri.png`: 60 de clipuri, pachetul Impact (recomandat)
- `5-140-clipuri.png`: 140 de clipuri, pachetul Scalare

Reproduce cât mai fidel layout-ul, stilul și comportamentul din imagini.

## Înainte să scrii cod
1. Uită-te prin proiect și află ce stack folosește (framework, stilizare, librării de animație). Lucrează în același stil și cu aceleași convenții. Nu adăuga librării noi dacă nu e nevoie.
2. Găsește secțiunea de prețuri existentă („Alege ritmul brandului tău.”, cu cele 4 carduri de pachete, prețurile pentru website-uri și aplicații și căsuța „Pachetul ales”) și înlocuiește-o complet. Păstrează id-ul sau ancora ei, dacă meniul trimite la ea.
3. Folosește culorile, fonturile și spațierile pe care site-ul le are deja definite. Valorile de mai jos sunt doar ca referință.

## Ideea
Titlul e „Alege *ritmul* brandului tău.”, iar secțiunea tratează ritmul la propriu. Panoul principal arată ca un studio de înregistrare, cu o undă de sunet. Fiecare bară din undă e un clip. Utilizatorul trage de un slider și alege câte clipuri vrea pe lună, de la 10 la 140. Unda se „aprinde” până în dreptul slider-ului.

## REGULĂ IMPORTANTĂ: selecție liberă, fără salt automat
- Slider-ul permite **orice număr întreg între 10 și 140, din 1 în 1** (step = 1).
- **Nu sare automat (snap) la pachetul următor sau la cel mai apropiat.** Dacă utilizatorul lasă slider-ul la 37, rămâne la 37.
- Cele 4 pachete sunt doar **puncte de referință marcate pe slider**: Start = 10, Creștere = 25, Impact = 60, Scalare = 140. Un click pe un punct sau pe eticheta lui mută slider-ul exact la valoarea acelui pachet.
- **Când valoarea e exact cea a unui pachet,** cardul din dreapta arată numele și prețul pachetului:
  - Start: 1.500 lei / lună
  - Creștere: 3.000 lei / lună
  - Impact: 5.000 lei / lună, cu eticheta „★ Recomandat”
  - Scalare: 10.000 lei / lună
- **Când valoarea e între pachete,** cardul arată „Personalizat”. Prețul și alte detalii (de exemplu prețul pe clip) le stabilesc eu mai târziu în cod. Fă un obiect de configurare clar și o funcție separată, de exemplu `getPricing(clips)`, care întoarce `{ name, price, isPackage, ... }`. Până o completez eu, afișează „Ofertă pe măsură”, ca în imaginea cu 40 de clipuri.
- Butonul „Vreau acest ritm” trimite valoarea aleasă mai departe, spre formularul sau secțiunea de contact (de exemplu prin query param sau state), ca să știm câte clipuri a ales clientul.

## Stil (referință)
- **Fundalul paginii:** `#f1ece5`. **Accent:** `#ff5a1f`. **Text:** `#141210`. **Text secundar:** `#6f6760` / `#8a827a`.
- **Fonturi:**
  - titluri: Inter Tight 600, cu letter-spacing negativ
  - text: Inter
  - cuvintele accentuate: Instrument Serif *italic*
  - etichetele mici: JetBrains Mono, uppercase
- **Panoul principal e închis la culoare:**
  - fundal în gradient `#1b1613` → `#0e0b0a` și colțuri foarte rotunjite (~36px)
  - o textură fină de grain
  - o strălucire radială portocalie care **urmărește poziția slider-ului**, cu 2–3 cercuri concentrice subțiri (ca undele unei boxe) centrate pe cursor
- Restul secțiunii rămâne pe fundalul deschis al paginii.

## Structură, de sus în jos
1. **Antet**
   - Stânga: eticheta „● PACHETE VIDEO” și titlul „Alege *ritmul* brandului tău.”, cu „ritmul” cursiv, serif, portocaliu.
   - Dreapta: „Trage de slider și setează câte clipuri vrei pe lună. De la 10 la 140.”
2. **Panoul de studio, închis la culoare**
   - **Bara de sus:**
     - stânga: insigna „● REC” și „CÂTE CLIPURI VREI PE LUNĂ?”, în font mono
     - dreapta: indicatorii „RITM 2 / ZI” și „FORMAT 9:16”, în casete cu contur subțire
     - ritmul se calculează din valoare: sub ~45 de clipuri se afișează pe săptămână (`clipuri / 4.3`), altfel pe zi (`clipuri / 30`), rotunjit
   - **Stânga:** cifra uriașă (~210px, albă, cu un gradient fin spre piersică), lângă ea „*clipuri*” (serif, portocaliu) și „pe lună”.
     - Efectul de contor mecanic: deasupra și dedesubt se văd, foarte șterse și estompate cu mască, numerele vecine (de exemplu 59 și 61).
     - La schimbarea valorii, cifrele se rotesc ca la un contor.
   - **Dreapta:** un card semitransparent (`rgba(255,255,255,.06)`, cu blur), care conține:
     - „PACHETUL TĂU” și, pentru Impact, eticheta „★ Recomandat”
     - numele pachetului (sau „Personalizat”) și prețul / lună
     - butonul portocaliu „Vreau acest ritm →”, cu o strălucire portocalie
   - **Rigla:** o scală gradată cu valorile 10, 15, 20, 30, 40, 50, 60, 80, 100, 120, 140. Gradațiile și cifrele până la valoarea aleasă devin portocalii.
   - **Unda:** aproximativ 150 de bare subțiri (~4px), cu înălțimi variate, generate determinist (pseudo-random cu sin, nu `Math.random` la fiecare render).
     - Barele aprinse (până la cursor) au un gradient piersică → portocaliu și strălucire (box-shadow sau glow).
     - Barele neaprinse sunt gri foarte închis și mai scurte (~30% din înălțime).
     - Barele din apropierea cursorului sunt mai înalte, ca un „vârf” de volum.
     - Sub linia de bază, unda e reflectată, cu înălțime de ~38%, estompată cu mască.
   - **Linia de redare:** o linie verticală albă, strălucitoare, de la riglă până la slider, la poziția curentă. Deasupra ei e o etichetă albă „▶ 60 / lună”.
   - **Slider-ul:**
     - o pistă subțire, umplută cu portocaliu (cu strălucire) până la cursor
     - cursorul e un cerc alb mare, cu simbolul de pauză (două liniuțe) și un halo portocaliu
     - punctele celor 4 pachete stau pe pistă, iar cele depășite se aprind portocaliu
     - sub fiecare punct: numele pachetului și „N clipuri”; la Impact apare și „RECOMANDAT”
3. **Sub panou, pe fundal deschis, pe un rând:** „Ai nevoie și de site sau aplicație? | Website-uri de la **4.500 lei** | Aplicații de la **15.000 lei**”, iar în dreapta linkul „Cere o ofertă →”, spre contact.
4. **Note mici, în font mono, fiecare cu o bulină portocalie:** „Prețurile nu includ TVA” · „Bugetul pentru reclame este separat” · „Deplasările la distanțe mari de București se discută separat”.

## Scala slider-ului: logaritmică
Pachetele sunt la 10, 25, 60 și 140. Pe o scală liniară, primele două ar fi înghesuite în stânga. Folosește o scală logaritmică pentru poziția pe pistă:
`pos(v) = 0.06 + 0.92 * ln(v / 10) / ln(14)`, unde 0 e marginea stângă a pistei și 1 e marginea dreaptă.

Marginea de 6% din stânga asigură că și la 10 clipuri se aprind câteva bare. La tragere, convertește poziția înapoi în valoare și rotunjește la întreg. Rigla, punctele pachetelor, linia de redare și pragul de aprindere al undei folosesc toate aceeași funcție.

## Interacțiune și animație
- Slider-ul se trage cu mouse-ul și pe touch. Se poate da click oriunde pe pistă sau pe undă, iar slider-ul sare acolo.
- Folosește un element accesibil: `<input type="range" min="10" max="140" step="1">` stilizat sau un element cu `role="slider"` și `aria-valuemin`, `aria-valuemax`, `aria-valuenow` și `aria-valuetext` (de exemplu „60 de clipuri pe lună, pachetul Impact”).
- **Tastatură:**
  - săgețile mută valoarea cu ±1
  - Shift + săgeată sau PageUp / PageDown mută valoarea cu ±10
  - Home / End duc la 10 / 140
- Tot ce depinde de valoare se actualizează lin, în timp real: cifra, unda, strălucirea, rigla și cardul. Folosește doar `transform`, `opacity` și `filter` unde se poate.
- Valoarea inițială e 60 (Impact, recomandat).
- La `prefers-reduced-motion`: fără efectul de contor și fără pulsul cercurilor, doar actualizare directă.

## Mobil (sub ~768px)
- Panoul ocupă toată lățimea. Cifra mare se micșorează (~120px).
- Cardul pachetului trece sub cifră.
- Unda are mai puține bare (~60). Rigla păstrează doar 10, 25, 60 și 140.
- Slider-ul rămâne orizontal, cu cursorul suficient de mare pentru deget.
- Etichetele pachetelor se pot scurta, dar trebuie să rămână vizibile.
- Rândul cu site-uri și aplicații se așază pe verticală.

## La final
- Pornește site-ul local și verifică la 1440px lățime cele 5 poziții: 10, 25, 40, 60 și 140. Compară-le cu imaginile atașate.
- Verifică și varianta de mobil la 390px, plus navigarea cu tastatura.
- Confirmă că slider-ul **nu** sare automat între pachete (de exemplu că 37 rămâne 37).
- Spune-mi ce diferențe au rămas și unde e funcția `getPricing`, ca să completez prețurile pentru valorile dintre pachete.
