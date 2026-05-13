# 🚀 Déploiement SafetyMonitor sur Railway
## Projet en ligne 24h/24 — même PC éteint

---

## ÉTAPE 1 — Créer un compte GitHub (si pas déjà fait)

1. Va sur **https://github.com**
2. Clique **"Sign up"** → crée un compte gratuit
3. Vérifie ton email

---

## ÉTAPE 2 — Mettre le projet sur GitHub

### Sur ton PC (dans VS Code terminal) :

```powershell
# Va dans le dossier du projet
cd "C:\Users\maste\OneDrive\Desktop\safetymonitor_web_v11_ssl\safetymonitor\safetymonitor_web"

# Initialise Git
git init
git add .
git commit -m "SafetyMonitor v11 - initial deploy"
```

### Sur GitHub.com :
1. Clique le **"+"** en haut à droite → **"New repository"**
2. Nom : `safetymonitor`
3. Visibilité : **Private** ✅
4. Clique **"Create repository"**
5. Copie les commandes qui apparaissent (genre) :

```powershell
git remote add origin https://github.com/TON-USERNAME/safetymonitor.git
git branch -M main
git push -u origin main
```

---

## ÉTAPE 3 — Déployer sur Railway

1. Va sur **https://railway.app**
2. Clique **"Start a New Project"**
3. **"Deploy from GitHub repo"**
4. Connecte ton compte GitHub → sélectionne `safetymonitor`
5. Railway détecte Python automatiquement ✅

---

## ÉTAPE 4 — Configurer les variables d'environnement sur Railway

Dans Railway → ton projet → **"Variables"** → ajoute ces variables :

```
SECRET_KEY          = SafetyMonitor2025!xK9#mPqR
SMTP_USER           =
SMTP_PASSWORD       =
EMAIL_FROM          =
FORCE_HTTPS         = 1
ADMIN_REG_CODE      = SAFETYMONITOR_ADMIN_2024
```

> ⚠️ Laisse SMTP_USER et EMAIL_FROM vides pour l'instant
> (le code de vérification apparaîtra dans les logs Railway)

---

## ÉTAPE 5 — Obtenir ton lien public

1. Railway → ton projet → onglet **"Settings"**
2. Section **"Domains"** → clique **"Generate Domain"**
3. Tu obtiens un lien comme :
   ```
   https://safetymonitor-production-xxxx.up.railway.app
   ```
4. Ce lien fonctionne **24h/24 même PC éteint** ✅
5. HTTPS inclus automatiquement ✅

---

## ÉTAPE 6 — Vérifier que le projet est en ligne

### Méthode 1 — Dashboard Railway
- Va sur **railway.app** → tu vois ton projet
- Statut **"Active"** = en ligne ✅
- Statut **"Failed"** = erreur (voir logs)

### Méthode 2 — Voir les logs en temps réel
- Railway → ton projet → onglet **"Logs"**
- Tu vois exactement ce qui se passe comme dans le terminal VS Code

### Méthode 3 — Uptime monitor gratuit
Va sur **https://uptimerobot.com** :
1. Crée un compte gratuit
2. **"Add New Monitor"**
3. Type : **HTTP(s)**
4. URL : ton lien Railway
5. Interval : 5 minutes
6. Tu reçois un email si le site tombe ✅

---

## ÉTAPE 7 — Mettre à jour le projet après modification

Quand tu modifies des fichiers sur ton PC :

```powershell
git add .
git commit -m "description de la modification"
git push
```

Railway redéploie automatiquement en 2 minutes ✅

---

## ⚠️ Points importants Railway

| Sujet | Info |
|-------|------|
| Plan gratuit | 500h/mois (suffisant pour 1 projet) |
| HTTPS | Inclus automatiquement |
| Domaine custom | Possible (ex: monsite.com) |
| Base de données | SQLite OK pour dev, PostgreSQL recommandé prod |
| Fichiers .pt | Inclus dans le repo (attention taille GitHub 100MB max) |

---

## 🔴 Si les modèles .pt sont trop lourds pour GitHub

GitHub refuse les fichiers > 100MB. Solution :

```powershell
# Installe Git LFS (Large File Storage)
git lfs install
git lfs track "*.pt"
git add .gitattributes
git add *.pt
git commit -m "add models with LFS"
git push
```

---

## 📞 Résumé rapide

```
PC éteint → Railway tourne quand même ✅
Lien HTTPS → automatique ✅  
Mise à jour → git push ✅
Monitoring → UptimeRobot ✅
Logs → railway.app/logs ✅
```
