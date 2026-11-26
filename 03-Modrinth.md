# 3. Modrinth einstellen

## Schritt 1: Die Instanz öffnen

1. Beende Minecraft und starte die Modrinth App.
2. Wähle **Library / Bibliothek** und klicke auf das gewünschte Modpack.
3. Öffne das Zahnrad der Instanz, nicht die globalen App-Einstellungen.
4. Öffne **Java and memory / Java und Arbeitsspeicher**.

![Bildplatzhalter: Modrinth: Instanzeinstellungen und Java and memory](images/06-modrinth-instanz.png)

*Bildplatzhalter: Modrinth: Instanzeinstellungen und Java and memory*
## Schritt 2: Java ersetzen

1. Suche **Java installation**. Bei älteren App-Versionen aktiviere die lokale Überschreibung, falls vorhanden.
2. Wähle **Detect** oder **Browse** im Auswahlmenü.
3. Wähle die passende Temurin-Installation (Java 21 für 1.21.x, Java 25 für die behandelten 26.x-Releases). Bei manueller Auswahl öffne `bin` und wähle `javaw.exe` bzw. `java.exe`, wenn der Dialog diese verlangt.
4. Übernimm die Änderung. Andere Instanzen sollen unverändert bleiben.

## Schritt 3: RAM und Startparameter setzen

1. Suche **Memory allocation** und wähle einen RAM-Wert nach [RAM und JVM](06-RAM-und-JVM).
2. Sichere die bisherigen **Java arguments**. Bei älteren Versionen kann es einen Schalter für eigene Argumente geben.
3. Wähle genau ein GC-Profil aus [RAM und JVM](06-RAM-und-JVM) und ersetze nur widersprüchliche GC-Flags. Erforderliche Modpack-Argumente erhalten.
4. Übernimm die Änderungen und starte die Instanz. Prüfe die Java-Version und GPU nach [GPU zuweisen](05-GPU-zuweisen).

![Bildplatzhalter: Modrinth: RAM-Regler und Java arguments](images/08-modrinth-jvm.png)

*Bildplatzhalter: Modrinth: RAM-Regler und Java arguments*
## Rückgängig machen

In **Java and memory** die geänderten Werte einzeln auf Standard zurücksetzen (ab 0.23.2 gibt es Reset-Schaltflächen) oder die zuvor gesicherten Werte eintragen. Bei älteren Versionen die Überschreibung deaktivieren. Bei Startproblemen zuerst die zuletzt geänderten JVM-Argumente entfernen.

Quellen: [Modrinth Java installations](https://support.modrinth.com/en/articles/8797659-java-installations), [Changelog 0.23.2](https://modrinth.com/news/changelog/app/0.23.2). Menütexte können je nach Sprache/App-Build abweichen.

---

[2. Java installieren](02-Java-installieren) · [Startseite](Home) · [4. CurseForge einstellen](04-CurseForge)
