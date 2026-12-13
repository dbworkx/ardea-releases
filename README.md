# ARDEA für macOS

Hier liegen die fertigen Versionen von ARDEA. Der Quellcode liegt nicht hier.

**Voraussetzung:** ein Mac mit Apple-Chip (M1 oder neuer) und macOS 13.4 oder neuer.

## Installieren

1. **[ARDEA.dmg herunterladen](https://github.com/dbworkx/ardea-releases/releases/latest/download/ARDEA.dmg)**
2. Die DMG öffnen und **ARDEA** auf den Ordner **Applications** ziehen.
3. ARDEA im Ordner **Programme** per Doppelklick öffnen.
   macOS meldet, dass es ARDEA nicht prüfen kann. Klicke auf **Fertig** (nicht auf „In den Papierkorb legen“).
4. Öffne **Systemeinstellungen → Datenschutz & Sicherheit** und scrolle nach unten zum Abschnitt **Sicherheit**.
   Dort steht „ARDEA wurde blockiert …“. Klicke auf **Dennoch öffnen** (je nach macOS-Version auch „Trotzdem öffnen“)
   und bestätige mit deinem Passwort oder Touch ID.
5. Im nächsten Fenster noch einmal **Dennoch öffnen**. Ab jetzt startet ARDEA ganz normal.

## Updates

ARDEA sucht selbst nach neuen Versionen und lädt sie im Hintergrund. Ist eine fertig, erscheint unten rechts
„ARDEA … ist bereit“. Ein Klick auf **Neu starten** installiert sie sofort, sonst beim nächsten Beenden.
Von Hand: Menü **ARDEA → Nach Updates suchen …**

Die Freigabe aus Schritt 4 brauchst du nur bei der ersten Installation.

## Warum fragt macOS nach?

ARDEA ist mit einem eigenen Zertifikat signiert, nicht mit einem bei Apple registrierten. macOS kennt den
Absender deshalb nicht und lässt dich einmal selbst entscheiden.

ARDEA schickt keine Nutzungsdaten weg. Für Updates fragt es nur dieses Repository nach der neuesten Version.
