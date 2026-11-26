# 11. Iris-Shader

## Schritt 1: Iris und Shader installieren

1. Installiere passende Builds von Sodium und Iris über deinen Launcher. Entferne keine erforderlichen Renderer-Abhängigkeiten eines bestehenden Packs ohne Test.
2. Lade ein Shaderpack aus einer vertrauenswürdigen Projektseite. Belasse die ZIP-Datei im ZIP-Format.
3. Starte Minecraft → Optionen → Grafikeinstellungen → **Shader Packs**. Öffne den Shaderpack-Ordner und kopiere die ZIP hinein; wähle das Pack aus.
4. Beginne mit dem Low- oder Medium-Preset. Falls das Spiel abstürzt, zunächst ohne Shader starten.

## Schritt 2: Effekte einstellen

Öffne die Shaderpack-Einstellungen. Die Namen hängen vom Shaderpack ab. Ändere zuerst Schattendistanz und Schattenauflösung, anschließend Renderauflösung und volumetrische Effekte; nach jeder Änderung testen.

Iris selbst stellt die Shader-Unterstützung bereit. Der Shaderpack bestimmt einen großen Teil der GPU-Kosten. Sodium und Iris müssen ausdrücklich zueinander passen. Shaderpacks z. B. [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined) oder [MakeUp – Ultra Fast](https://modrinth.com/shader/makeup-ultra-fast-shaders) können als Ausgangspunkt dienen; jeweils die Versionshinweise beachten.

Iris → Shader Packs → Shader Pack Settings. Zuerst ein Preset auswählen und danach einzelne Optionen ändern. Nicht jeder Shader bietet dieselben Regler.

| Shader-Option | FPS-orientiert | Ausgewogen | Qualität |
| --- | --- | --- | --- |
| Shaderpreset | Low/Potato | Medium | High |
| Schattenauflösung | 512–1024 | 1024–2048 | 2048–4096 |
| Schattendistanz | 48–64 Blöcke | 64–96 Blöcke | 96–128 Blöcke |
| Render Scale (falls angeboten) | 0,7–0,85× | 0,85–1,0× | 1,0× |
| Volumetrische Beleuchtung/Nebel | Aus/Niedrig | Niedrig/Mittel | Hoch |
| Shader-Wolken | Aus/Niedrig | Niedrig/Mittel | Hoch |
| Screen Space Reflections (SSR) | Aus | Niedrig | Hoch |
| Ambient Occlusion | Aus/Niedrig | Mittel | Hoch |
| Parallax/POM | Aus | Aus | Optional |
| Tiefenschärfe/Motion Blur | Aus | Aus | Nach Geschmack |
| Bloom | Aus/Niedrig | Niedrig | Nach Geschmack |
| TAA/Kantenglättung | Shader-Standard oder niedrig | Standard | Nach Bedarf |

Schattenauflösung, Render Scale, volumetrische Effekte, Reflexionen und aufwendige Wolken zuerst prüfen. Manche Shader benötigen bestimmte Auflösungen und Einstellungen; bei defekter Darstellung auf das Preset zurückgehen. TAA kann für korrekte zeitliche Effekte erforderlich sein. PBR-/POM-Texturen nur bei ausreichend VRAM verwenden.

**Reihenfolge für Shader-Performance:**

1. GPU-Zuweisung kontrollieren und Shader einmal ohne weitere experimentelle Mods testen.
2. Preset auf Medium oder Low stellen.
3. Schattenreichweite und -auflösung senken.
4. Volumetrische Effekte, Reflexionen und Shader-Wolken reduzieren.
5. Falls die GPU weiterhin limitiert: interne Renderauflösung oder Spielauflösung senken.
6. Sichtweite und Entitätsdistanz anpassen, bis die Ziel-FPS stabil erreicht werden.

[ShaderLABS: Performance Tips](https://shaderlabs.org/wiki/Performance_Tips)

---

[10. Mod-Einstellungen](10-Mod-Einstellungen) · [Startseite](Home) · [12. Chunks und Server](12-Chunks-und-Server)
