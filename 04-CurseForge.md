# 4. CurseForge einstellen

## Schritt 1: Profil und Launcher-Modus öffnen

1. Beende Minecraft. Starte CurseForge und wähle **Minecraft** → **My Modpacks / Meine Modpacks**.
2. Öffne das gewünschte Profil. Klicke auf die drei Punkte und wähle **Profile Options / Profiloptionen**.
3. Notiere die Minecraft-Version und den Modloader. CurseForge kann entweder über den offiziellen Minecraft Launcher oder direkt starten. Den Modus findest du unter dem globalen Zahnrad → Minecraft → Launcher-Einstellungen. Für diesen Vergleich musst du den Modus nicht wechseln.

![Bildplatzhalter: CurseForge: Drei-Punkte-Menü und Profile Options](images/09-curseforge-profile.png)

## Schritt 2: Java-Version pro Profil auswählen

CurseForge unterstützt eine Java-Versionsüberschreibung pro Profil seit App 1.308 (9. Juni 2026). Diese Versionswahl ist nicht zwingend dasselbe wie die Auswahl eines konkreten EXE-Pfads.

1. Aktualisiere die CurseForge App, falls die Java-Versionsoption nicht vorhanden ist.
2. Öffne **Profile Options** und suche nach Java-Version bzw. Java-Override.
3. Wähle Java 21 für 1.21.x oder Java 25 für die behandelten 26.x-Releases, sofern das Profil diese Auswahl anbietet.
4. Falls ein lokaler Pfad pro Profil angeboten wird, wähle die `java.exe` aus dem passenden Temurin-`bin`-Ordner. Wenn lediglich die Hauptversion auswählbar ist, benutze Schritt 3.

## Schritt 3: Einen konkreten Temurin-Pfad hinterlegen

1. Klicke auf das globale Zahnrad unten in CurseForge und wähle unter den spielspezifischen Einstellungen **Minecraft**.
2. Scrolle zum Java-Bereich. Suche die Auswahl für Java Executable / Java-Installation und die passende Java-Hauptversion (falls getrennt angezeigt).
3. Klicke auf **Browse / Durchsuchen** und wähle die `java.exe` aus der installierten Temurin-Version. Prüfe, dass nicht versehentlich Java 21 für Java-25-Packs gewählt wurde.
4. Übernimm die Einstellung. **Achtung:** Ein globaler Pfad kann alle Profile betreffen, die diese Vorgabe nutzen. Sichere die alten Werte und prüfe weitere Profile. Falls die App nur einen gemeinsamen Pfad anbietet, nicht wahllos zwischen unterschiedlichen Java-Hauptversionen starten; bei Bedarf auf CurseForge Default zurücksetzen.

### Falls ausschließlich dieses eine Profil einen eigenen EXE-Pfad erhalten soll

Wenn CurseForge im Profil keinen Dateipfad anbietet, aber über den offiziellen Minecraft Launcher startet:

1. Starte das Profil bis zum offiziellen Launcher; starte das Spiel noch nicht.
2. Öffne dort **Installationen** und suche den von CurseForge erzeugten Eintrag. Falls er bearbeitbar ist, öffne die drei Punkte → Bearbeiten → Weitere Optionen.
3. Stelle unter Java Executable die passende `javaw.exe` ein, speichere und starte.
4. Prüfe den tatsächlichen Pfad im Task-Manager. CurseForge kann den generierten Launcher-Eintrag beim nächsten Start überschreiben; diese Methode ist daher nur eine Ausweichlösung und nicht dauerhaft garantiert. Wenn der Eintrag nicht bearbeitbar ist oder überschrieben wird, nutze die angebotene CurseForge-Konfiguration bzw. die Standard-Runtime.

## Schritt 4: RAM pro Profil setzen

1. Zurück zu **My Modpacks** → Profil → drei Punkte → **Profile Options**.
2. Unter **Memory Settings** die eigene Zuweisung (**Custom RAM Allocation**) wählen, sofern vorhanden. Statt einer globalen Vorgabe kannst du den Regler für dieses Profil verwenden.
3. Beispiel: 4096 MB = 4 GiB, 6144 MB = 6 GiB, 8192 MB = 8 GiB. [RAM-Richtwerte](06-RAM-und-JVM) beachten. Nicht den gesamten PC-RAM zuweisen.

![Bildplatzhalter: CurseForge: Custom RAM Allocation und RAM-Regler](images/13-curseforge-ram.png)

## Schritt 5: JVM-Argumente pro Profil setzen

1. Im selben Profilfenster nach **Additional Arguments / zusätzlichen Java-Argumenten** suchen. Aktiviere gegebenenfalls die eigene Vorgabe.
2. Sichere alte Argumente. Wähle genau ein Profil aus [RAM und JVM](06-RAM-und-JVM), z. B. `-XX:+UseG1GC` für Java 21 oder `-XX:+UseZGC` für Java 25.
3. Entferne widersprüchliche GC-Flags aus eigenen/globalen Argumenten, behalte notwendige Pack-Argumente. Kein zusätzliches `-Xmx` zum RAM-Regler eintragen.
4. Starte das Profil und überprüfe die effektiven Flags (jcmd/GC-Log). Bei Verwendung des offiziellen Launchers kann dieser eigene Argumente hinzufügen. Nicht zwei Collector-Flags erzwingen; wenn nötig auf Standard zurücksetzen.

![Bildplatzhalter: CurseForge: Additional Arguments in Profile Options](images/14-curseforge-arguments.png)

## Schritt 6: Kontrolle und Rückgängig machen

Prüfe Java-Dateipfad und GPU nach [GPU zuweisen](05-GPU-zuweisen). Bei Startfehlern die alten Argumente wiederherstellen, RAM und Java-Override auf Standard setzen und einen ggf. geänderten globalen Java-Pfad auf **CurseForge Default** zurücksetzen. Bei mehreren Profilen nacheinander testen.

Quellen: [CurseForge – Getting Started](https://support.curseforge.com/support/solutions/articles/9000218572-getting-started), [App 1.308: Java-Override pro Profil](https://blog.curseforge.com/app-release-notes-1-308/), [Java Executable](https://support.curseforge.com/support/solutions/articles/9000218027-issues-rated-to-the-forge-modloader), [RAM pro Profil](https://blog.curseforge.com/how-to-allocate-more-ram-to-minecraft/). Die genaue Darstellung der Profil-Java-Auswahl wurde nicht an einer laufenden App geprüft.

---

[3. Modrinth einstellen](03-Modrinth) · [Startseite](Home) · [5. GPU zuweisen](05-GPU-zuweisen)
