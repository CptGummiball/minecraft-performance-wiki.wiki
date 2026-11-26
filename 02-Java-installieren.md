# 2. Java installieren

## Schritt 1: Java-Version wählen

| Minecraft | Java-Hauptversion |
|---|---|
| 1.16.5 und älter | 8 (Pack-Vorgabe prüfen) |
| 1.17.x | 16 |
| 1.18–1.20.4 | 17 |
| 1.20.5–1.21.11 | 21 |
| 26.1–26.3 | 25 |
| Spätere Releases | Offizielle Anforderungen prüfen |

Installiere 21 und 25 nebeneinander, wenn du beide Versionsreihen spielst. Die mitgelieferte Java-Runtime muss nicht entfernt werden.

## Schritt 2: Automatische Installation (empfohlen für Windows mit WinGet)

1. Klicke oben im GitHub-Repository auf **Code**, dann auf die grüne Schaltfläche **Code → Download ZIP**. Entpacke das Archiv. Öffne die BAT nicht direkt im ZIP.
2. Öffne den Ordner `scripts` und lies `Install-Temurin.bat` bei Bedarf zuerst im Editor.
3. Doppelklicke auf `Install-Temurin.bat`.
4. Bestätige die Installation beider JDKs mit `J`. Internetzugang und Microsoft WinGet (App Installer) sind erforderlich. Windows kann eine UAC-Bestätigung verlangen.
5. Am Ende werden die gefundenen Temurin-Versionen und ihre `java.exe`- sowie `javaw.exe`-Pfade ausgegeben. Kopiere den passenden Pfad in eine lokale Notiz.
6. Bei einem Fehler verwende die manuelle Methode unten. Das Skript verändert keine Launcherprofile und keine GPU-Einstellungen.

Das Skript verwendet die exakten WinGet-Paket-IDs von Eclipse Adoptium und akzeptiert nach deiner Zustimmung die Paket- und Quellenvereinbarungen. Bereits vorhandene, im Standardordner verifizierte JDKs werden übersprungen. Das Skript aktualisiert sie nicht automatisch. Die MSI-Installer können PATH oder Dateizuordnungen entsprechend ihren Standardoptionen ändern; das Skript selbst setzt kein `JAVA_HOME`.

## Alternative: Manuell installieren

1. Öffne [Adoptium Temurin Downloads](https://adoptium.net/de/temurin/releases/).
2. Wähle **21** oder **25**, Betriebssystem Windows, Architektur x64 (ARM64 nur für entsprechend unterstützte Systeme), Pakettyp JDK, HotSpot, MSI.
3. Starte den Installer und folge den Schritten. Wiederhole das für die andere Version.

![Bildplatzhalter: Adoptium-Downloadfilter mit JDK, Windows und Java-Version](images/04-adoptium.png)

## Schritt 3: Installationspfad ermitteln und testen

1. Öffne den Explorer (`Win + E`).
2. Gib `C:\Program Files\Eclipse Adoptium` in die Adressleiste ein.
3. Öffne den Ordner, dessen Name mit `jdk-21` bzw. `jdk-25` beginnt, dann `bin`.
4. Klicke auf die Adressleiste, tippe `powershell` und drücke Enter.
5. Gib `./java.exe -version` ein. Die Ausgabe sollte Temurin und die erwartete Hauptversion zeigen.
6. Für Modrinth/CurseForge den tatsächlichen vollständigen Dateipfad verwenden, nicht den Ordner und nicht einen Beispielpfad mit Platzhaltern.

![Bildplatzhalter: Explorer mit java.exe und javaw.exe im bin-Ordner](images/05-java-bin.png)

*Bildplatzhalter: Explorer mit java.exe und javaw.exe im bin-Ordner*
## Warum Temurin?

Ein Praxisvergleich zeigte schlechtere FPS, RAM-Verhalten und GC-Ruckler mit Modrinths eingebautem Zulu, besonders mit Iris; bei CurseForge war zwischen Zulu und Temurin kein Unterschied feststellbar. Das ist eine individuelle Beobachtung. Beide verwenden HotSpot; mögliche Ursachen sind Patchstand, Argumente oder GPU-Zuweisung. Deshalb zunächst identische Einstellungen vergleichen und bei Bedarf zu der ursprünglichen Runtime zurückwechseln.

Quellen: [Adoptium – Installation](https://adoptium.net/installation), [WinGet install](https://learn.microsoft.com/de-de/windows/package-manager/winget/install), [Mojang 26.1](https://www.minecraft.net/de-de/article/minecraft-java-edition-26-1).

---

[1. Vorbereitung](01-Vorbereitung) · [Startseite](Home) · [3. Modrinth einstellen](03-Modrinth)
