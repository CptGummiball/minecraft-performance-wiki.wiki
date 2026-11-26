# 12. Chunks und Server

## Wann lohnt sich dieses Kapitel?

Wenn das Spiel beim Erkunden ruckelt, neue Chunks langsam geladen werden oder die Spielsimulation stockt. Sichere vor Experimenten die Welt. Die folgenden Tools sind optional und ersetzen weder einen passenden Grafiktreiber noch die Basis-Mods.

### 10.1 C2ME

Für schnelle Erkundung, Elytra-Flüge und größere Weltgenerierung kann C2ME helfen. Beide Loader besitzen eigene Projekte. Insbesondere bei Alpha-/Beta-Versionen sind Backups und Tests Pflicht.

- Konfiguration automatisch erzeugen lassen und zunächst Standardwerte verwenden.
- Thread-Anzahl bzw. Parallelismus nicht blind erhöhen. Wenn Chunk-Generierung schneller wird, aber Frametimes leiden, Parallelismus im vom Build dokumentierten Bereich reduzieren.
- Mit großen Worldgen-, Dimensions- und Strukturmods einzeln testen.
- Experimentelle OpenCL-Erweiterungen nicht in die Basis aufnehmen. Sie benötigen passende GPU-/Treiberunterstützung und können mit Shader-Rendering um GPU-Ressourcen konkurrieren.
- Alternative Worldgen-Optimierungen wie Noisium und dessen Forks nur bei bestätigter Version/Kompatibilität ergänzen. Keine zwei Forks desselben Mods installieren.

### 10.2 Chunky: Welt vorab generieren

Auf dem eigenen Server bzw. in einer lokalen Welt mit entsprechenden Befehlsrechten. Vorher Speicherplatz kontrollieren und Backup erstellen. Beispiel für einen Radius von 1.000 Blöcken um den Weltursprung:

```text
/chunky center 0 0
/chunky radius 1000
/chunky start
```

Mit `/chunky progress` den Fortschritt prüfen, mit `/chunky pause` pausieren und mit `/chunky continue` fortsetzen. Die Generierung vor dem eigentlichen Spiel durchführen; währenddessen entsteht bewusst zusätzliche CPU-/Datenträgerlast. Auf Servern gegebenenfalls Welt/Dimension auswählen. Das Tool begrenzt nicht die spätere Weltgröße; es bereitet lediglich Chunks vor. Keine Chunky-Instanz auf einem fremden Server ohne Berechtigung voraussetzen.

### 10.3 Distant Horizons

Vereinfachte LOD-Darstellung kann eine große sichtbare Landschaft bei kleiner normaler Renderdistanz ermöglichen. Es erzeugt aber zusätzliche CPU-, RAM-, GPU- und Datenträgerlast. Kein allgemeiner FPS-Booster.

| Einstellung | Empfohlener Startwert |
| --- | --- |
| Normale Minecraft-Renderdistanz | 8–12 Chunks |
| LOD-Distanz | 64 Chunks, anschließend 128 testen |
| LOD-Qualität | Niedrig/Mittel |
| CPU-Last/CPU Load | Niedrig oder ausgewogen |
| Ferne Generierung | Beim Benchmark zunächst aus, sofern möglich |

Nur die mit dem installierten Iris-/Sodium-Release kompatible DH-Version und einen DH-kompatiblen Shader verwenden. Neue LODs am besten vor der Messung aufbauen. Kein gleichzeitiges Chunky- und DH-Pregenerieren erzwingen; versionsabhängige Kompatibilitätsregeln beachten.

### 10.4 Server und Singleplayer-TPS

Lithium, FerriteCore, ModernFix (wenn kompatibel), C2ME und Alternate Current adressieren verschiedene Bereiche des integrierten bzw. dedizierten Servers. Auf einem fremden Multiplayer-Server kann eine Client-Installation keine serverseitigen Tickprobleme lösen.

Für eigene Server sind z. B. `view-distance=8` bis `10` und `simulation-distance=4` bis `6` sinnvolle Testwerte in `server.properties`. Änderungen beeinflussen Spielerlebnis und Farmen. Alternate Current kann die Update-Reihenfolge von Redstone verändern; technische Welten vorher separat testen. Keine Mob-KI-/Tick-Limiter ungeprüft verwenden, wenn Vanilla-Verhalten erhalten bleiben soll.

---

[11. Iris-Shader](11-Iris-Shader) · [Startseite](Home) · [13. Modpack-Profile](13-Modpack-Profile)
