# 13. Modpack-Profile

### A – Stabiler Allrounder (Fabric / NeoForge)

- Sodium
- Lithium
- FerriteCore (sofern passender Build)
- ImmediatelyFast
- Entity Culling
- ModernFix (Original oder geeigneter Fork; nur wenn verfügbar)
- Erforderliche Bibliotheken

Einstellungsprofil: Renderdistanz 10–12, Simulation 5–8, 4–6 GiB Heap für kleine Packs; Java 21: Profil 21-A (G1), Java 25: Profil 25-A (ZGC), jeweils mit Vergleichsprofil aus [RAM und JVM](06-RAM-und-JVM).

### B – Iris-Shader-Instanz

- Mods aus A
- Iris Shaders
- Ein kompatibler Shaderpack mit Medium-/Low-Preset
- Optional Sodium Extra und More Culling
- Optional Dynamic FPS

Einstellungsprofil: Renderdistanz 8–12, Simulation 5–6, Schatten 1024–2048, Schattendistanz 64–96 Blöcke, volumetrische Effekte niedrig. Bei Java 21 zusätzlich Profil 21-C testen; bei Java 25 Profil 25-A als Startpunkt, bei Bedarf 25-B für RAM. Erst danach weitere Mods ergänzen.

### C – Exploration und große Welten

- Mods aus A bzw. B
- C2ME (nur getesteter Build)
- Optional Chunky zur Vorabgenerierung
- Optional Distant Horizons für LOD-Reichweite

Einstellungsprofil: Renderdistanz 8–12, Simulation 5–6, DH zunächst 64 Chunks, moderater Parallelismus. Mit spark prüfen, ob Server-Ticks und Frametime stabil bleiben. Java 21: 21-A gegen 21-C; Java 25: 25-A gegen 25-C vergleichen, besonders während Chunk-Generierung.

### D – Großes Technik-/Content-Modpack (häufig NeoForge 1.21.1)

- Bereits integrierte Optimierungen des Packs beibehalten und prüfen
- Sodium oder vorhandener, erforderlicher Renderer; nicht beide
- Lithium und FerriteCore nach Kompatibilitätsprüfung
- ModernFix, ImmediatelyFast und Entity Culling nach Bedarf
- Optional spark und Alternate Current bei nachgewiesener Tick-/Redstone-Last

Einstellungsprofil: 6–10 GiB Heap als Ausgangspunkt auf ausreichend RAM, Simulation 4–6, Entity Distance 50–75 %, Renderdistanz 8–12. Java 21: 21-A als Basis, bei GC-Rucklern 21-C testen. Große Maschinen/Blockentitäten und Chunkloader gesondert analysieren.

### Nicht wahllos kombinieren

| Kombination | Warum vermeiden oder prüfen? |
| --- | --- |
| Sodium + OptiFine/OptiFabric | Überschneidende Rendering-Eingriffe |
| Sodium + Embeddium | Zwei alternative Renderer |
| Iris + Oculus | Alternative Shaderloader; für die modernen Zielversionen Iris bevorzugen |
| Sodium 0.6+ + Indium | Indium laut Projekt nicht kompatibel; Rendering-API-Unterstützung bereits integriert |
| Nvidium bei aktiven Iris-Shadern | Das Original deaktiviert sich bei aktiven Shadern und benötigt geeignete NVIDIA-Hardware |
| VulkanMod + Sodium/Iris | Nicht als normalen Stack installieren; Renderer und konkrete Backend-Unterstützung prüfen |
| ModernFix + ModernFix-mVUS | Original und Fork überschneiden sich |
| Mehrere Noisium-Forks | Überschneidende Worldgen-Eingriffe |
| Alte Lighting-Mods wie Starlight | Für moderne Versionen nicht pauschal erforderlich; veraltete Builds nicht übernehmen |
| Mehrere aggressive Tick-/Chunk-Optimierer | Mögliche Konflikte oder verändertes Spielverhalten |

[Indium](https://modrinth.com/mod/indium) · [Nvidium](https://modrinth.com/mod/nvidium) · [VulkanMod](https://modrinth.com/mod/vulkanmod)

---

[12. Chunks und Server](12-Chunks-und-Server) · [Startseite](Home) · [14. Performance messen](14-Performance-messen)
