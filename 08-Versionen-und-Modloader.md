# 8. Versionen und Modloader

## So liest du die Tabelle

1. Notiere deine genaue Minecraft-Version (auch die letzte Patchnummer) und den Modloader.
2. Öffne die Projektseite der Mod aus [Performance-Mods](07-Performance-Mods), klicke auf **Versions / Files** und setze beide Filter.
3. Installiere nur einen ausdrücklich passenden Build und seine Abhängigkeiten. Gibt es keinen, überspringe die Mod.

Die folgende Matrix dient der Vorauswahl; F/N bezeichnet Kandidaten für Fabric/NeoForge im jeweiligen Versionszweig laut bisherigem Recherchestand; nicht jede Kombination wurde erneut verifiziert, nicht dass jede Mod-Datei mit jeder Patchversion funktioniert. Bei nicht vollständig verifizierten Kombinationen ist der Versionsfilter maßgeblich. Die neueren 26.x-Builds können andere Grafik- und Mod-Schnittstellen verwenden.

| Mod | 1.21.1 | 1.21.11 | 26.1.x | 26.2 | 26.3 |
| --- | --- | --- | --- | --- | --- |
| Sodium | F/N | F/N | F/N | F/N | F/N |
| Iris | F/N | F/N | F/N | F/N | F/N |
| Lithium | F/N | F/N | F/N | F/N | F/N |
| FerriteCore | F/N | F/N | F/N | F/N | Versionsfilter prüfen |
| ImmediatelyFast | F/N | F/N | F/N | F/N | F/N |
| Entity Culling | F/N | F/N | F/N | F/N | F/N |
| More Culling | F/N | F/N | F/N | F/N | Versionsfilter prüfen |
| Sodium Extra | F/N | F/N | F/N | F/N | F/N |
| Dynamic FPS | F/N | F/N | F/N | F/N | Versionsfilter prüfen |
| ModernFix (Original) | F/N | – | N: 26.1.2 bestätigt | – | – |
| ModernFix-mVUS (Fork) | Nicht nötig | F/N | Versionsfilter prüfen | – | – |
| C2ME | F/N* | F/N* | F/N* | F/N* | F/N* |

\* C2ME separat nach Loader auswählen. Vorabversionen sind verbreitet; nur nach Backup und Kompatibilitätstest einsetzen. **–** = kein passender Original-/Fork-Build in der Recherche belegt; nicht erzwingen.

### 6.1 Minecraft 1.21.1 (Java 21)

Gute Ausgangslage für bestehende, umfangreiche Modpacks. Beide Loader haben eine breite Auswahl der genannten Basis-Mods. ModernFix ist hier als Originalprojekt für beide Loader eine sinnvolle Ergänzung. Auch Lithium und Sodium sind nativ für NeoForge verfügbar. Ältere NeoForge-Packs können Embeddium statt Sodium voraussetzen: nicht beide Renderer parallel installieren und abhängige Mods zuerst prüfen.

### 6.2 Minecraft 1.21.2–1.21.10 (Java 21)

Die Grundstrategie bleibt gleich. Durch Änderungen an Rendering, Datenformaten und Mod-Schnittstellen müssen Mods passend zur konkreten Spielversion ausgewählt werden. Insbesondere 1.21.2–1.21.4, 1.21.5–1.21.8 sowie 1.21.9–1.21.10 getrennt prüfen. Für ModernFix sind Original-Builds und der Fork je nach Version unterschiedlich verfügbar; keine ältere Datei umbenennen oder erzwingen.

### 6.3 Minecraft 1.21.11 (Java 21)

Die Basis aus Sodium, Lithium, FerriteCore, ImmediatelyFast und Entity Culling bleibt empfehlenswert. Für ModernFix ist [ModernFix-mVUS](https://modrinth.com/mod/modernfix-mvus) ein separater Fork, der 1.21.5–1.21.11 unterstützt. Original und Fork niemals gleichzeitig installieren. Fork nur bei konkretem Bedarf und getesteter Kompatibilität verwenden.

### 6.4 Minecraft 26.1.x (Java 25)

Mojang hat die Jahresnummerierung eingeführt; 26.1 ist der Nachfolger der 1.21.x-Reihe, nicht eine normale 1.26-Version. Java 25 ist hier erforderlich. Die entfallene Verschleierung des Spielcodes bedeutet nicht, dass ältere Mod-JARs automatisch funktionieren. Für NeoForge 26.1.2 gibt es einen bestätigten [ModernFix-Build](https://modrinth.com/mod/modernfix/version/mKbwUMKg); für Fabric den Fork nur bei passendem Versionsfilter nutzen.

### 6.5 Minecraft 26.2 und 26.3 (Java 25)

Die neuere Grafikarchitektur ist besonders relevant für Sodium und Iris. Mojang führte mit 26.2 einen experimentellen Vulkan-Backend neben OpenGL ein. Für Iris zunächst **OpenGL bevorzugen**, sofern das konkrete Iris-/Sodium-Release nicht ausdrücklich Unterstützung des alternativen Backends zusichert. Vulkan nicht allein wegen seines Namens als schneller betrachten.

26.3 enthält weitere Änderungen an der Grafikpipeline, unter anderem an Transparenz. Bei Grafikproblemen zuerst ohne Shader testen und dann den passenden Shader-Build aktivieren. ModernFix nicht aus älteren Versionen übernehmen. Auf zukünftigen 26.x-Releases zuerst Java-Anforderung und Freigaben der Mods prüfen.

[Mojang: Versionsnummerierung](https://www.minecraft.net/de-de/article/minecraft-new-version-numbering-system) · [26.1](https://www.minecraft.net/de-de/article/minecraft-java-edition-26-1) · [26.2](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-2) · [26.3](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3)

---

[7. Performance-Mods installieren](07-Performance-Mods) · [Startseite](Home) · [9. Minecraft-Grafik](09-Minecraft-Grafik)
