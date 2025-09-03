In dieser Anleitung erfahren Sie, wie Sie die Datenbank im Oxid Shop aktualisieren.

---

## Schritte

1. **Tabellen herunterladen**  
   ```bash
   rsync -Pavzhkl -e "ssh -o RemoteCommand=none" {source} {destination}

2. **Datenbank importieren**  
   Wechseln Sie in das Projektverzeichnis von **Oxid** und führen Sie in der Konsole folgenden Befehl aus:  
   ```bash
   vendor/bin/oxidio-db

3. **Views aktualisieren**  
   Führen Sie in der Konsole diesen Befehl aus:  
   ```bash
   bin/nw shop:install:db-views