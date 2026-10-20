# Aktuálisan elfogadott éles verzió — T70 · 2026-10-21

Document ID: HWI4U-WIKI-PRODUCTION-021 · Version: 1 · 2026-10-21

A felhasználó kérte az aktuális TEST-verzió éles átvételét. Éles kiválasztás: **HWI4U0.21.0**, pontos kiadás `270e8dab58c05fd2ecea678d8b46e5afbd0287cb4dcd0b4407e574a540e87834`, célséma **26**. A jelölt egyezett az aktuális TEST-indítási bizonylattal; mind a **191 átvételi teszt** sikeres. Ellenőrzött teljes mentés és elkülönített migrációs próba minden eredeti értéket megőrzött. Csak szoftver/migráció került át; mindkét adatbázis bájtjai és a TEST-kiválasztás változatlan. TEST-rekordok, címkék, modellprofilok és beállítások nem kerültek másolásra.

Nyissa meg az éles klienst, vagy futó kliensben válassza a **Frissítés alkalmazása** műveletet. A meglévő ablak a felügyelt újraindításig kötött marad. Mentés/Elvetés/Szerkesztés folytatása megmarad. A26-os sémára történő rendezett migráció előtt ellenőrzött teljes mentés készül; zárolás biztonságosan halaszt. Futó kliens mögötti migráció nem történt. Korábbi változatlan0.18.0 megmarad, de26-os sémát nem nyithat: visszaállításhoz kompatibilis korábbi teljes mentést új könyvtárba állítson helyre. Helyi mentés nem független külső védelem.

Tartalom: névjavaslat/címkék; Alap/Részletek és Megtekintés/Szerkesztés; rögzített Mentés/Elvetés; összecsukható életciklus; klasszikus bal oldali menük; egyértelmű forráskövetelmény; külső nyelvi katalógusok és ellenőrzésoptimalizálás. Helyi telepítés nem olvaszt össze GitHub-ágat és nem telepít másik PC-re. Külön Windows-main javítás PR63 nem része a jelöltnek. Régi verzióállapotok történetiek, ez a szakasz felülírja őket.

[CI](https://github.com/aniziusz/hwi4u/actions/runs/39466803564) · [Source](https://github.com/aniziusz/hwi4u/tree/d57b1478c3bc01210b29ec5eacc4cd762f94ae69)
