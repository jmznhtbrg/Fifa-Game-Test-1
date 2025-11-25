# Railway Deployment - GitHub Push Anleitung

## ✅ Durchgeführte Änderungen

1. ✅ `requirements.txt` wurde ins Hauptverzeichnis verschoben
2. ✅ `Procfile` wurde im Hauptverzeichnis erstellt
3. ✅ `railway.json` wurde im Hauptverzeichnis erstellt
4. ✅ Alle Änderungen wurden committed

## 📤 Projekt auf GitHub pushen

### Option 1: Neues Repository auf GitHub erstellen

1. **Erstelle ein neues Repository auf GitHub:**
   - Gehe zu https://github.com/new
   - Wähle einen Repository-Namen (z.B. `higher_or_lower_Fifa`)
   - Wähle **nicht** "Initialize with README" (Repository sollte leer sein)
   - Klicke auf "Create repository"

2. **Verbinde dein lokales Repository mit GitHub:**
   ```bash
   cd /Users/ferdinandguethler/Desktop/higher_or_lower_Fifa
   git remote add origin https://github.com/DEIN_USERNAME/DEIN_REPO_NAME.git
   git branch -M main
   git push -u origin main
   ```

### Option 2: Bestehendes Repository verwenden

Falls du bereits ein GitHub-Repository hast:

```bash
cd /Users/ferdinandguethler/Desktop/higher_or_lower_Fifa
git remote add origin https://github.com/DEIN_USERNAME/DEIN_REPO_NAME.git
git branch -M main
git push -u origin main
```

### Option 3: SSH verwenden (empfohlen für häufige Pushes)

```bash
cd /Users/ferdinandguethler/Desktop/higher_or_lower_Fifa
git remote add origin git@github.com:DEIN_USERNAME/DEIN_REPO_NAME.git
git branch -M main
git push -u origin main
```

## 🚂 Railway Deployment

Nach dem Push auf GitHub:

1. Gehe zu https://railway.app
2. Erstelle ein neues Projekt
3. Wähle "Deploy from GitHub repo"
4. Wähle dein Repository aus
5. Railway erkennt automatisch die `Procfile` und `railway.json` Dateien
6. Die App wird automatisch deployed!

## 📝 Hinweise

- Stelle sicher, dass `requirements.txt` alle benötigten Dependencies enthält
- Die `run.py` Datei muss unter `higher_or_lower_Fifa/run.py` liegen (✅ bereits korrekt)
- Railway verwendet automatisch die Konfiguration aus `Procfile` und `railway.json`

