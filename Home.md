# Startseite

**Minecraft Java Edition auf Windows 10/11 – Fabric und NeoForge**  
Stand: 26. November 2026 · Modrinth und CurseForge

Dieses Wiki führt dich vom ersten Backup bis zum fertigen, optimierten Modpack. Ziel sind stabile FPS, weniger Ruckler und eine passende Speichernutzung – auch mit Iris Shaders. Du brauchst keine Vorkenntnisse in Java.

Die Dateien zum Herunterladen (Java-Installer, JVM-Profile und Benchmark-Vorlage) findest du im Hauptrepository über den Tab **Code**.

## Welchen Weg soll ich wählen?

1. [Vorbereitung](01-Vorbereitung): Sichere dein Modpack und notiere die Spielversion.
2. [Java installieren](02-Java-installieren): Java 21 für 1.21.x, Java 25 für die behandelten 26.x-Releases.
3. Wähle **nur deinen Launcher**: [Modrinth](03-Modrinth) oder [CurseForge](04-CurseForge).
4. [GPU zuweisen](05-GPU-zuweisen) und [RAM/Startparameter](06-RAM-und-JVM) kontrollieren.
5. [Performance-Mods](07-Performance-Mods) passend zu [Version und Loader](08-Versionen-und-Modloader) installieren.
6. [Minecraft-Grafik](09-Minecraft-Grafik), [Mod-Einstellungen](10-Mod-Einstellungen) und ggf. [Iris](11-Iris-Shader) anpassen.
7. [Performance messen](14-Performance-messen). Bei Problemen: [Fehlerbehebung](15-Fehlerbehebung).

> [!IMPORTANT]
> Eine Änderung nach der anderen testen. Mehr RAM, neuere Java-Versionen und mehr Mods sind nicht automatisch besser. Die Werte sind Startpunkte, keine garantierten FPS-Gewinne.

## Schnellwahl

| Spielversion | Java | Basis-GC | Alternativtest |
|---|---|---|---|
| 1.21.1–1.21.11 | Temurin 21 | G1 | Generational ZGC |
| 26.1–26.3 | Temurin 25 | Generational ZGC | G1 |
| Spätere 26.x | Anforderungen nachsehen | Passend zur JVM | Nach Messung |

Für Shader zunächst Sodium + Iris verwenden; Lithium und FerriteCore ergänzen, sofern passende Builds existieren. Das Wiki enthält auch alternative Profile für größere Technikpacks und Distant Horizons.

## Alle Kapitel

- [1. Vorbereitung](01-Vorbereitung)
- [2. Java installieren](02-Java-installieren)
- [3. Modrinth einstellen](03-Modrinth)
- [4. CurseForge einstellen](04-CurseForge)
- [5. GPU zuweisen](05-GPU-zuweisen)
- [6. RAM und JVM-Startparameter](06-RAM-und-JVM)
- [7. Performance-Mods installieren](07-Performance-Mods)
- [8. Versionen und Modloader](08-Versionen-und-Modloader)
- [9. Minecraft-Grafik](09-Minecraft-Grafik)
- [10. Mod-Einstellungen](10-Mod-Einstellungen)
- [11. Iris-Shader](11-Iris-Shader)
- [12. Chunks und Server](12-Chunks-und-Server)
- [13. Modpack-Profile](13-Modpack-Profile)
- [14. Performance messen](14-Performance-messen)
- [15. Fehlerbehebung](15-Fehlerbehebung)
- [16. Quellen und Wartung](16-Quellen-und-Wartung)

---

[1. Vorbereitung](01-Vorbereitung)
