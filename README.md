# Statusmeldung für kevin-spinler.de

Bei einer Störung `status.json` bearbeiten (Stift-Symbol, dann „Commit changes“):

```json
{
  "active": true,
  "message": "Der Server wird gerade gewartet.",
  "expected": "heute gegen 18 Uhr"
}
```

- `message`: Text im Ausfall-Banner
- `expected`: optional, erscheint als „Voraussichtlich behoben: …“
- Nach der Störung `active` wieder auf `false` setzen

Die Änderung ist nach einigen Minuten sichtbar. Dieses Repo ist öffentlich.
