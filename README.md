# Coiffeur Shana — Website-Entwurf

**Unverbindlicher Gestaltungsvorschlag. Kein offizieller Auftritt des Salons.**

---

## Wichtiger Hinweis / Important notice

Dieses Repository enthält einen **nicht beauftragten Entwurf** für eine
Website des Coiffeursalons *Coiffeur Shana*, Bahnhofstrasse 9, 9470 Buchs SG.

- Es besteht **keine geschäftliche Verbindung** zum Salon.
- Dies ist **nicht** die offizielle Website von Coiffeur Shana.
- **Name, Logo und alle Fotos gehören dem Salon.** Die Bilder stammen aus dem
  öffentlichen Google-Unternehmensprofil des Salons und werden hier
  ausschliesslich verwendet, um dem Inhaber den Entwurf zu zeigen.
- Die Seite ist per `robots.txt` und `noindex` von Suchmaschinen ausgeschlossen,
  damit sie nicht mit dem echten Google-Eintrag des Salons konkurriert.

Sollte der Salon die Entfernung wünschen, wird dieses Repository gelöscht.
Kontakt über die Profilseite des Repository-Inhabers.

> *This is an unsolicited design proposal, not an official website. The salon's
> name, logo and photographs belong to the salon. It is excluded from search
> engines and will be removed on request.*

---

## Was hier drin ist

```
index.html      Die komplette Seite — eine Datei, kein Build nötig
images/         Die Fotos
robots.txt      Sperrt Suchmaschinen aus
```

Zum Anschauen: `index.html` im Browser öffnen. Mehr braucht es nicht.

## Was die Seite kann

- **Öffnungszeiten, die sich selbst erklären.** Ein Satz im Klartext
  („Heute ist Samstag. Jetzt geöffnet bis 17:00 Uhr.") plus eine Wochenliste
  mit Zeitachse und einer Linie auf der aktuellen Uhrzeit. Alles im Browser
  berechnet, in der Zeitzone Europe/Zurich — unabhängig davon, wo der Besucher
  gerade sitzt. Kein Server, keine Wartung.
- **Galerie mit Lichtkasten** — Pfeiltasten, Escape, Fokus kehrt zurück.
- **Ein Fingertipp zum Anrufen** und zur Route, feste Leiste auf dem Handy.
- **Strukturierte Daten** (`schema.org/HairSalon`) für Google.
- Reagiert auf `prefers-reduced-motion`, sichtbarer Tastaturfokus,
  kein horizontales Scrollen von 375 px bis 1900 px.

## Öffnungszeiten ändern

Alles an einer Stelle, im `<script>` am Ende von `index.html`:

```js
var HOURS = [ null, [9,19], [9,19], [9,20], [9,19], [9,20], [9,17] ];
//            So     Mo       Di       Mi       Do       Fr       Sa
```

`null` heisst geschlossen. Der Rest der Seite — Statusanzeige, Wochenliste,
Anruf-Leiste, strukturierte Daten — richtet sich automatisch danach.

## Noch offen

Die Preise für Bart, Kinderhaarschnitt und Maschinenschnitt stehen als
„Preis im Salon". Die entsprechenden Zeilen sind in `index.html` mit
`HINWEIS AN DEN INHABER` markiert.
