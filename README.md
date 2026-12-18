# Inoffizielle Builds für Galaxy S10 (beyond1lte) und Galaxy Tab S6 Lite (gta4xlwifi)

Hier gibt es **inoffizielle Testbuilds** von LineageOS und Evolution X für

- **Samsung Galaxy S10** (`beyond1lte`, SM-G973F)
- **Samsung Galaxy Tab S6 Lite WLAN** (`gta4xlwifi`, SM-P610)

Die Dateien hängen an den [Releases](../../releases). In diesem Repository liegt **kein Quellcode**, nur die Builds und diese Hinweise.

> ⚠️ Es sind Testbuilds für eine kleine Testergruppe. Benutzung auf eigene Gefahr. Vorher unbedingt ein Backup machen.

## Varianten

| Variante | Inhalt |
|---|---|
| `…-MindTheGapps.zip` | LineageOS mit Google-Diensten (MindTheGapps) |
| `…-vanilla.zip` | LineageOS ohne Google-Dienste |
| `EvolutionX-…zip` | Evolution X (mit Google-Diensten) |

Pro Variante gibt es eine passende `recovery-….img`, eine `vbmeta-….img` und eine `.sha256sum`-Datei.

## Installation (Kurzfassung)

1. Bootloader entsperren (OEM-Entsperrung in den Entwickleroptionen, danach im Download-Modus).
2. Gerät in den **Download-Modus** bringen und die passende `recovery-….img` und `vbmeta-….img` flashen, z. B. mit Heimdall:
   `heimdall flash --RECOVERY recovery-….img --VBMETA vbmeta-….img --no-reboot`
3. Direkt in die **Recovery** booten (S10: Bixby + Lautstärke hoch + Power).
4. Bei der Erstinstallation oder beim Wechsel zwischen LineageOS und Evolution X: **Factory reset → Format data**.
5. **Apply update → Apply from ADB** und am PC: `adb sideload <zip>`
6. Neu starten.

Prüfsumme vor dem Flashen kontrollieren: `sha256sum -c <datei>.sha256sum`

## Hinweise

- LineageOS- und Evolution-X-Builds sind mit **unterschiedlichen Schlüsseln** signiert. Ein Wechsel zwischen beiden geht nur mit **Format data**.
- Updates innerhalb derselben Variante gehen ohne Datenverlust per Sideload.

## Credits

Diese Builds bauen auf der Arbeit vieler Leute auf, siehe die Release-Notizen. Besonderer Dank an **LineageOS**, **Tim Zimmermann (Linux4)** für die Gerätebäume und alle, deren Commits darin stecken.

---

*English:* Unofficial test builds of LineageOS 24.0 and Evolution X for the Galaxy S10 (beyond1lte) and Galaxy Tab S6 Lite Wi-Fi (gta4xlwifi). Downloads are in [Releases](../../releases). Use at your own risk.
