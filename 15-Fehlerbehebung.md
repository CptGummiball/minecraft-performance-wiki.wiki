# 15. Fehlerbehebung

## Schritt 1: Die letzte Änderung rückgängig machen



- Die zuletzt hinzugefügte Mod bzw. Einstellung zuerst zurücknehmen.
- `logs/latest.log`, Crash-Report und Launcher-Startprotokoll prüfen; vor dem Teilen private Pfade, Benutzernamen, Serveradressen und Zugangsdaten entfernen.
- Java-Version, Modloader, doppelte Mod-JARs und Abhängigkeiten kontrollieren.
- Shader deaktivieren und erneut starten. Wenn der Fehler bleibt, optionale Rendering-Mods einzeln deaktivieren.
- Bei unbekannter Ursache eine Kopie der Instanz schrittweise auf die Basis-Mods reduzieren. Bei großen Modlisten können Gruppen halbiert werden; erforderliche Abhängigkeiten zusammenlassen und keine wichtige Welt ohne Content-Mods öffnen.
- Bei Worldgen-Problemen die Weltkopie aus dem Backup wiederherstellen.

## Schritt 2: Häufige Fehlermeldungen

| Symptom | Was tun? |
|---|---|
| UnsupportedClassVersionError | Java-Hauptversion mit der Spielversion abgleichen; nicht blind auf Java 25 wechseln. |
| Unrecognized VM option | Flag aus falscher Java-Version entfernen. Java 25 braucht kein ZGenerational. |
| Multiple garbage collectors selected | Nur ein GC-Profil behalten; globale und Launcher-Argumente prüfen. |
| OutOfMemoryError / Allocation Stall | Heap und freien System-RAM prüfen; bei ZGC auch G1 testen. Nicht einfach den gesamten RAM zuweisen. |
| Falscher GPU-Name | Tatsächliche EXE suchen und Windows-Präferenz neu setzen. |
| Mod ist nicht kompatibel | Genaue Minecraft-Version, Loader und Abhängigkeiten prüfen; optionalen Mod entfernen. |
| Schwarzer Bildschirm mit Shader | Shader aus, anschließend passende Iris-/Sodium-/Backend-Kombination prüfen. |
| Java-Pfad existiert nicht | Nach JDK-Update die neue EXE auswählen. |

## Schritt 3: Logs finden

Öffne den Instanzordner (Modrinth oder CurseForge → Profilmenü → Ordner öffnen). `logs/latest.log` und ggf. `crash-reports` enthalten Diagnoseinformationen. Bei CurseForge hilft auch das Game Dashboard, sofern aktiviert. Vor dem Teilen Zugangstokens, Benutzernamen, private Dateipfade und Serveradressen entfernen.

Wenn keine Änderung hilft, nutze das Backup oder eine frische Kopie und füge Mods nacheinander hinzu.

---

[14. Performance messen](14-Performance-messen) · [Startseite](Home) · [16. Quellen und Wartung](16-Quellen-und-Wartung)
