# OmniTV

IPTV-Player für Android und Windows. Diese Ablage enthält **keinen Quelltext** der Anwendung —
sie dient allein dazu, die fertigen Fassungen bereitzustellen, damit die App sich selbst
aktualisieren kann.

Die jeweils neueste Fassung liegt unter [Releases](../../releases).

---

## Rechtliches

OmniTV ist urheberrechtlich geschützt. Copyright © 2026 Schmenkman — alle Rechte vorbehalten.

Die hier bereitgestellten Fassungen dürfen heruntergeladen, installiert und privat genutzt werden.
Nicht erlaubt sind das Vervielfältigen, Bearbeiten und Weiterverbreiten der Anwendung, das
Veröffentlichen in App-Stores sowie das Zurückgewinnen und Weiterverwenden des Quelltextes. Die
vollständigen Bedingungen stehen in der Datei [LICENSE](LICENSE).

Dass die fertigen Fassungen hier öffentlich bereitliegen, damit die App sich selbst aktualisieren
kann, ist keine Freigabe des Werkes.

Die im Folgenden genannten Fremdbibliotheken sind davon **nicht** betroffen — für sie gelten
ausschließlich ihre eigenen Lizenzen.

---

## Verwendete Fremdbestandteile und ihre Lizenzen

OmniTV verwendet freie Bibliotheken anderer Urheber. Deren Lizenzen verlangen, dass sie genannt
werden und dass ihr Quelltext zugänglich ist. Das betrifft **ausschließlich diese Bibliotheken**,
nicht OmniTV selbst.

### VLC / libVLC — LGPL v2.1 oder später

Die Abspiel-Engine für Formate, die der Systemdecoder nicht beherrscht.

- Lizenztext: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html
- Quelltext: https://code.videolan.org/videolan/vlc
- Projektseite: https://www.videolan.org/vlc/

Die Bibliothek wird unverändert eingebunden und liegt als eigenständige Datei neben der
Anwendung. Sie lässt sich durch eine andere Fassung ersetzen, ohne dass OmniTV neu gebaut werden
muss — genau das verlangt die LGPL bei einer solchen Einbindung.

### FFmpeg — LGPL v2.1 oder später

Software-Decoder für Tonformate, für die viele Geräte keinen eigenen mitbringen: AC3, E-AC3, DTS,
TrueHD und weitere.

- Lizenztext: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html
- Quelltext: https://ffmpeg.org/download.html
- Auf Android in der Fassung von Jellyfin: https://github.com/jellyfin/jellyfin-androidx-media

### AndroidX Media3 / ExoPlayer — Apache-Lizenz 2.0

Die vorrangige Abspiel-Engine auf Android.

- Lizenztext: https://www.apache.org/licenses/LICENSE-2.0
- Quelltext: https://github.com/androidx/media

### Weitere Bestandteile unter Apache-Lizenz 2.0

Kotlin, Jetpack Compose, Compose Multiplatform, Room, OkHttp, Coil und vlcj — sämtlich unter
https://www.apache.org/licenses/LICENSE-2.0. Die Quelltexte liegen bei den jeweiligen Projekten.

---

## Quelltext der Bibliotheken anfordern

Wer den Quelltext der oben genannten LGPL-Bestandteile in der Fassung möchte, die in einer
ausgelieferten Version steckt, bekommt ihn über die verlinkten Projektseiten. Die Bibliotheken
werden unverändert übernommen; eigene Änderungen daran gibt es nicht.
