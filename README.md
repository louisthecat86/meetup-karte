# Einundzwanzig Meetup-Karte

Interaktive Karte der Einundzwanzig-Meetups in Deutschland, Österreich und der Schweiz. Jeder Kreis ist ein Meetup, seine Größe die Zahl der Personen, die ihre Teilnahme freiwillig über Nostr veröffentlicht haben. Linien verbinden Städte, deren Meetups dieselben Leute besucht haben.

## Woher die Daten kommen

- **Teilnahmen:** Nostr-Ereignisse `kind 30079`, die die [Einundzwanzig Meetup App](https://github.com/louisthecat86/Einundzwanzig-Meetup-App) veröffentlicht, wenn jemand ein Badge sammelt und zustimmt. Die Seite liest sie im Browser direkt von den vier Standard-Relays der App:
  - `wss://relay.damus.io`
  - `wss://nos.lol`
  - `wss://relay.nostr.band`
  - `wss://nostr.einundzwanzig.space`
- **Orte und Koordinaten:** `https://portal.einundzwanzig.space/api/mobile/meetups`. Ist die Liste nicht abrufbar, nutzt die Seite eine eingebaute Tabelle bekannter Meetup-Städte.
- **Namen:** öffentliche Nostr-Profile (`kind 0`), nicht geprüft.

Events zählen nicht als Begegnung, nur Meetups, genau wie im Vertrauensnetzwerk der App. Es gibt keinen Server und kein Tracking. Alles passiert im Browser der Besucher.

Ist kein Relay erreichbar, zeigt die Seite deutlich markierte Beispieldaten.

## Selbst hosten

Die ganze Seite ist eine einzige Datei: `index.html`. Sie lässt sich auf jedem statischen Webspace ablegen, hier über GitHub Pages (Branch `main`, Ordner `/`).
