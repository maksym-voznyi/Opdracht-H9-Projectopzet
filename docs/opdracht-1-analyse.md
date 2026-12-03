# Opdracht 1: herken de fouten

## Problemen
1. `config.php` met het database-wachtwoord staat in de root. Het kan publiek bereikbaar zijn en in Git terechtkomen.
2. `login_backup_old.php` is een oude kopie. Die kan lekken of oude fouten bevatten. Git bewaart oude versies al.
3. `test.php` is een testbestand tussen de echte code. Bezoekers kunnen het openen en gevoelige informatie zien.
4. `database.sql` staat in de root. Als het gedownload kan worden, liggen de structuur en mogelijk gegevens op straat.
5. Alle bestanden staan door elkaar. Zonder mappen is het onoverzichtelijk en lastig samenwerken.
6. Er is geen `.gitignore`, `README.md` of documentatie. Geheimen kunnen worden gecommit en een collega weet niet hoe het project werkt.

## Verbeterde structuur
```
project/
├── public/
│   ├── index.php
│   └── assets/
│       ├── css/style.css
│       └── js/script.js
├── src/
│   ├── classes/User.php
│   └── config/
│       ├── config.php          (in .gitignore)
│       └── config.example.php  (zonder wachtwoord)
├── database/
│   └── schema.sql              (alleen structuur)
├── docs/
├── .gitignore
└── README.md
```
`login_backup_old.php` en `test.php` worden verwijderd.
