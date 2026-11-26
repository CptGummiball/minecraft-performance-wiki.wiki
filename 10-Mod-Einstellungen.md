# 10. Mod-Einstellungen

## So öffnest du Mod-Einstellungen

1. Minecraft starten. Bei Fabric kann Mod Menu die Konfiguration zugänglich machen. Bei NeoForge den Mods-Bildschirm bzw. das Menü der jeweiligen Mod verwenden.
2. Sodium-Einstellungen findest du unter Optionen → Grafikeinstellungen. Manche Mods bieten nur Konfigurationsdateien an.
3. Wenn eine Option fehlt, überspringe sie. Für Änderungen an Dateien: Spiel beenden, `config` sichern, nur dokumentierte Optionen des installierten Builds ändern, erneut starten.

### 8.1 Sodium

In Minecraft: Optionen → Grafikeinstellungen → Performance/Erweitert (abhängig von Version).

| Einstellung, sofern vorhanden | Empfehlung |
| --- | --- |
| Chunk Update Threads | Auto/Standard; bei Rucklern testweise reduzieren |
| Always Defer Chunk Updates | Wenn vorhanden: aktiv lassen bzw. testen; kann Chunk-Anzeige verzögern |
| Block Face Culling | An |
| Fog Occlusion | An, sofern angeboten und mit dem Shader verträglich |
| Entity Culling (Sodium-eigen) | An |
| Animate Only Visible Textures | An |
| No Error Context | Standard, nicht als pauschales Tuning erzwingen |
| CPU Render-Ahead Limit (ältere Builds) | Standard; niedrigere Werte nur gezielt bei Latenzproblemen testen |
| Sortierung/Transparenz | Standard; nur bei klarer GPU-Last und ohne störende Artefakte reduzieren |

Nicht pauschal alle CPU-Threads für Chunk-Updates vergeben. Minecraft, der integrierte Server, GC, Shader und C2ME konkurrieren um Rechenzeit. Änderungen einzeln testen. Bei unsichtbaren Blöcken, Texturfehlern oder Shader-Artefakten zuerst auf Standardwerte zurückstellen.

[Offizielle Sodium-Einstellungen (Quellcode)](https://github.com/CaffeineMC/sodium/blob/dev/common/src/main/resources/assets/sodium/lang/en_us.json)

### 8.2 Lithium und FerriteCore

- Standardkonfiguration beibehalten. Die meisten sinnvollen Optimierungen sind bereits aktiv.
- Keine zufälligen Mixin-Optionen aus fremden Versionszweigen kopieren.
- Bei Inkompatibilität gezielt die vom Mod-Entwickler benannte Optimierung deaktivieren, statt ganze Modpacks umzubauen.
- FerriteCore reduziert vor allem Speicherverbrauch, nicht unmittelbar Shader-Kosten.

### 8.3 ImmediatelyFast

Die generierte Datei im Instanzordner `config/` verwenden; die genauen Dateinamen und Optionen können versionsabhängig sein.

| Option (falls vorhanden) | Empfehlung |
| --- | --- |
| `fast_text_lookup` | An/Standard |
| `map_atlas_generation` | Standard; bei vielen Karten sinnvoll |
| `font_atlas_resizing` | Standard; bei hochauflösenden Schriften testen |
| `avoid_redundant_framebuffer_switching` | Standard; bei Darstellungsfehlern einzeln testen |
| Experimentelle Optionen | Standard/aus |

`experimental_screen_batching` ist keine allgemeingültige Empfehlung für alle Versionen; es kann in älteren Builds vorkommen und Darstellungsprobleme auslösen. Fehlerprüfungen und Ressourcenpaket-Kompatibilitätschecks nicht pauschal abschalten.

[ImmediatelyFast – offizielle Konfigurationsbeschreibung](https://github.com/RaphiMC/ImmediatelyFast#config)

### 8.4 Entity Culling und More Culling

- Entity Culling zunächst unverändert verwenden. Es spart Renderarbeit bei verdeckten Objekten, ändert aber nicht deren Simulation.
- Falls Schilder, Blockentitäten, animierte Maschinen oder modded Entitäten verschwinden, die betreffende Kategorie bzw. Entität nach Mod-Dokumentation von der Optimierung ausnehmen.
- More Culling: bei verfügbaren Lauboptionen ist **Check Surrounding** ein guter Kompromiss zwischen Aussehen und Performance. Aggressivere Modi nur nach Sichtprüfung nutzen.
- Mit Shadern und Ressourcenpaketen können aggressive Culling-Einstellungen sichtbare Fehler auslösen. Deshalb immer zusätzlich in der gewünschten Shader-Konfiguration testen.

### 8.5 ModernFix

Standardwerte sind die sichere Basis. Die Datei `config/modernfix-mixins.properties` wird in unterstützten Builds erzeugt. In manchen Versionen ist folgende zusätzliche Optimierung verfügbar:

```properties
mixin.perf.dynamic_resources=true
```

Sie kann Modelle/Ressourcen verzögert laden und den Startspeicher reduzieren, kann aber auch Ladehänger beim ersten Auftauchen bestimmter Modelle oder Inkompatibilitäten verursachen. Nur setzen, wenn der konkrete Build diese Option unterstützt und nach Backup; bei Problemen die Änderung zurücknehmen. Keine nicht dokumentierten Mixin-Schlüssel hinzufügen.

[ModernFix](https://github.com/embeddedt/ModernFix) · [ModernFix-mVUS](https://modrinth.com/mod/modernfix-mvus)

### 8.6 Sodium Extra und Dynamic FPS

Sodium Extra: Partikel wie Regen-/Spritzpartikel, Animationen und visuelle Effekte nach Bedarf reduzieren. Nicht alle Animationen abschalten, wenn sie spielrelevante Hinweise geben. Viele Optionen bringen nur in bestimmten Szenen einen Gewinn.

Dynamic FPS: im aktiven Fenster das normale FPS-Limit verwenden; bei Fokusverlust zunächst 20–30 FPS, minimiert etwa 5–10 FPS oder die vom Mod angebotene Pause-/Sparoption. Hintergrundsound nach Wunsch reduzieren. Das spart Ressourcen beim Alt-Tabben, steigert aber nicht automatisch die FPS während des aktiven Spielens. Zum Benchmark das Fenster fokussiert halten.

---

[9. Minecraft-Grafik](09-Minecraft-Grafik) · [Startseite](Home) · [11. Iris-Shader](11-Iris-Shader)
