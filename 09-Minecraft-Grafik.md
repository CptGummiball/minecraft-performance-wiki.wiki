# 9. Minecraft-Grafik

## Schritt 1: Grafikmenü öffnen

1. Starte deine Instanz. Öffne im Hauptmenü **Optionen → Grafikeinstellungen / Video Settings** (mit Sodium kann die Oberfläche anders aussehen).
2. Beginne mit der Spalte „Ausgewogen“, bei schwächerer Hardware mit der linken Spalte.
3. Ändere zuerst Renderdistanz und Simulationsdistanz. Übernimm die Einstellungen und teste dieselbe Szene.
4. Stelle danach Effekte, Partikel und Wolken ein. Die FPS-Begrenzung erst nach dem Vergleich auf einen dauerhaft erreichbaren Wert setzen.

Die folgenden Profile sind Startpunkte. Die Namen und Verfügbarkeit einzelner Optionen unterscheiden sich je nach Version und Sodium-Release. Bei Shadern können Einstellungen durch den Shader überschrieben werden.

| Einstellung | Schwächerer PC | Ausgewogen | Starker PC |
| --- | --- | --- | --- |
| Renderdistanz | 6–8 Chunks | 10–12 | 16–20 |
| Simulationsdistanz | 4–5 Chunks | 5–8 | 8–10 |
| Grafik/Qualität | Schnell | Schnell/Schön | Schön |
| Wolken | Aus | Aus/Schnell | Nach Bedarf |
| Partikel | Minimal | Verringert | Alle |
| Entitätsdistanz | 50 % | 75 % | 100 % |
| Entitätsschatten | Aus | Aus/An | An |
| Mipmap-Level | 2 | 4 | 4 |
| Biomübergänge | 0–2 Blöcke | 2 Blöcke | 2–5 Blöcke |
| Beleuchtungsqualität | Niedrig/An nach Bedarf | An | An |
| Verbesserte Transparenz (falls vorhanden) | Aus | Nach Bedarf | Nach Bedarf |
| Texturpakete | 16×/32× | 16×/32× | Nach VRAM |
| FPS-Limit | 45–60 | 60–120 | 120–165 oder Monitorziel |
| VSync | Aus beim Messen; sonst nach Bedarf | Nach Bedarf | Nach Bedarf |

- Renderdistanz betrifft sichtbares Terrain und Chunk-Arbeit; Simulationsdistanz betrifft die Spielsimulation, besonders im Singleplayer. Auf fremden Servern kontrolliert der Server die Simulation und begrenzt die gesendeten Chunks.
- Eine niedrigere Auflösung bringt vor allem bei GPU-Limit mehr FPS, etwa mit Shadern. Bei CPU-Limit ist der Effekt meist kleiner.
- FPS-Limit anhand der dauerhaft erreichbaren FPS und des Displays wählen. Ein stabiles Limit kann Hitze, Stromverbrauch und Lastspitzen senken. VSync verhindert Tearing, kann aber Latenz beeinflussen. Bei VRR (FreeSync/G-SYNC) kann ein Limit knapp unter der maximalen Bildwiederholrate sinnvoll sein.
- Mipmaps verbessern Texturstabilität in der Ferne; Abschalten ist nicht automatisch schneller. Bei VRAM-Mangel zunächst hochauflösende Ressourcenpakete reduzieren.
- Im Singleplayer können große Mob-Farmen, komplexe Maschinen und viele geladene Chunks auch ohne Shader niedrige FPS oder TPS verursachen.

---

[8. Versionen und Modloader](08-Versionen-und-Modloader) · [Startseite](Home) · [10. Mod-Einstellungen](10-Mod-Einstellungen)
