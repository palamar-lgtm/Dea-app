# DEA Reinigungen – Webseite

Öffentliche Webseite von **dea-reinigungen.ch**. Jede Änderung im Branch `main` ist nach spätestens 1 Minute auf dea-reinigungen.ch sichtbar. Das Repo muss **öffentlich** bleiben, sonst kann die Seite die Dateien nicht laden.

## Dateien

- `index.html` – die ganze Seite (HTML, CSS, JavaScript in einer Datei)
- `logo.png` – Logo

Weitere Seiten, Bilder oder Ordner dürfen frei ergänzt werden (z. B. `/leistungen/index.html`, `/bilder/team.jpg`). Es gibt keinen Build-Schritt: Was im Repo liegt, wird genau so ausgeliefert. Kein Server-Code möglich, nur statische Dateien (HTML, CSS, JS, Bilder, Schriften, PDF). Einzelne Datei max. 15 MB.

## Anfrageformular (bitte beibehalten)

Das Formular schickt die Anfrage an den geschützten Bereich von DEA:

```
POST https://dea-app.onrender.com/anfrage
Content-Type: application/json

{
  "name": "…",        // Pflicht
  "email": "…",       // E-Mail oder Telefon ist Pflicht
  "telefon": "…",
  "firma": "…",
  "leistung": "…",
  "ort": "…",
  "nachricht": "…",
  "website": ""       // Spam-Falle: unsichtbares Feld, muss leer bleiben
}
```

Antwort: `{"ok":true}` oder `{"error":"…"}` mit Status 400/429. Das Formular darf neu gestaltet werden, solange es diese Felder an diese Adresse schickt. Die eingegangenen Anfragen sieht nur DEA.

## Hinweise

- Die Pfade `/konto`, `/login`, `/app` und `/api/…` sind reserviert und führen zum geschützten Bereich von DEA.
- Den Link «Login» im Fuss (zu `https://dea-app.onrender.com/konto`) bitte behalten – er ist für die Mitarbeitenden.
- Keine Tracking- oder Werbe-Skripte ohne Rücksprache mit DEA (Datenschutz).
- Telefonnummern, Adressen und Leistungen nur nach Rücksprache mit DEA ändern.
