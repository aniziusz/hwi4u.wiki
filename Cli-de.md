# CLI

Document ID: HWI4U-CLI · Version: 1 · 2026-10-18

CLI-Beispiele verwenden Wegwerfdatenbank, keine Live-Produktion. Bei altem Schema passende fixierte Quelle verwenden. --help zeigt Fakten-/Komponentenbefehle. JSON/SQL portabel, Datenbanksicherung ohne Anhänge.

```sh
python inventory.py --help
python inventory.py --db /absolute/new/demo.sqlite3 init
python inventory.py --db /absolute/new/demo.sqlite3 add-device --name example-device --source "FICTIONAL DEMONSTRATION"
python inventory.py --db /absolute/new/demo.sqlite3 list
python inventory.py --db /absolute/new/demo.sqlite3 check
python inventory.py --db /absolute/new/demo.sqlite3 export --directory /absolute/new/export-directory
python inventory.py --db /absolute/new/demo.sqlite3 backup-bundle --output /absolute/new/full-backup.zip
```

[README](https://github.com/aniziusz/hwi4u/wiki/Overview-de)


---

Öffentlicher Dokumentationsstand für **0.18.0**. Standardbranch kann älter sein; exakter Quellstand auf der Wikistartseite. Kein privates Inventar/Belegmaterial enthalten.

[Source / Quelle / Forrás](https://github.com/aniziusz/hwi4u/blob/c5afa997561d8ddf503ae4e1cc6993277d35baed/docs/CLI.de.md) · [Home](https://github.com/aniziusz/hwi4u/wiki/Home-de)
