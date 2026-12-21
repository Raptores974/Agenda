<p align="center"><img src="docs/banner.png" alt="Agenda : l’agenda scolaire perpétuel pour l’Apple Pencil" width="100%"></p>

<p align="center">
  <a href="#-français">Français</a> · <a href="#-english">English</a> ·
  <a href="https://raptores974.github.io/Agenda/">Ouvrir l’agenda / Open the planner</a>
</p>

---

## 🇫🇷 Français

**Agenda** est un agenda scolaire pour iPad sur lequel on écrit ses devoirs à l’Apple Pencil, comme sur un vrai cahier. Il fonctionne d’une année scolaire à l’autre, sans compte et sans connexion.

### Fonctionnalités

- **Une page par jour** du lundi au vendredi, une page pour le week-end. En paysage, l’agenda s’ouvre en double page ; en portrait, page par page.
- **On tourne les pages** d’un glissement du doigt, avec les coins pliés ou les flèches du clavier. Des onglets mènent directement à un mois.
- **Agenda perpétuel** : il s’ouvre sur l’année scolaire en cours. On change d’année avec les flèches du calendrier, en tournant la page au bout de l’année, ou avec le bouton « Aujourd’hui ».
- **Calendrier zone B** : vacances scolaires, ponts et rentrées, avec un compte à rebours jusqu’aux prochaines vacances. Les jours fériés (Pâques, Ascension et Pentecôte compris) sont calculés pour toutes les années.
- **Outils d’écriture** : 4 stylos, 3 surligneurs, une gomme, 3 épaisseurs, annuler et rétablir. L’écriture suit la pression du stylet.
- **Papier au choix** : lignes, Seyès, petits carreaux ou uni.
- **Écrire au doigt** en option. Par défaut, seul l’Apple Pencil écrit et le doigt tourne les pages.
- **Hors connexion** : une fois installé, l’agenda marche sans internet.
- **Copie de sauvegarde** : les pages restent sur l’iPad ; on peut les exporter dans Fichiers et les réimporter.

### Installation sur iPad

1. Ouvrez <https://raptores974.github.io/Agenda/> dans Safari.
2. Touchez **Partager**, puis **Sur l’écran d’accueil**.
3. Ouvrez l’agenda depuis sa nouvelle icône. Safari et l’app installée ne partagent pas leurs pages : écrivez toujours depuis l’icône.

### Ajouter une année scolaire

Les vacances changent chaque année. Quand le ministère publie un nouveau calendrier ([education.gouv.fr](https://www.education.gouv.fr/calendrier-scolaire)), ajoutez une ligne à l’objet `CAL` au début du script de `index.html` : la date de rentrée et, pour chaque période, la fin des cours puis la reprise. Une année absente affiche quand même ses jours fériés et le signale dans le calendrier.

Années renseignées : 2025–2026, 2026–2027, 2027–2028.

### Technique

Une seule page web (`index.html`), sans dépendance ni étape de compilation. Les traits sont enregistrés dans IndexedDB, rangés par date. `sw.js` garde l’app disponible hors connexion. Pour la tester sur un ordinateur : `python3 -m http.server`, puis ouvrez <http://localhost:8000>.

---

## 🇬🇧 English

**Agenda** is a school planner for iPad where you write your homework with Apple Pencil, just like in a paper diary. It carries on from one school year to the next, with no account and no internet connection needed. The interface is in French and follows the French school calendar (zone B).

### Features

- **One page per day** from Monday to Friday, one page for the weekend. In landscape the planner opens as a two-page spread; in portrait, one page at a time.
- **Turn pages** with a finger swipe, the folded corners or the arrow keys. Month tabs jump straight to a month.
- **Perpetual planner**: it opens on the current school year. Switch years with the arrows in the calendar, by turning past the last page of the year, or with the “Aujourd’hui” (Today) button.
- **French zone B calendar**: school holidays, long weekends and back-to-school days, with a countdown to the next holidays. Public holidays (including Easter, Ascension and Whit Monday) are computed for every year.
- **Writing tools**: 4 pens, 3 highlighters, an eraser, 3 stroke widths, undo and redo. Strokes follow pencil pressure.
- **Paper styles**: lined, Seyès (French ruled), grid or plain.
- **Finger writing** is optional. By default only Apple Pencil writes and your finger turns pages.
- **Works offline** once installed.
- **Backup copy**: pages stay on the iPad; export them to Files and import them back.

### Install on iPad

1. Open <https://raptores974.github.io/Agenda/> in Safari.
2. Tap **Share**, then **Add to Home Screen**.
3. Open the planner from its new icon. Safari and the installed app don’t share their pages, so always write from the icon.

### Adding a school year

Holidays change every year. When the French ministry publishes a new calendar, add one line to the `CAL` object at the top of the script in `index.html`: the back-to-school date and, for each holiday, the last day of classes and the day classes resume. A year without data still shows its public holidays and says so in the calendar.

Years included: 2025–2026, 2026–2027, 2027–2028.

### Technical notes

A single web page (`index.html`) with no dependencies and no build step. Strokes are stored in IndexedDB, keyed by date. `sw.js` keeps the app available offline. To try it on a computer: `python3 -m http.server`, then open <http://localhost:8000>.

---

## Licence / License

[MIT](LICENSE) © 2026 Raptores974
