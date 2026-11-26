# 14. Performance messen

## Schritt 1: Eine Ausgangsmessung anlegen

Bevor du weitere Mods oder Flags installierst, öffne eine Testwelt und notiere die FPS, Hardwareauslastung und Einstellungen. Eine Vorlage findest du im Hauptrepository unter **Code → benchmarks → benchmark.csv**. Für exakte Messungen benötigst du ein geeignetes Frametime-Tool. Trage keine erfundenen Werte ein.


### 12.1 Engpass bestimmen

| Beobachtung | Möglicher Engpass | Nächster Test |
| --- | --- | --- |
| Hohe GPU-Auslastung, FPS steigen bei niedriger Renderauflösung | GPU | Shader, Schatten, Auflösung reduzieren |
| Niedrige GPU-Auslastung, FPS steigen kaum bei niedriger Auflösung | CPU, FPS-Limit, VSync oder Streaming | Render-/Simulationsdistanz reduzieren, CPU-Profiler nutzen |
| Ruckler gleichzeitig mit langen GC-Pausen | Garbage Collection | Heap/GC prüfen, FerriteCore, G1/ZGC vergleichen |
| RAM/VRAM fast voll, starke Nachladeruckler | Speicher / Paging | Texturen, DH, Heap oder Hintergrundprogramme reduzieren |
| Ruckler vor allem bei neuen Chunks | Weltgenerierung / I/O | Chunky, C2ME testen; SSD nutzen |
| Niedrige TPS, verspätete Aktionen | Server-Tickzeit | spark, Lithium, Farmen und Chunkloader prüfen |
| Unsichtbare Entities oder fehlerhafte Shader | Rendering-Konflikt | Culling-/Shader-Optionen einzeln zurücksetzen |

CPU-Gesamtauslastung kann niedrig aussehen, obwohl ein wichtiger Spielthread limitiert. GPU-Auslastung allein ist ebenfalls nicht beweiskräftig. Im Idealfall mehrere Indikatoren vergleichen.

### 12.2 Reproduzierbarer Benchmark

1. Eine Weltkopie mit identischer Startposition und identischem Blickwinkel verwenden.
2. Gleiches Modpack, gleiche Auflösung, Shader-Einstellungen, Renderdistanz, Heap-Größe und Hintergrundprogramme.
3. FPS-Limit und VSync für den Vergleich deaktivieren; später wieder passend setzen.
4. Minecraft pro Test neu starten; einige Minuten aufwärmen lassen, Shader-Kompilierung und Chunk-Laden abwarten.
5. Drei Messläufe pro Konfiguration, z. B. je 60 Sekunden. Separat einen Test mit Bewegung durch neue Chunks durchführen (identische Ausgangsweltkopie, da vorher generierte Chunks den Vergleich verzerren).
6. Durchschnitts-FPS, 1%-Lows, Frametime-Verlauf, GC-Pausen, Heap, Prozess-RAM, VRAM und gegebenenfalls MSPT dokumentieren.
7. Nur eine Änderung je Vergleich vornehmen.

Für Windows können [PresentMon](https://github.com/GameTechDev/PresentMon) bzw. kompatible Frametime-Messwerkzeuge helfen. Die interne FPS-Anzeige eignet sich für einen schnellen Vergleich, ersetzt aber keine Frametime-Messung.

| Test | Java/GC | GPU | Ø FPS | 1%-Low | RAM/Heap | GC-Pausen |
| --- | --- | --- | --- | --- | --- | --- |
| A: Modrinth automatisch | Zulu / G1 | | | | | |
| B: Modrinth extern | Temurin / G1 | | | | | |
| C: Modrinth extern | Zulu / G1 | | | | | |
| D: Modrinth extern | Temurin / ZGC | | | | | |

A–C möglichst mit identischem Java-Patchstand und denselben JVM-Argumenten durchführen. Falls die GPU zwischen zwei Java-Pfaden wechselt, zuerst denselben GPU-Typ festlegen. Danach kann die GPU-Zuweisung als eigener Faktor getestet werden. CurseForge separat als Kontrollgruppe verwenden, wenn dort tatsächlich dieselbe Instanzkonfiguration nachgebildet werden kann.

### 12.3 spark für Tickprobleme

Bei passendem Build und erforderlichen Rechten auf dem integrierten oder dedizierten Server:

```text
/spark healthreport
/spark profiler start --timeout 60
```

Für Client-CPU-Profile je nach Build `/sparkc profiler start --timeout 60` verwenden. Die genaue Befehlsverfügbarkeit per Autovervollständigung oder [spark-Dokumentation](https://spark.lucko.me/docs/) prüfen.

Minecraft zielt normalerweise auf 20 TPS, entsprechend 50 ms pro Tick. Dauerhaft über 50 MSPT bedeutet bei normaler Tickrate, dass der Server nicht mehr mithalten kann. Hohe Client-FPS schließen schlechte TPS nicht aus.



## Ergänzung für CurseForge

Führe A/B-Tests auch mit dem CurseForge-Standard-JDK und Temurin durch. Halte Java-Hauptversion, Patchstand soweit möglich, GC, GPU, Mods und Welt konstant. Bei Launcher-Vergleichen den tatsächlichen Prozesspfad und effektive Flags dokumentieren. Teste erst den Runtime-Wechsel, danach separat den Collector-Wechsel.

---

[13. Modpack-Profile](13-Modpack-Profile) · [Startseite](Home) · [15. Fehlerbehebung](15-Fehlerbehebung)
