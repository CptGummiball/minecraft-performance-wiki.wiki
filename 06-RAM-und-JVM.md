# 6. RAM und JVM-Startparameter

## Schnellstart

1. Kontrolliere Java-Hauptversion und RAM im Launcher.
2. Wähle genau ein Profil: Java 21 zunächst `-XX:+UseG1GC`, Java 25 zunächst `-XX:+UseZGC`.
3. Kopiere nur die Argumente, nicht den vollständigen Startbefehl. Sichere vorhandene Argumente; entferne nur kollidierende GC-/Heap-Flags. Bei Problemen auf Standard zurücksetzen.
4. Starte das Spiel und prüfe GC und Heap. Vergleiche danach das alternative Profil unter denselben Bedingungen.

GC (Garbage Collection) räumt nicht mehr benötigte Java-Objekte auf. G1 arbeitet mit kurzen Unterbrechungen, ZGC verlagert viel Arbeit in den Hintergrund. Kürzere Pausen bedeuten nicht automatisch höhere FPS. `-Xmx` bezeichnet die Heap-Obergrenze, nicht den gesamten Prozess-RAM.

Die Abschnitte unten enthalten kopierfertige Profile, optionale Flags und Messbefehle. Einzelne Textdateien findest du zusätzlich im Ordner `profiles` des Hauptrepositorys (oben **Code** auswählen). Alle Startparameter stehen auch direkt auf dieser Seite.

### 4.1 Arbeitsspeicher pro Instanz einstellen

Öffne die RAM-Einstellung deiner Instanz: [Modrinth](03-Modrinth) oder [CurseForge](04-CurseForge). Die lokale Speicherüberschreibung aktivieren, falls erforderlich.

| Art der Instanz | Startwert für maximalen Java-Heap |
| --- | ---: |
| Vanilla mit Performance-Mods | 3–4 GiB |
| Kleines Modpack | 4–6 GiB |
| Mittleres Modpack | 6–8 GiB |
| Großes Content-/Technik-Modpack | 8–12 GiB, nach Messung |

| Physischer System-RAM | Sinnvoller Startbereich für den Heap |
| --- | --- |
| 8 GiB | 2–3 GiB; schwere Packs vermeiden |
| 16 GiB | 4–8 GiB |
| 32 GiB | 6–12 GiB |
| 64 GiB oder mehr | Bedarfsgerecht; mehr ist nicht automatisch besser |

Windows, Treiber, Browser, native Java-Speicherbereiche und andere Programme benötigen ebenfalls RAM. Bei integrierter Grafik ist zusätzlich gemeinsam genutzter Grafikspeicher zu berücksichtigen. Java-Heap und VRAM sind unterschiedliche Dinge; Shader benötigen vor allem GPU-Leistung und VRAM.

### 4.2 Startparameter (JVM-Argumente) pro Instanz eintragen

1. Minecraft schließen und die bisherigen Argumente als Text sichern.
2. Öffne das Argumentefeld nach [Modrinth](03-Modrinth) oder [CurseForge](04-CurseForge).
3. **Java installation** auf Temurin 21 bzw. 25 stellen (siehe [Java installieren](02-Java-installieren)).
4. Unter **Memory allocation** den maximalen Heap einstellen (siehe 4.1 und 4.3).
5. Unter **Java arguments** das gewünschte Profil aus den folgenden Codeblöcken eintragen. Bei älteren App-Versionen zuerst **Custom Java arguments** aktivieren.
6. Alte, widersprüchliche GC- und Heap-Flags entfernen; notwendige modpackspezifische `-D`-Argumente, Agenten oder Moduloptionen beibehalten. Nur **ein** GC-Profil verwenden.
7. Änderungen übernehmen und Minecraft neu starten. Prüfe auch globale Vorgaben und ggf. die vom offiziellen Launcher ergänzten Flags.
8. Im GC-Log oder mit `jcmd` (siehe 4.10) kontrollieren, ob der ausgewählte Collector wirklich aktiv ist.

Die Codeblöcke sind **zusätzliche JVM-Argumente**, keine vollständigen Startbefehle: weder `java`, `-jar` noch den Minecraft-JAR-Pfad hinzufügen. Die Argumente durch Leerzeichen trennen. Beide Launcher verwalten den Heap über den RAM-Regler separat; daher kein zusätzliches `-Xmx` oder `-Xms` in die Profile kopieren. Falls das Modpack oder der Launcher einen Collector bereits zwingend vorgibt, diesen Konflikt zuerst auflösen; nicht versuchen, zwei Collector-Flags gleichzeitig zu erzwingen. Globale Instanzvorgaben und Umgebungsvariablen (`_JAVA_OPTIONS`, `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS`) bei unerwarteten Einstellungen prüfen.

[Modrinth 0.23.2 – Änderungen der Instanzeinstellungen](https://modrinth.com/news/changelog/app/0.23.2) · [Modrinth – JVM-Startfehler](https://support.modrinth.com/en/articles/9108852-java-virtual-machine-launcher-errors)

### 4.3 Schnellwahl: Welcher Collector für welche Version?

| Minecraft | Java | Erstes Profil | Alternative | Heap als Testwert bei ausreichend System-RAM |
| --- | --- | --- | --- | --- |
| 1.21.1 Fabric | 21 | G1 | Generational ZGC | 4–6 GiB; große Packs mehr |
| 1.21.1 NeoForge | 21 | G1 | Generational ZGC | 6–8 GiB; große Packs 8–12 GiB |
| 1.21.2–1.21.10 (beide Loader) | 21 | G1 | Generational ZGC | 4–8 GiB |
| 1.21.11 (beide Loader) | 21 | G1 | Generational ZGC, besonders bei GC-Rucklern | 4–8 GiB |
| 26.1.x (beide Loader) | 25 | Generational ZGC | G1; optional Generational Shenandoah | 4–8 GiB |
| 26.2–26.3 (beide Loader) | 25 | Generational ZGC | G1; optional Generational Shenandoah | 4–8 GiB |
| Zukünftige 26.x-Versionen | Anforderungen prüfen | Nach tatsächlicher JVM-Version | Nach Messung | Nach Packgröße |

Die höheren Werte für umfangreiche NeoForge-Packs sind keine Anforderung des Loaders selbst, sondern berücksichtigen typische Content-Packs. Ein schlankes NeoForge-Pack kann ebenso wenig Speicher benötigen wie Fabric. Bei knappem System-RAM gelten die Grenzen aus 4.1; bei ZGC ausreichend Reserve für nebenläufige Speicherbereinigung einplanen. Auf einem 8-GiB-PC ist G1 meist der sinnvollere erste Versuch. Bei identischem Heap vergleichen, danach erst RAM separat anpassen.

**Wichtiger Versionswechsel:** Mojang hat in Minecraft 26.1 den Standardheap von 2 auf 4 GB angehoben und für kompatible Geräte im offiziellen Launcher G1 durch ZGC ersetzt. Drittanbieter-Launcher übernehmen diese Vorgaben nicht zwangsläufig. Deshalb ist ZGC für 26.x ein besonders gut begründeter Startpunkt, aber nicht automatisch auf jedem Rechner schneller. Die JVM-Version bestimmt die verfügbaren Flags, nicht Fabric oder NeoForge.

| Java | Entwicklung von ZGC |
| --- | --- |
| 17 | ZGC verfügbar, aber noch nicht generational |
| 21–22 | Generational ZGC verfügbar, explizit mit `-XX:+ZGenerational` wählen |
| 23 | Generational ZGC bei Auswahl von ZGC standardmäßig aktiv |
| 24–25 | Nicht-generationaler Modus entfernt; nur `-XX:+UseZGC` verwenden |

Java 23/24 sind hier nur zur Erklärung aufgeführt. Für 1.21.x nicht allein wegen eines neueren GC von Java 21 auf 25 wechseln: Modloader, ASM, Mixins und Mods müssen die Runtime unterstützen. Keine nicht mehr gepflegte Zwischen-Java-Version für ein modernes Pack installieren.

### 4.4 Java 21: Minecraft 1.21.1 bis 1.21.11

**Profil 21-A – G1GC, ausgewogen und kompatibel (Startpunkt)**

```text
-XX:+UseG1GC
```

Gut für kleine Packs, wenig RAM und CPU-limitierte Systeme. HotSpot bestimmt Heap-Regionen, GC-Threads und Generationen selbst. Oracle empfiehlt zunächst die Standardheuristiken statt großer Flag-Sammlungen.

**Profil 21-B – G1GC, kürzeres Pausenziel (optional)**

```text
-XX:+UseG1GC -XX:MaxGCPauseMillis=100
```

Falls lange GC-Pausen stören, mit 21-A vergleichen. Standardziel ist 200 ms; 100 ms ist keine garantierte Obergrenze. Kleinere Ziele können GC häufiger auslösen und FPS/TPS durch höhere CPU-Last verschlechtern.

**Profil 21-C – Generational ZGC, niedrige GC-Latenz**

```text
-XX:+UseZGC -XX:+ZGenerational
```

Besonders für Iris, größere Packs, Chunk-Streaming und reproduzierbare GC-bedingte Frametime-Spitzen testen. Bei genügend RAM und CPU-Reserve kann ZGC sehr kurze Stop-the-world-Pausen ermöglichen. Es benötigt aber nebenläufige CPU-Arbeit und freien Heap; bei Allocation Stalls, sinkenden TPS oder niedrigeren FPS ggf. wieder G1 wählen. Auf Java 21 ohne `ZGenerational` wäre ZGC nicht generational.

### 4.5 Java 25: Minecraft 26.1, 26.2, 26.3 und kompatible spätere Releases

**Profil 25-A – Generational ZGC (empfohlener erster Test)**

```text
-XX:+UseZGC
```

Generational ZGC ist hier der einzige ZGC-Modus. Das alte `-XX:+ZGenerational` nicht mitkopieren. Geeignet als Vergleichsbasis für moderne Shader-/Explorationsinstanzen mit ausreichend Speicher. Wenn der Launcher bereits ZGC nutzt, verändert dieses Flag den Collector nicht.

**Profil 25-B – ZGC und kompakte Objekt-Header (RAM-Test)**

```text
-XX:+UseZGC -XX:+UseCompactObjectHeaders
```

Java 25 unterstützt kompakte Objekt-Header als reguläre Funktion (JEP 519). Sie können den Heapbedarf vieler kleiner Java-Objekte und indirekt den GC-Druck senken. Kein fester Prozentgewinn garantiert, keine direkte VRAM-Optimierung. Modpacks mit Unsafe, Agenten oder Annahmen zum Objektlayout besonders sorgfältig testen. Bei Startfehlern bzw. Regressionen auf 25-A zurückgehen. Wenn die Option bereits durch den Launcher gesetzt ist, zunächst den tatsächlichen Wert prüfen.

**Profil 25-C – G1GC (Fallback und Vergleich)**

```text
-XX:+UseG1GC
```

Sinnvoll bei wenig freiem RAM, hoher CPU-Auslastung oder wenn ZGC Allocation Stalls zeigt. Auch G1 wurde in Java 25 verbessert; nicht grundsätzlich als veraltet betrachten. Optional separat `-XX:MaxGCPauseMillis=100` oder `-XX:+UseCompactObjectHeaders` testen, nicht mehrere Änderungen zugleich.

**Profil 25-D – Generational Shenandoah (fortgeschrittener, optionaler Test)**

```text
-XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational
```

Generational Shenandoah ist in JDK 25 eine reguläre Option (JEP 521), aber die Verfügbarkeit hängt vom konkreten Build und der Plattform ab. Keine generelle Empfehlung gegenüber ZGC; zuerst mit dem verwendeten JDK prüfen:

```powershell
.\java.exe -XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational -version
```

Den Befehl in PowerShell im `bin`-Ordner von Temurin 25 ausführen. Bei nicht unterstützter Option nicht erzwingen. Anschließend Modpack und Weltkopie testen. Java 21 unterstützt diesen generationalen Shenandoah-Modus nicht.

### 4.6 Zusätzliche Flags nur bei konkretem Bedarf

| Flag | Java / GC | Nutzen und Nachteile |
| --- | --- | --- |
| `-XX:+UseStringDeduplication` | 21/25, G1/ZGC (bei unterstütztem Build) | Kann redundante String-Inhalte im Heap reduzieren; kostet zusätzliche CPU-Arbeit. Nur einzeln testen. |
| `-XX:SoftMaxHeapSize=6g` | 21/25, ZGC | Weiches Ziel für einen z. B. auf 8 GiB eingestellten Heap; ZGC darf darüber hinausgehen. Kein hartes RAM-Limit. Bei mehr Stalls entfernen. |
| `-XX:MaxGCPauseMillis=100` | 21/25, G1 | Kürzeres Pausenziel; kann Durchsatz kosten. Nicht als ZGC-Tuning verwenden. |
| `-XX:+UseCompactObjectHeaders` | 25, unterstützte Collector-/Build-Kombination | Weniger Objekt-Metadaten; Kompatibilität und Wirkung prüfen. Nicht auf Java 21. |
| `-XX:+AlwaysPreTouch` | 21/25, optional | Berührt initial zugesagten Heap beim Start; kann Seitenfehler während des Spiels reduzieren, aber Startzeit und RAM-Bedarf erhöhen. Nicht pauschal setzen. |

Beispiel für einen **ZGC-RAM-Test mit 8 GiB maximalem Heap** im Launcher-Regler (nur wenn ausreichend physischer RAM vorhanden ist):

Java 21:

```text
-XX:+UseZGC -XX:+ZGenerational -XX:SoftMaxHeapSize=6g
```

Java 25:

```text
-XX:+UseZGC -XX:SoftMaxHeapSize=6g
```

Erst nach einem erfolgreichen Basistest verwenden. `SoftMaxHeapSize` muss zum tatsächlich eingestellten maximalen Heap passen. Ein zu niedriges Ziel kann den GC unnötig beschäftigen. Windows-Prozessspeicher umfasst auch native Speicherbereiche und wird nicht durch dieses Flag begrenzt.

### 4.7 Ältere Minecraft-Versionen (Kurzreferenz)

| Minecraft | Java | Konservatives Profil |
| --- | --- | --- |
| 1.16.5 und älter | 8 | Pack-Vorgaben beibehalten; G1 optional bei Kompatibilität |
| 1.17.x | 16 | `-XX:+UseG1GC` |
| 1.18–1.20.4 | 17 | `-XX:+UseG1GC`; optional nicht-generationales `-XX:+UseZGC` |
| 1.20.5–1.20.6 | 21 | Profile 21-A bis 21-C |

Bei Java 8 gelten andere Logging-Optionen: die nachfolgenden `-Xlog`-Beispiele sind erst ab Java 9 verfügbar. Ältere Packs nur mit der vom Pack unterstützten JVM testen.

### 4.8 Welche verbreiteten Startparameter sollte man vermeiden?

- Kein gleichzeitiges `-XX:+UseG1GC`, `-XX:+UseZGC` oder `-XX:+UseShenandoahGC`.
- Keine unveränderten Aikar-Server-Flag-Sammlungen für Minecraft-Clients übernehmen. G1-Regionen, Young-Generation-Größen und GC-Threads nicht ohne Messung fixieren.
- `-Xms` nicht pauschal gleich `-Xmx` setzen. Das kann unnötig Speicher binden; insbesondere mit `AlwaysPreTouch` steigt die Startbelastung.
- `-XX:+DisableExplicitGC` nicht blind einsetzen: Aufrufe von `System.gc()` können bei manchen Mods oder nativen Speicherpfaden bewusst erfolgen.
- Keine `-XX:+UseZGC -XX:+ZGenerational`-Kombination auf Java 25; kein `UseCompactObjectHeaders` auf Java 21.
- Kein `-XX:+IgnoreUnrecognizedVMOptions` zum Kaschieren falscher Flags; unbekannte Parameter gezielt korrigieren.
- Keine beliebigen `-D`-FPS-Booster, erzwungenen Threadzahlen, Prozessprioritäten oder veralteten JVM-Flags ohne nachvollziehbare Funktion.
- Startparameter ersetzen weder die GPU-Zuweisung noch Sodium oder passende Shader-Einstellungen. Sie können GPU-limitierte FPS nicht direkt erhöhen.

### 4.9 GC und Frametimes messen

Optionales, rotierendes GC-Logging für alle Profile mit Java 21/25; jeweils **an das ausgewählte Profil anhängen**:

```text
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=3,filesize=10M
```

Beispiel für einen vollständigen Java-25-ZGC-Test im Argumentefeld:

```text
-XX:+UseZGC -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=3,filesize=10M
```

`gc.log` wird relativ zum Arbeitsverzeichnis angelegt (gewöhnlich im Instanzordner). Logs zwischen Durchläufen sichern oder umbenennen. Für A/B-Tests jeweils dieselbe Logging-Option, dieselben Mods, Shader, JVM-Builds, RAM-Zuweisung und dieselbe GPU verwenden. Nach einigen Minuten Aufwärmzeit dieselbe Strecke bzw. Testszene mehrmals messen (z. B. 3 Durchläufe à 3–5 Minuten). Neue Chunk-Generierung separat mit identischen Weltkopien testen. FPS-Limit für Leistungsbenchmark konstant halten; bei unlimitiertem Test VSync aus und thermische Unterschiede beachten.

| Beobachtung | Interpretation / nächste Maßnahme |
| --- | --- |
| G1: `Pause Young` / `Pause Full` zeitgleich mit Rucklern | Dauer und Häufigkeit prüfen; ZGC-Vergleich oder Heap-Anpassung |
| ZGC: `Allocation Stall` zeitgleich mit Rucklern | Heap zu knapp oder Bereinigung zu langsam; CPU-Last prüfen, ggf. Heap moderat erhöhen oder G1 vergleichen |
| Heap steigt und fällt regelmäßig | Normal; nicht allein aufgrund der Sägezahnkurve optimieren |
| Heap nach GC wächst dauerhaft | Speicherleck oder wachsender Datenbestand möglich; Mods/Worldgen analysieren |
| GPU nahe Vollauslastung ohne GC-Spitzen | Shader/Renderauflösung optimieren, nicht weitere GC-Flags hinzufügen |

Auswerten: Durchschnitts-FPS, 1%-Lows, 99. Perzentil der Frametime (kleiner ist besser), Anzahl langer Frames, GC-Pausen und Allocation Stalls, RAM/Prozessspeicher, CPU-Auslastung und bei Singleplayer MSPT. Für eine alltagstaugliche Instanz ist der Collector mit stabileren Frametimes bei akzeptabler Leistung und RAM-Bedarf vorzuziehen; nicht allein nach der kürzesten GC-Pause entscheiden. GC-Logging nach der Diagnose bei Bedarf entfernen.

### 4.10 Tatsächlich aktive JVM-Startparameter kontrollieren

Wenn ein vollständiges JDK installiert ist, kann man im `bin`-Ordner mit PowerShell prüfen, welche JVM läuft. Während Minecraft geöffnet ist:

```powershell
.\jcmd.exe -l
.\jcmd.exe <PID> VM.flags
.\jcmd.exe <PID> GC.heap_info
```

`<PID>` durch die Prozessnummer des Minecraft-Clients ersetzen (aus `jcmd -l` oder dem Task-Manager). Das Werkzeug unter demselben Windows-Benutzer und möglichst aus dem tatsächlich verwendeten JDK ausführen. `VM.flags` zeigt u. a. den wirksamen Collector und die Heap-Grenzen; `GC.heap_info` zeigt den aktuellen Heap. Bei deaktiviertem Attach-Mechanismus oder Zugriffsfehlern stattdessen das GC-Log verwenden. Keine vollständigen Startbefehle oder ungeprüften Logs öffentlich teilen: Sie können Zugangstokens enthalten.

**Quellen:** [Mojang – Minecraft 26.1, Default JVM Options](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-1), [Oracle – G1 Java 21](https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-garbage-collector-tuning.html), [G1 Java 25](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html), [ZGC Java 24](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html), [Java-21-Optionen](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html), [Java-25-Optionen](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html), [Temurin-25-Release-Notes: JEP 490, 519, 521](https://docs.redhat.com/en/documentation/red_hat_build_of_openjdk/25/html/release_notes_for_eclipse_temurin_25/openjdk25-features). Die Profile sind dokumentationsbasierte Empfehlungen, keine eigenen Minecraft-Benchmarks.

---

[5. GPU zuweisen](05-GPU-zuweisen) · [Startseite](Home) · [7. Performance-Mods installieren](07-Performance-Mods)
