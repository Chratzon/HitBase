# HitBase

Musik-Zeitleisten-Partyspiel als PWA – Song hören, Erscheinungsjahr schätzen, in die Zeitleiste einsortieren. Die Musik kommt über Spotify (Premium) vom Handy des Spielleiters.

<p>
<img src="screenshots/03_team_ist_dran.jpg" width="180">
<img src="screenshots/05_token_setzen.jpg" width="180">
<img src="screenshots/06_aufloesung.jpg" width="180">
<img src="screenshots/20_aelter_juenger_raten.jpg" width="180">
</p>

## Spielmodi

- **👥 Teams** – 2 bis 4 Teams spielen reihum. Andere Teams können mit Tokens gegenhalten, wenn sie eine Platzierung für falsch halten. Wer zuerst die eingestellte Zahl Karten hat, gewinnt.
- **🎧 Solo** – allein die Zeitleiste aufbauen, mit Leben, Serie und Rekorden. Ziel 10/15/20 Karten oder endlos.
- **⚖️ Älter oder jünger?** – ein Song ist bekannt, der nächste läuft verdeckt: älter oder jünger? Serie mit 1, 3 oder 5 Leben.

**Varianten** (für Teams und Solo, kombinierbar):

- **🎬 Intro-Raten** – der Song stoppt nach 5/10/15 s. Richtig ohne „Ganzer Song“ = +1 Token.
- **⏱ Blitzrunde** – Countdown 10/20/30 s zum Einsortieren, sonst ist die Karte weg.

## Songs

- 211 eingebaute Songs (deutsch und international) mit Original-Erscheinungsjahr – die Jahre stehen fest im Code, Spotify liefert nur Wiedergabe, Cover und Länge.
- Eigene Spotify-Playlists importieren (nur eigene oder gemeinsame Playlists – Spotify-Regel). Jahre lassen sich in der App korrigieren.

## Einrichtung

1. **GitHub Pages aktivieren:** Settings → Pages → Source „Deploy from a branch“ → Branch `main`, Ordner `/ (root)`.
   Die App läuft dann unter `https://chratzon.github.io/HitBase/`.
2. **Spotify-App anlegen** auf [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) (Konto mit Premium):
   - Redirect URI: `https://chratzon.github.io/HitBase/` (exakt so, inkl. Groß-/Kleinschreibung und Schrägstrich)
   - API: „Web API“ anhaken
   - User Management: E-Mail des Spielleiter-Kontos eintragen
3. In HitBase unter **⚙️ Spotify** die Client ID eintragen und verbinden.
4. Vor dem Spiel einmal die Spotify-App auf dem Handy öffnen, damit es als Abspielgerät erkannt wird.

Ohne Spotify-Verbindung läuft das Spiel im Testmodus (ohne Musik).

## Technik

- Eine einzige `index.html` (HTML/CSS/JS, keine Abhängigkeiten), dazu `manifest.webmanifest`, `sw.js` und Icons.
- Spotify-Anmeldung per Authorization Code mit PKCE direkt im Browser – kein Server, keine Secrets.
- Spielstand, Einstellungen, Rekorde und Zugangsdaten liegen nur lokal im Browser (localStorage).
- Spotify Development Mode (seit Februar 2026): Premium nötig, max. 5 freigeschaltete Nutzer, Playlists nur eigene/gemeinsame.

Alle Screenshots liegen im Ordner [`screenshots/`](screenshots/).
