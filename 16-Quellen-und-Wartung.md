# 16. Quellen und Wartung

### Wartung

Nach Java-Updates kann sich der Pfad zur EXE ändern. Deshalb sowohl den Java-Pfad in jeder betroffenen Instanz als auch die Windows-GPU-Zuweisung prüfen. Bei Mod-/Minecraft-Updates immer die Release Notes und Abhängigkeiten überprüfen; nicht blind alle Mods gleichzeitig aktualisieren. Bewährte Versionen und Konfigurationen bei großen Packs dokumentieren.

### Quellen und weiterführende Links

- [Eclipse Adoptium – Temurin](https://adoptium.net/de/temurin/releases/)
- [Modrinth Help Center – Java installations](https://support.modrinth.com/en/articles/8797659-java-installations)
- [Modrinth Help Center – Modloader und Spielversionen](https://support.modrinth.com/en/articles/8827653-installing-updating-mod-loaders-and-game-versions)
- [Microsoft – Windows-Grafikeinstellungen](https://support.microsoft.com/de-de/windows/hardware/display-graphics/optimizations-for-windowed-games-in-windows-11)
- [Mojang – Minecraft 26.1](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-1), [26.2](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-2), [26.3](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3)
- [Oracle – Garbage Collection Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html), [ZGC ab Java 24](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html)
- [Sodium – Versionen](https://modrinth.com/mod/sodium/versions), [Iris – Versionen](https://modrinth.com/mod/iris/versions), [Lithium – Versionen](https://modrinth.com/mod/lithium/versions), [FerriteCore – Versionen](https://modrinth.com/mod/ferrite-core/versions)
- [ModernFix – Versionen](https://modrinth.com/mod/modernfix/versions), [ModernFix-mVUS – Versionen](https://modrinth.com/mod/modernfix-mvus/versions)
- [ImmediatelyFast – Dokumentation](https://github.com/RaphiMC/ImmediatelyFast), [Entity Culling](https://modrinth.com/mod/entityculling), [More Culling](https://modrinth.com/mod/moreculling)
- [C2ME – Fabric-Quellcode und Hinweise](https://github.com/RelativityMC/C2ME-fabric), [NeoForge-Versionen](https://modrinth.com/mod/c2me-neoforge/versions)
- [Distant Horizons](https://modrinth.com/mod/distanthorizons), [Chunky](https://modrinth.com/mod/chunky), [spark](https://spark.lucko.me/docs/)
- [Minecraft Wiki – FPS optimieren](https://minecraft.wiki/w/Tutorial:Improving_frame_rate), [ShaderLABS – Performance Tips](https://shaderlabs.org/wiki/Performance_Tips)

**Recherchegrenze:** Projektseiten und Entwicklerdokumentation wurden für die Mod-Auswahl und Einstellungen herangezogen. Einige nach Loader und Patch gefilterte Modrinth-Versionslisten waren nicht vollständig abrufbar; diese Kombinationen sind als zu prüfen markiert. Die aktuellen Menüänderungen für Java-Argumente sind im Modrinth-Changelog 0.23.2 dokumentiert; abweichende Sprachversionen sind möglich. Die JVM-Profile wurden anhand der Herstellerdokumentation aktualisiert, aber nicht in realen Minecraft-Instanzen ausgeführt. Die Werte sind Empfehlungen, keine eigenen Hardware-Benchmarks.

---

**Fazit:** Eine passende Java-Runtime, korrekte GPU-Zuweisung, Sodium, Lithium und FerriteCore bilden die Grundlage. Mit Iris bestimmen insbesondere Shaderpreset, Schatten, Renderauflösung und verfügbare GPU-Leistung die FPS. Weitere Mods gezielt nach dem gemessenen Engpass hinzufügen. Eine stabile, reproduzierbare Konfiguration ist besser als möglichst viele Performance-Mods oder JVM-Flags.

Weitere Quellen für die Ergänzung: [CurseForge Getting Started](https://support.curseforge.com/support/solutions/articles/9000218572-getting-started), [CurseForge 1.308](https://blog.curseforge.com/app-release-notes-1-308/), [Adoptium Installation](https://adoptium.net/installation), [GitHub Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages), [JEP 490](https://openjdk.org/jeps/490), [JEP 519](https://openjdk.org/jeps/519), [JEP 521](https://openjdk.org/jeps/521).

Die Mod-Kompatibilitätsübersicht stammt aus dem bisherigen Guide und ist keine live geprüfte vollständige Matrix aller Mod-Versionen. Die neuen Launcher-Schritte wurden anhand der offiziellen Hilfeseiten ergänzt; Screenshots sind bewusst Platzhalter. Die Windows-BAT wurde statisch geprüft, nicht unter Windows ausgeführt.

---

[15. Fehlerbehebung](15-Fehlerbehebung) · [Startseite](Home)
