# 5. GPU zuweisen

## Schritt 1: Tatsächlich verwendete Java-Datei finden

1. Starte dein Modpack bis ins Hauptmenü.
2. Drücke `Strg + Shift + Esc`, öffne **Details** und suche `javaw.exe` oder `java.exe`. Bei mehreren Java-Prozessen identifiziere Minecraft anhand der PID bzw. Auslastung (andere Java-Programme schließen, sofern möglich).
3. Rechtsklick auf den Prozess → **Dateipfad öffnen**. Notiere den Ordner und die EXE.
4. Beende Minecraft.

## Schritt 2: Windows-Grafikpräferenz einstellen

1. Drücke `Win + I` → **System → Anzeige/Bildschirm → Grafik**. Unter Windows 10 heißt der Eintrag ggf. **Grafikeinstellungen**.
2. Füge eine Desktop-App hinzu und wähle **Durchsuchen**.
3. Wähle die zuvor ermittelte Java-EXE. Wenn mehrere Instanzen beide Dateien nutzen, füge sowohl `java.exe` als auch `javaw.exe` hinzu.
4. Öffne den Eintrag → **Optionen** bzw. GPU-Präferenz → **Hohe Leistung**. Kontrolliere den Namen der gewünschten Grafikkarte (AMD/NVIDIA/Intel). Speichere.

## Schritt 3: Ergebnis überprüfen

1. Starte Minecraft neu und betrete eine Welt.
2. Drücke `F3`; bei neuen Minecraft-Versionen ggf. die entsprechenden Debug-Einträge einblenden. Prüfe den Renderer/GPU-Namen.
3. Im Task-Manager unter Details die Spalten GPU und GPU-Engine einblenden. Vergleiche die GPU-Nummer mit **Leistung**.

Die GPU-Präferenz gilt pro EXE-Pfad, nicht pro Instanz. Nach einem Java-Update kann der Pfad wechseln. Bei nur einer GPU gibt es nichts umzuschalten. Bei Desktop-PCs den Monitor nach Möglichkeit an die dedizierte Grafikkarte anschließen; bei Notebooks Netzteil nutzen. Die Launcher-App selbst auf hohe Leistung zu setzen genügt nicht. Die Präferenz ist kein garantiertes Umschalten – maßgeblich ist der tatsächlich genutzte Renderer.

Quelle: [Microsoft – Grafikoptionen](https://support.microsoft.com/de-de/windows/hardware/display-graphics/optimizations-for-windowed-games-in-windows-11).

---

[4. CurseForge einstellen](04-CurseForge) · [Startseite](Home) · [6. RAM und JVM-Startparameter](06-RAM-und-JVM)
