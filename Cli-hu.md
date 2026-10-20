# CLI

Document ID: HWI4U-CLI · Version: 1 · 2026-10-18

CLI-példa eldobható adatbázison, nem élő leltáron. Régi sémához megfelelő rögzített kód. --help a tény/alkatrészműveleteket is mutatja. JSON/SQL hordozható, adatbázismásolat melléklet nélkül.

```sh
python inventory.py --help
python inventory.py --db /absolute/new/demo.sqlite3 init
python inventory.py --db /absolute/new/demo.sqlite3 add-device --name example-device --source "FICTIONAL DEMONSTRATION"
python inventory.py --db /absolute/new/demo.sqlite3 list
python inventory.py --db /absolute/new/demo.sqlite3 check
python inventory.py --db /absolute/new/demo.sqlite3 export --directory /absolute/new/export-directory
python inventory.py --db /absolute/new/demo.sqlite3 backup-bundle --output /absolute/new/full-backup.zip
```

[README](https://github.com/aniziusz/hwi4u/wiki/Overview-hu)


---

Nyilvános dokumentációs pillanatkép **0.18.0**-hoz. Alapértelmezett ág régebbi lehet; pontos forrás a kezdőlapon. Privát leltár/bizonyíték nincs benne.

[Source / Quelle / Forrás](https://github.com/aniziusz/hwi4u/blob/c5afa997561d8ddf503ae4e1cc6993277d35baed/docs/CLI.hu.md) · [Home](https://github.com/aniziusz/hwi4u/wiki/Home-hu)
