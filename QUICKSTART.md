# 🚀 Guide de Démarrage Rapide

Guide condensé pour lancer l'application en 5 minutes.

---

## ⚡ Installation Express

### 1️⃣ Installer les Dépendances

```bash
# Backend
cd backend
npm install

# Frontend (dans un nouveau terminal)
cd frontend
npm install
```

### 2️⃣ Configuration

**Backend** - Créez `backend/.env` :
```env
PORT=5000
JWT_SECRET=votre_secret_jwt_complexe_ici
CORS_ORIGIN=http://localhost:3000
XML_DATA_PATH=./src/data/xml
XSD_SCHEMA_PATH=./src/data/xsd
XSLT_TRANSFORM_PATH=./src/data/xslt
```

**Frontend** - Créez `frontend/.env.local` :
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_DEFAULT_LOCALE=fr
```

### 3️⃣ Lancer l'Application

**Terminal 1 - Backend** :
```bash
cd backend
npm run dev
```
✅ Backend disponible sur http://localhost:5000

**Terminal 2 - Frontend** :
```bash
cd frontend
npm run dev
```
✅ Frontend disponible sur http://localhost:3000

---

## 📂 Commandes Utiles

### Backend
```bash
npm run dev      # Mode développement avec rechargement auto
npm start        # Mode production
npm test         # Lancer les tests
```

### Frontend
```bash
npm run dev      # Mode développement
npm run build    # Build production
npm start        # Lancer le build
npm run lint     # Vérifier le code
```

---

## 🔑 Comptes de Test (À créer)

Lors de l'implémentation, créez ces comptes de test :

| Rôle | Email | Mot de passe |
|------|-------|--------------|
| Admin | admin@medical.com | Admin123! |
| Médecin | medecin@medical.com | Medecin123! |
| Secrétaire | secretaire@medical.com | Secretaire123! |
| Patient | patient@medical.com | Patient123! |

---

## 🎯 Points d'Accès Principaux

### Frontend
- **Accueil** : http://localhost:3000
- **Connexion** : http://localhost:3000/login
- **Inscription** : http://localhost:3000/register
- **Admin** : http://localhost:3000/admin
- **Médecin** : http://localhost:3000/medecin
- **Secrétaire** : http://localhost:3000/secretaire
- **Patient** : http://localhost:3000/patient

### Backend API
- **Base** : http://localhost:5000/api
- **Auth** : http://localhost:5000/api/auth
- **Appointments** : http://localhost:5000/api/appointments
- **Users** : http://localhost:5000/api/users
- **Statistics** : http://localhost:5000/api/statistics

---

## 🐛 Dépannage Rapide

### ❌ Port 5000 déjà utilisé
```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Mac/Linux
lsof -ti:5000 | xargs kill -9
```

### ❌ Port 3000 déjà utilisé
```bash
# Changer le port dans package.json
"dev": "next dev -p 3001"
```

### ❌ Erreurs de modules
```bash
# Supprimer et réinstaller
rm -rf node_modules package-lock.json
npm install
```

### ❌ Erreur CORS
Vérifiez que `CORS_ORIGIN` dans `backend/.env` correspond à l'URL du frontend.

---

## 📚 Documentation Complète

- **README Principal** : [README.md](./README.md)
- **Structure Détaillée** : [STRUCTURE.md](./STRUCTURE.md)
- **Backend** : [backend/README.md](./backend/README.md)
- **Frontend** : [frontend/README.md](./frontend/README.md)

---

## ✅ Checklist Première Utilisation

- [ ] Node.js ≥ 18 installé
- [ ] Dépendances backend installées
- [ ] Dépendances frontend installées
- [ ] Fichier `.env` créé et configuré
- [ ] Fichier `.env.local` créé et configuré
- [ ] Backend lancé (port 5000)
- [ ] Frontend lancé (port 3000)
- [ ] Accès à http://localhost:3000 OK

---

## 🎉 Prochaines Étapes

Maintenant que l'environnement est prêt, vous pouvez :

1. **Créer les fichiers XML de base** dans `backend/src/data/xml/`
2. **Implémenter les schémas XSD** dans `backend/src/data/xsd/`
3. **Développer les services backend** (auth, appointments, etc.)
4. **Créer les composants frontend** pour chaque rôle
5. **Ajouter les traductions** dans `frontend/public/locales/`

Bon développement ! 💻
