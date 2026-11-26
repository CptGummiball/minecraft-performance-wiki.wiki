# 7. Performance-Mods installieren

## Schritt 1: Vorhandene Mods kontrollieren

Öffne die Modliste des Profils. Suche zuerst nach Sodium, Embeddium, Iris, Lithium, FerriteCore und weiteren Performance-Mods. Installiere keine zweite Mod mit derselben Aufgabe, wenn sie als inkompatibel bekannt ist. Bei Modpacks Änderungen zuerst in einer Kopie testen.

## Schritt 2: Mods in Modrinth hinzufügen

1. Instanz öffnen → **Content / Inhalte** → **Add content / Inhalte hinzufügen**.
2. Suche z. B. nach Sodium. Kontrolliere Projektname, Spielversion und Modloader.
3. Klicke auf Installieren; installiere angeforderte Abhängigkeiten.
4. Starte Minecraft und prüfe, dass es ohne Fehler läuft. Wiederhole den Vorgang mit der nächsten Mod.

## Schritt 3: Mods in CurseForge hinzufügen

1. My Modpacks → gewünschtes Profil öffnen.
2. Bei einem gesperrten Modpack ggf. unter Profile Options die Inhaltsverwaltung/Änderungen erlauben. Prüfe die Auswirkungen auf spätere Pack-Updates.
3. **Add More Content / Weitere Inhalte hinzufügen** öffnen und nach der gewünschten Mod suchen.
4. Wähle nur einen Build für die konkrete Spielversion und den Loader. Installiere benötigte Abhängigkeiten. Falls kein Build angezeigt wird, nicht erzwingen; prüfe die offizielle Projektseite.
5. Minecraft starten und nach jeder größeren Änderung testen.

Fabric API ist bei Fabric häufig eine Abhängigkeit; Mod Menu ist optional. NeoForge benötigt native NeoForge-Builds und deren jeweilige Bibliotheken, nicht automatisch Fabric API. Falls du eine JAR manuell herunterlädst, lade sie nur von der offiziellen Projektseite, lege sie bei geschlossenem Spiel in `mods` ab und prüfe die Abhängigkeiten. CurseForge verwaltet manuell hinzugefügte Dateien ggf. nicht automatisch.

## Schritt 4: Mods auswählen

**Seite:** C = Client; S = Server bzw. integrierter Singleplayer-Server; C/S = auf beiden Seiten sinnvoll, abhängig von der Mod. Mod-Abhängigkeiten immer mitinstallieren.

| Mod | Seite | Aufgabe / Nutzen | Empfehlung |
| --- | --- | --- | --- |
| [Sodium](https://modrinth.com/mod/sodium) | C | Optimiert Chunk-Rendering und Grafikpipeline | Basis |
| [Lithium](https://modrinth.com/mod/lithium) | C/S | Optimiert Spielsimulation, Physik, Mob-KI und Ticks | Basis |
| [FerriteCore](https://modrinth.com/mod/ferrite-core) | C/S | Reduziert Speicherbedarf von Minecraft-Datenstrukturen | Basis |
| [Iris Shaders](https://modrinth.com/mod/iris) | C | Shader-Unterstützung, arbeitet mit Sodium | Bei Shadern |
| [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast) | C | Optimiert Zeichenaufrufe für HUD, Text, Entitäten u. a. | Basis-Erweiterung |
| [Entity Culling](https://modrinth.com/mod/entityculling) | C | Überspringt Rendering verdeckter Entitäten und Blockentitäten | Basis-Erweiterung |
| [ModernFix](https://modrinth.com/mod/modernfix) | C/S | Speicheroptimierungen, Ladezeiten, Fehlerkorrekturen | Wenn verfügbar |
| [More Culling](https://modrinth.com/mod/moreculling) | C | Zusätzliche Culling-Optimierungen für Blockmodelle u. a. | Optional |
| [Sodium Extra](https://modrinth.com/mod/sodium-extra) | C | Zusätzliche Optionen für Partikel, Animationen und Effekte | Optional |
| [Dynamic FPS](https://modrinth.com/mod/dynamic-fps) | C | Drosselt Ressourcenverbrauch bei inaktivem Fenster | Optional |
| [C2ME Fabric](https://modrinth.com/mod/c2me-fabric) / [C2ME NeoForge](https://modrinth.com/mod/c2me-neoforge) | C/S | Parallelisiert Teile der Chunk-Verarbeitung | Experimentell testen |
| [Chunky](https://modrinth.com/mod/chunky) | S | Generiert Chunks vorab statt erst während des Spielens | Bei eigener Welt/Server |
| [Alternate Current](https://modrinth.com/mod/alternate-current) | S | Effizientere Redstone-Berechnung | Bei Redstone-Last |
| [Distant Horizons](https://modrinth.com/mod/distanthorizons) | C; optional S | Vereinfachte Fernlandschaft (LOD) | Optional, kein reiner FPS-Mod |
| [spark](https://modrinth.com/mod/spark) | C/S | Profiling für CPU, Tickzeiten und Speicher | Diagnose |



Weiter: [Kompatibilität je Version](08-Versionen-und-Modloader). CurseForge-Quelle: [Custom Profile/Modpack](https://support.curseforge.com/support/solutions/articles/9000196904).

---

[6. RAM und JVM-Startparameter](06-RAM-und-JVM) · [Startseite](Home) · [8. Versionen und Modloader](08-Versionen-und-Modloader)
