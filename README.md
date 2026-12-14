# Baustellenrechner

Einfache Offline-PWA für Handwerker.

- Fliesen, Estrich, Beton Kalkulation
- Baustellen-Ordner (lokal gespeichert)
- JSON-Export
- Angebot als PDF über Browser-Druck

**So einfach wie möglich.** Ein Feld, ein Tipp. Läuft komplett offline im Browser.

## Deployment auf Vercel

1. Gehe zu [vercel.com](https://vercel.com) und logge dich ein (GitHub-Account).
2. Klicke auf **Add New → Project**.
3. Wähle dieses Repo `baustellenrechner`.
4. Framework Preset: **Other** (oder Static).
5. Deploy klicken.

Fertig. Die App läuft unter einer `*.vercel.app` URL und ist sofort testbereit mit dem Fliesenleger.

Daten bleiben lokal auf dem Gerät (localStorage).
