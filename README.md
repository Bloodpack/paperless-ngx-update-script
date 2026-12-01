# Paperless-ngx Update-Skript

Ein Bash-Skript zum Aktualisieren oder Reparieren einer **nativen
Paperless-ngx-Installation** auf Ubuntu. Die Bedienung erfolgt
vollständig über ein Textmenü in der SSH-Konsole -- ohne `dialog` oder
grafische Fenster.

> **Wichtig:** Dieses Skript ist auf eine konkrete Installationsumgebung
> ausgelegt. Vor der Verwendung müssen die Einstellungen im Kopf der
> Skriptdatei mit der eigenen Installation übereinstimmen. Es ist kein
> allgemeines Installations- oder Update-Skript für jede
> Paperless-ngx-Umgebung.

**Besonderer Hinweis zur E-Rechnung-Erweiterung:**

Dieses Skript unterstützt zusätzlich die Aktualisierung der
Python-Erweiterung **paperless-ngx-erechnung**. Die Erweiterung muss
bereits in der virtuellen Python-Umgebung von Paperless-ngx installiert
sein. Das Skript bietet eine separate Menüoption für die unabhängige
Aktualisierung der Erweiterung.

## Funktionen

-   Prüft die installierte Paperless-ngx-Version und fragt die aktuelle
    GitHub-Release-Version ab.
-   Bietet ein Textmenü für normales Update, Reparatur, erzwungenes
    Update, Abbruch oder die ausschließliche Aktualisierung der
    E-Rechnung-Erweiterung.
-   Aktualisiert bei einem erfolgreichen Paperless-ngx-Update
    automatisch auch die E-Rechnung-Erweiterung.
-   Ermöglicht die unabhängige Aktualisierung von
    `paperless-ngx-erechnung`, ohne Paperless-ngx selbst zu
    aktualisieren.
-   Verhindert Downgrades.
-   Lädt das Release-Archiv herunter und prüft unter anderem den
    `xz`-Integritätstest, die Archivpfade und die Version im Archiv.
-   Stoppt die Paperless-Dienste für ein konsistentes Backup.
-   Erstellt eine vollständige Dateikopie der Installation sowie
    PostgreSQL-Dumps.
-   Prüft die Dateikopie und den PostgreSQL-Dump vor der
    Veröffentlichung des Backups.
-   Bewahrt maximal drei vollständige Backups auf. Bei einem neuen
    erfolgreichen Backup wird das älteste Backup gelöscht.
-   Richtet `pip` bei Bedarf mit `ensurepip` ein und installiert
    anschließend die Python-Abhängigkeiten.
-   Aktualisiert die E-Rechnung-Erweiterung über `pip`.
-   Führt Datenbankmigrationen und weitere Paperless-Verwaltungsbefehle
    aus.
-   Prüft nach der Installation die Version und den Status der
    Paperless-Dienste.

## Menü

Beim Start erscheint eine Auswahl in der Konsole:

``` text
========================================
       PAPERLESS-NGX UPDATE
========================================
Installierte Version : 3.4.1
Verfügbare Version   : 3.4.1

Bitte Aktion auswählen:

  1) Normales Update
     Nur installieren, wenn GitHub neuer ist.

  2) Reparatur
     Installierte Version erneut installieren.

  3) Erzwungenes Update
     GitHub-Version installieren, sofern kein Downgrade.

  4) Abbrechen

  5) Nur E-Rechnung-Erweiterung aktualisieren
     Paperless-ngx bleibt unverändert.

Ihre Auswahl [1-5]:
```

### Menüoptionen

  -----------------------------------------------------------------------
  Option                              Funktion
  ----------------------------------- -----------------------------------
  `1` -- Normales Update              Installiert die GitHub-Version nur,
                                      wenn sie neuer als die installierte
                                      Version ist. Ist Paperless-ngx
                                      bereits aktuell, wird das Skript
                                      ohne Aktualisierung der
                                      E-Rechnung-Erweiterung beendet. Bei
                                      einem tatsächlichen Update wird
                                      anschließend auch die
                                      E-Rechnung-Erweiterung
                                      aktualisiert.

  `2` -- Reparatur                    Lädt die aktuell installierte
                                      Paperless-ngx-Version erneut
                                      herunter und installiert sie.
                                      Anschließend wird auch die
                                      E-Rechnung-Erweiterung
                                      aktualisiert.

  `3` -- Erzwungenes Update           Installiert die aktuelle
                                      GitHub-Version auch dann, wenn sie
                                      der installierten Version
                                      entspricht. Ein Downgrade wird
                                      verhindert. Anschließend wird auch
                                      die E-Rechnung-Erweiterung
                                      aktualisiert.

  `4` -- Abbrechen                    Beendet das Skript ohne Update.

  `5` -- Nur E-Rechnung               Aktualisiert ausschließlich
                                      `paperless-ngx-erechnung`.
                                      Paperless-Programmdateien und
                                      Datenbankmigrationen bleiben
                                      unangetastet.
  -----------------------------------------------------------------------

**Wichtig:** Bei Option 5 werden die Paperless-Dienste ebenfalls
gestoppt und anschließend wieder gestartet. Vorher wird ein
vollständiges Backup einschließlich PostgreSQL-Datenbank erstellt.

## Voraussetzungen

Das Skript erwartet eine native Installation mit folgender Struktur und
Konfiguration:

  Einstellung                 Erwarteter Wert
  --------------------------- ---------------------------------
  Betriebssystem              Ubuntu 26.04 (Zielumgebung)
  Paperless-Verzeichnis       `/opt/paperless`
  Paperless-Benutzer          `paperless`
  Virtuelle Python-Umgebung   `/opt/paperless/venv`
  Konfiguration               `/opt/paperless/paperless.conf`
  Backup-Verzeichnis          `/opt/paperless-backup`
  PostgreSQL-Datenbank        `paperlessdb`
  PostgreSQL-Port             `5433`
  Update-Log                  `/var/log/paperless-update.log`

Die Werte sind im Skript als Variablen hinterlegt und müssen bei
abweichender Installation angepasst werden.

### E-Rechnung-Erweiterung

Für die Nutzung der zusätzlichen Update-Funktion muss die Erweiterung
**paperless-ngx-erechnung** bereits in der virtuellen Python-Umgebung
von Paperless-ngx installiert sein.

Die Installation erfolgt mit folgendem Befehl:

``` bash
sudo -u paperless /opt/paperless/venv/bin/pip install --upgrade paperless-ngx-erechnung
```

Das Skript verwendet anschließend genau diese Python-Umgebung, um die
Erweiterung zu aktualisieren.

Bei einem regulären Paperless-ngx-Update (Option 1, 2 oder 3) wird die
E-Rechnung-Erweiterung automatisch mit aktualisiert.

Mit Option 5 kann die Erweiterung unabhängig von Paperless-ngx
aktualisiert werden.

**Hinweis:** Option 5 setzt voraus, dass das Python-Paket bereits
installiert ist. Fehlt es, bricht das Skript mit einer entsprechenden
Fehlermeldung ab.

### Benötigte Systemprogramme

Das Skript prüft beim Start, ob folgende Programme verfügbar sind:

-   `curl`
-   `jq`
-   `tar`
-   `xz`
-   `rsync`
-   `sudo`
-   `systemctl`
-   `systemd-run`
-   `python3`
-   `sha256sum`
-   `pg_dump`, `pg_dumpall`, `pg_restore`, `psql`
-   `flock`
-   `du`, `df`, `stat`, `mktemp`
-   `awk`, `find`, `sort`, `dirname`
-   `rm`, `chmod`, `chown`

Außerdem werden systemd-Dienste mit diesen Namen erwartet:

-   `paperless-consumer`
-   `paperless-task-queue`
-   `paperless-scheduler`
-   `paperless-webserver`

Die Datei `/opt/paperless/paperless.conf` muss vorhanden sein, dem
Benutzer `paperless` gehören und die vom Skript abgefragten
Datenbankwerte enthalten. Das Skript liest die Datei über systemd als
`EnvironmentFile`; es lädt sie ausdrücklich nicht mit Bash `source`.

## Installation

1.  Lade `paperless_update.sh` aus diesem Repository herunter.

2.  Prüfe die Konfigurationswerte am Anfang der Datei und passe sie
    gegebenenfalls an.

3.  Stelle sicher, dass die E-Rechnung-Erweiterung wie oben beschrieben
    installiert ist.

4.  Übertrage die Datei auf den Paperless-Server, zum Beispiel nach:

    ``` text
    /opt/projects/paperless-ngx-update-script/paperless_update.sh
    ```

5.  Setze das Ausführungsrecht:

    ``` bash
    chmod 750 /opt/projects/paperless-ngx-update-script/paperless_update.sh
    ```

6.  Prüfe die Bash-Syntax:

    ``` bash
    bash -n /opt/projects/paperless-ngx-update-script/paperless_update.sh
    ```

7.  Starte das Skript als `root`:

    ``` bash
    /opt/projects/paperless-ngx-update-script/paperless_update.sh
    ```

Alternativ kann es direkt mit Bash gestartet werden:

``` bash
bash /opt/projects/paperless-ngx-update-script/paperless_update.sh
```

## Ablauf und Backup

Vor dem Austausch der Programmdateien führt das Skript folgende Schritte
aus:

1.  Prüft die Installation, Konfiguration, Datenbankverbindung und den
    verfügbaren Speicherplatz.
2.  Lädt das gewünschte Paperless-ngx-Release herunter und prüft das
    Archiv.
3.  Stoppt die vier Paperless-Dienste.
4.  Kopiert `/opt/paperless` vollständig in ein neues
    Backup-Verzeichnis.
5.  Erstellt einen PostgreSQL-Dump im Custom-Format und sichert die
    PostgreSQL-Rollen.
6.  Prüft die Dateikopie, den PostgreSQL-Dump und die Prüfsummen der
    Datenbank-Backups.
7.  Benennt das Backup erst nach erfolgreicher Prüfung in ein reguläres
    Backup-Verzeichnis um.

Backups werden nach folgendem Muster angelegt:

``` text
/opt/paperless-backup/paperless-backup-JJJJMMTT-HHMMSS/
```

Ein Backup enthält unter anderem:

``` text
filesystem/
postgresql-paperlessdb.dump
postgresql-globals.sql
SHA256SUMS
README.txt
```

Die vollständige Dateikopie umfasst unter anderem:

-   Paperless-ngx-Programmdateien
-   Virtuelle Python-Umgebung einschließlich installierter Erweiterungen
-   Konfiguration
-   `data`
-   `media`
-   `consume`
-   `export`
-   `log`

Die Backup-Aufbewahrung ist auf maximal drei vollständige Backups
begrenzt. Erst nachdem ein neues Backup erfolgreich erstellt und geprüft
wurde, wird das älteste Backup gelöscht.

> Die Erstellung und Prüfung eines Backups ist kein vollständiger
> Wiederherstellungstest. Ein Restore sollte separat und kontrolliert
> getestet werden.

### Besonderheit bei Option 5

Auch bei der ausschließlichen Aktualisierung der E-Rechnung-Erweiterung
wird zunächst ein vollständiges Backup einschließlich
PostgreSQL-Datenbank erstellt.

Anschließend wird ausschließlich das Python-Paket
`paperless-ngx-erechnung` aktualisiert. Die Paperless-Programmdateien
und die Datenbank werden nicht verändert. Danach werden die vier
Paperless-Dienste wieder gestartet und überprüft.

## Fehlerverhalten

-   Tritt ein Fehler auf, bevor die Programmdateien ausgetauscht wurden,
    versucht das Skript, die zuvor gestoppten Paperless-Dienste wieder
    zu starten.
-   Tritt ein Fehler auf, nachdem der Austausch der Programmdateien
    begonnen hat, bleiben die Dienste aus Sicherheitsgründen gestoppt.
    Das soll verhindern, dass Paperless mit einem unvollständigen oder
    gemischten Programmstand gestartet wird.
-   Auch bei einem Fehler während der Aktualisierung der
    E-Rechnung-Erweiterung bleiben die Dienste zur Sicherheit gestoppt.
-   In diesem Fall zuerst das Log und den angegebenen Backup-Pfad
    prüfen. Eine Wiederherstellung sollte kontrolliert und passend zur
    Installation erfolgen. Das Skript führt **keine automatische
    Wiederherstellung** durch.

## Protokoll

Das Skript schreibt sein Protokoll nach:

``` text
/var/log/paperless-update.log
```

Die Ausgaben werden außerdem in der Konsole angezeigt.

## Sicherheitshinweise

-   Vor dem ersten Einsatz eine unabhängige Sicherung der VM bzw. des
    Servers erstellen.
-   Das Skript zunächst in einer Testumgebung prüfen.
-   Vor jedem Lauf sicherstellen, dass ausreichend freier Speicherplatz
    für eine vollständige Dateikopie und den Datenbank-Dump vorhanden
    ist.
-   Das Skript benötigt Root-Rechte und verändert Programmdateien sowie
    die Python-Umgebung von Paperless-ngx.
-   Während des Backups und der Installation sind die Paperless-Dienste
    gestoppt.
-   Das Skript ist auf die oben angegebene native Installation
    zugeschnitten. Docker-, Podman- oder andere Installationsvarianten
    werden nicht unterstützt.
-   Die Release-Dateien werden von den offiziellen
    Paperless-ngx-GitHub-Releases bezogen.
-   Die E-Rechnung-Erweiterung wird über PyPI aus dem Paket
    `paperless-ngx-erechnung` bezogen.
