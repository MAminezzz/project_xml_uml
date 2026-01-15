# 🏥 Système de Gestion de Rendez-vous Médicaux

Application complète de gestion de rendez-vous pour cabinet médical avec authentification multi-rôles, support multi-langue et notifications en temps réel.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-green.svg)
![Next.js](https://img.shields.io/badge/next.js-14.1.0-black.svg)
![License](https://img.shields.io/badge/license-ISC-yellow.svg)

---

## 📋 Table des Matières

- [Vue d'ensemble](#-vue-densemble)
- [Architecture](#-architecture)
- [Technologies](#-technologies-utilisées)
- [Structure du Projet](#-structure-du-projet)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Lancement de l'Application](#-lancement-de-lapplication)
- [Fonctionnalités](#-fonctionnalités)
- [Rôles Utilisateurs](#-rôles-utilisateurs)
- [Pattern Observer](#-pattern-observer)
- [Gestion des Données XML](#-gestion-des-données-xml)
- [Internationalisation](#-internationalisation)
- [API Endpoints](#-api-endpoints)
- [Tests](#-tests)
- [Contribution](#-contribution)
- [Licence](#-licence)

---

## 🎯 Vue d'ensemble

Cette application permet la gestion complète des rendez-vous médicaux avec :
- **Authentification sécurisée** (JWT) avec 4 rôles différents
- **Gestion multi-langue** (Français, Arabe, Anglais)
- **Notifications en temps réel** via le pattern Observer
- **Stockage XML** avec validation XSD et transformations XSLT
- **Interface moderne** avec Next.js 14 et Tailwind CSS

---

## 🏗️ Architecture

L'application suit une architecture **client-serveur** moderne :

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js 14)                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │  Admin   │  │ Médecin  │  │Secrétaire│  │ Patient │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│         │            │             │             │       │
│         └────────────┴─────────────┴─────────────┘       │
│                      │ REST API                          │
└──────────────────────┼───────────────────────────────────┘
                       │ HTTP/HTTPS
┌──────────────────────┼───────────────────────────────────┐
│                      ▼                                    │
│              ┌──────────────┐                            │
│              │   Express    │                            │
│              │ API Gateway  │                            │
│              └──────────────┘                            │
│                      │                                    │
│      ┌───────────────┼───────────────┐                   │
│      │               │               │                   │
│  ┌───▼────┐    ┌────▼─────┐   ┌────▼────┐              │
│  │Services│    │Middleware│   │Controllers│             │
│  └───┬────┘    └──────────┘   └─────────┘              │
│      │                                                   │
│  ┌───▼──────────────────────────────┐                   │
│  │   Pattern Observer (Notifications)│                  │
│  └───────────────────────────────────┘                  │
│                      │                                    │
│      ┌───────────────┼───────────────┐                   │
│      │               │               │                   │
│  ┌───▼────┐    ┌────▼─────┐   ┌────▼────┐              │
│  │  XML   │    │   XSD    │   │  XSLT   │              │
│  │ Storage│    │Validation│   │Transform│              │
│  └────────┘    └──────────┘   └─────────┘              │
│                  BACKEND (Node.js)                       │
└─────────────────────────────────────────────────────────┘
```

### Principes Architecturaux

- **Séparation des préoccupations** : Backend et Frontend indépendants
- **RESTful API** : Communication standardisée via HTTP/JSON
- **Pattern Observer** : Notifications événementielles découplées
- **Validation multi-niveaux** : Client, Serveur et XSD
- **Stateless Authentication** : JWT pour la scalabilité

---

## 🛠️ Technologies Utilisées

### Backend
| Technologie | Version | Description |
|-------------|---------|-------------|
| **Node.js** | 18+ | Runtime JavaScript |
| **Express** | ^4.18.2 | Framework web minimaliste |
| **xml2js** | ^0.6.2 | Parser XML ↔ JavaScript |
| **libxmljs2** | ^0.33.0 | Validation XSD |
| **jsonwebtoken** | ^9.0.2 | Authentification JWT |
| **bcryptjs** | ^2.4.3 | Hachage des mots de passe |
| **cors** | ^2.8.5 | Cross-Origin Resource Sharing |
| **dotenv** | ^16.3.1 | Variables d'environnement |
| **morgan** | ^1.10.0 | Logger HTTP |

### Frontend
| Technologie | Version | Description |
|-------------|---------|-------------|
| **Next.js** | ^14.1.0 | Framework React avec App Router |
| **React** | ^18.2.0 | Bibliothèque UI |
| **TypeScript** | ^5.3.3 | Typage statique |
| **Tailwind CSS** | ^3.4.1 | Framework CSS utility-first |
| **next-intl** | ^3.4.0 | Internationalisation (i18n) |
| **axios** | ^1.6.5 | Client HTTP |
| **zustand** | ^4.4.7 | Gestion d'état légère |
| **react-hook-form** | ^7.49.3 | Gestion de formulaires |
| **date-fns** | ^3.2.0 | Manipulation de dates |
| **lucide-react** | ^0.309.0 | Icônes modernes |

### Outils de Développement
- **Nodemon** : Rechargement automatique (dev)
- **ESLint** : Linting JavaScript/TypeScript
- **Jest** : Framework de tests
- **PostCSS** : Traitement CSS
- **Autoprefixer** : Compatibilité CSS

---

## 📁 Structure du Projet

```
medical/
├── backend/                    # API REST Node.js + Express
│   ├── src/
│   │   ├── controllers/        # Logique de gestion des requêtes
│   │   ├── models/             # Modèles de données (XML)
│   │   ├── routes/             # Définition des routes API
│   │   ├── services/           # Logique métier (XML, Auth, etc.)
│   │   ├── middleware/         # Middlewares (auth, validation)
│   │   ├── config/             # Configuration de l'app
│   │   ├── utils/              # Fonctions utilitaires
│   │   ├── observers/          # Pattern Observer (notifications)
│   │   └── data/               # Données XML
│   │       ├── xml/            # Fichiers de données XML
│   │       ├── xsd/            # Schémas de validation
│   │       └── xslt/           # Transformations XSLT
│   ├── tests/                  # Tests unitaires et d'intégration
│   ├── .env.example            # Template variables d'environnement
│   ├── package.json            # Dépendances backend
│   └── README.md               # Documentation backend
│
├── frontend/                   # Application Next.js 14
│   ├── src/
│   │   ├── app/                # App Router Next.js 14
│   │   │   ├── (auth)/         # Pages authentification
│   │   │   ├── admin/          # Dashboard Administrateur
│   │   │   ├── medecin/        # Dashboard Médecin
│   │   │   ├── secretaire/     # Dashboard Secrétaire
│   │   │   └── patient/        # Dashboard Patient
│   │   ├── components/         # Composants React
│   │   │   ├── common/         # Composants réutilisables
│   │   │   ├── admin/          # Composants spécifiques Admin
│   │   │   ├── medecin/        # Composants spécifiques Médecin
│   │   │   ├── secretaire/     # Composants spécifiques Secrétaire
│   │   │   └── patient/        # Composants spécifiques Patient
│   │   ├── lib/                # Utilitaires (API client, helpers)
│   │   ├── hooks/              # Hooks React personnalisés
│   │   ├── contexts/           # React Contexts (Auth, i18n, etc.)
│   │   ├── types/              # Définitions TypeScript
│   │   └── styles/             # Styles globaux
│   ├── public/
│   │   └── locales/            # Fichiers de traduction (fr/ar/en)
│   ├── .env.local.example      # Template variables d'environnement
│   ├── next.config.js          # Configuration Next.js
│   ├── tailwind.config.js      # Configuration Tailwind CSS
│   ├── tsconfig.json           # Configuration TypeScript
│   ├── package.json            # Dépendances frontend
│   └── README.md               # Documentation frontend
│
├── .gitignore                  # Fichiers ignorés par Git
├── README.md                   # Ce fichier
└── STRUCTURE.md                # Documentation détaillée de la structure
```

> **💡 Note** : Pour une vue détaillée de chaque dossier, consultez [STRUCTURE.md](./STRUCTURE.md)

---

## 📥 Installation

### Prérequis

Assurez-vous d'avoir installé :
- **Node.js** ≥ 18.0.0 ([Télécharger](https://nodejs.org/))
- **npm** ≥ 9.0.0 (inclus avec Node.js)
- **Git** ([Télécharger](https://git-scm.com/))

Vérifiez les versions :
```bash
node --version  # devrait afficher v18.x.x ou supérieur
npm --version   # devrait afficher 9.x.x ou supérieur
```

### Clone du Projet

```bash
# Cloner le dépôt (remplacer par votre URL Git)
git clone https://github.com/votre-username/medical-appointment-system.git

# Accéder au dossier
cd medical-appointment-system
```

### Installation Backend

```bash
# Accéder au dossier backend
cd backend

# Installer les dépendances
npm install

# Copier le fichier de configuration
cp .env.example .env

# Éditer le fichier .env avec vos paramètres
# (Voir section Configuration ci-dessous)
```

### Installation Frontend

```bash
# Accéder au dossier frontend (depuis la racine)
cd frontend

# Installer les dépendances
npm install

# Copier le fichier de configuration
cp .env.local.example .env.local

# Éditer le fichier .env.local avec vos paramètres
# (Voir section Configuration ci-dessous)
```

---

## ⚙️ Configuration

### Configuration Backend

Éditez le fichier `backend/.env` :

```env
# Serveur
PORT=5000
NODE_ENV=development

# JWT (IMPORTANT : Changez cette valeur en production !)
JWT_SECRET=votre_secret_jwt_tres_securise_et_complexe_ici

# CORS (URL du frontend)
CORS_ORIGIN=http://localhost:3000

# Chemins des données XML
XML_DATA_PATH=./src/data/xml
XSD_SCHEMA_PATH=./src/data/xsd
XSLT_TRANSFORM_PATH=./src/data/xslt
```

### Configuration Frontend

Éditez le fichier `frontend/.env.local` :

```env
# URL de l'API Backend
NEXT_PUBLIC_API_URL=http://localhost:5000/api

# Langue par défaut (fr, ar, ou en)
NEXT_PUBLIC_DEFAULT_LOCALE=fr
```

### ⚠️ Sécurité

> **IMPORTANT** : En production, assurez-vous de :
> - Changer `JWT_SECRET` par une valeur forte et unique
> - Utiliser HTTPS pour `CORS_ORIGIN` et `NEXT_PUBLIC_API_URL`
> - Ne JAMAIS committer les fichiers `.env` et `.env.local`

---

## 🚀 Lancement de l'Application

### Démarrage en Mode Développement

**Terminal 1 - Backend** :
```bash
cd backend
npm run dev
```
Le serveur démarre sur `http://localhost:5000`

**Terminal 2 - Frontend** :
```bash
cd frontend
npm run dev
```
L'application démarre sur `http://localhost:3000`

### Accès à l'Application

Ouvrez votre navigateur et accédez à :
- **Frontend** : [http://localhost:3000](http://localhost:3000)
- **API Backend** : [http://localhost:5000/api](http://localhost:5000/api)

### Démarrage en Mode Production

**Backend** :
```bash
cd backend
npm start
```

**Frontend** :
```bash
cd frontend
npm run build
npm start
```

---

## ✨ Fonctionnalités

### 👥 Pour les Patients
| Fonctionnalité | Description |
|----------------|-------------|
| 📝 **Inscription** | Création de compte avec validation |
| 🔐 **Authentification** | Connexion sécurisée (JWT) |
| 📅 **Prise de RDV** | Réservation de créneaux disponibles |
| 🔍 **Consultation créneaux** | Affichage calendrier en temps réel |
| ✏️ **Modification RDV** | Changement de date/heure |
| ❌ **Annulation RDV** | Annulation avec notification |
| 📊 **Historique** | Consultation de tous les RDV |
| 🔔 **Notifications** | Alertes temps réel (création, validation) |
| 📄 **Téléchargement reçus** | Génération PDF des rendez-vous |
| 👤 **Gestion profil** | Modification informations personnelles |

### 👨‍⚕️ Pour les Médecins
| Fonctionnalité | Description |
|----------------|-------------|
| 📆 **Calendrier** | Vue d'ensemble des rendez-vous |
| ✅ **Validation RDV** | Acceptation des demandes |
| ❌ **Refus RDV** | Refus avec notification patient |
| 📋 **Liste RDV** | Filtrage et tri des rendez-vous |
| 📥 **Export** | Téléchargement liste (XML/PDF) |
| 🚫 **Indisponibilités** | Définition congés/absences |
| 👤 **Gestion profil** | Modification spécialité, horaires |

### 👩‍💼 Pour les Secrétaires
| Fonctionnalité | Description |
|----------------|-------------|
| 📋 **Liste RDV** | Gestion complète des rendez-vous |
| ✅ **Confirmation** | Validation administrative |
| 📝 **Modification** | Changement date/heure/patient |
| 🕒 **Liste d'attente** | Gestion file d'attente |
| 🏖️ **Gestion congés** | Planning absences médecins |
| 👥 **Profils patients** | Consultation informations |
| 📊 **Propositions** | Suggestion créneaux alternatifs |

### 👤 Pour les Administrateurs
| Fonctionnalité | Description |
|----------------|-------------|
| 👥 **Gestion utilisateurs** | CRUD comptes (tous rôles) |
| 📊 **Statistiques** | Tableaux de bord analytiques |
| 🔧 **Administration** | Configuration système |
| 📈 **Visualisation données** | Graphiques et rapports |

---

## 👥 Rôles Utilisateurs

Le système implémente 4 rôles distincts avec des permissions granulaires :

### Hiérarchie des Rôles

```
┌─────────────────┐
│  ADMINISTRATEUR │ ← Accès complet
└────────┬────────┘
         │
    ┌────┴────┬────────────┐
    │         │            │
┌───▼───┐ ┌──▼──────┐ ┌───▼────┐
│MÉDECIN│ │SECRÉTAIRE│ │PATIENT │
└───────┘ └──────────┘ └────────┘
```

### Permissions

| Action | Admin | Médecin | Secrétaire | Patient |
|--------|-------|---------|------------|---------|
| Créer compte utilisateur | ✅ | ❌ | ❌ | ❌ |
| Voir tous les RDV | ✅ | ✅ | ✅ | ❌ |
| Valider/Refuser RDV | ✅ | ✅ | ❌ | ❌ |
| Confirmer RDV | ✅ | ✅ | ✅ | ❌ |
| Prendre RDV | ✅ | ❌ | ✅ | ✅ |
| Annuler son RDV | ✅ | ❌ | ❌ | ✅ |
| Gérer disponibilités | ✅ | ✅ | ❌ | ❌ |
| Voir statistiques | ✅ | ❌ | ❌ | ❌ |

---

## 🔔 Pattern Observer

L'application utilise le **pattern Observer** pour les notifications en temps réel.

### Architecture

```javascript
┌──────────────────────────────────────────────────┐
│              AppointmentSubject                   │
│  (Subject - gère liste d'observateurs)            │
│                                                    │
│  + attach(observer)                               │
│  + detach(observer)                               │
│  + notifyObservers(event)                         │
└───────────────┬──────────────────────────────────┘
                │
                │ notifie
                │
    ┌───────────┼───────────┬───────────────┐
    │           │           │               │
┌───▼───────┐ ┌▼─────────┐ ┌▼─────────┐  ┌▼────────┐
│  Patient  │ │ Médecin  │ │Secrétaire│  │  Admin  │
│ Observer  │ │ Observer │ │ Observer │  │Observer │
└───────────┘ └──────────┘ └──────────┘  └─────────┘
```

### Événements Notifiés

| Événement | Observateurs Notifiés |
|-----------|----------------------|
| **Création RDV** | Patient, Médecin, Secrétaire |
| **Validation RDV** | Patient |
| **Refus RDV** | Patient |
| **Modification RDV** | Patient, Médecin |
| **Annulation RDV** | Médecin, Secrétaire |
| **Ajout liste d'attente** | Patient, Secrétaire |

### Exemple d'Implémentation

```javascript
// Subject
class AppointmentSubject {
  constructor() {
    this.observers = [];
  }

  attach(observer) {
    this.observers.push(observer);
  }

  notifyObservers(event) {
    this.observers.forEach(observer => {
      observer.update(event);
    });
  }
}

// Observer
class NotificationObserver {
  update(event) {
    // Envoyer notification selon le type d'événement
    console.log(`Notification: ${event.type}`, event.data);
  }
}
```

---

## 🗄️ Gestion des Données XML

### Structure XML

**Utilisateurs** (`users.xml`) :
```xml
<?xml version="1.0" encoding="UTF-8"?>
<users>
  <user id="1">
    <nom>Dupont</nom>
    <prenom>Jean</prenom>
    <email>jean.dupont@email.com</email>
    <password>$2a$10$hash_bcrypt</password>
    <role>PATIENT</role>
    <genre>M</genre>
  </user>
</users>
```

**Rendez-vous** (`appointments.xml`) :
```xml
<?xml version="1.0" encoding="UTF-8"?>
<appointments>
  <appointment id="1">
    <date>2026-01-15</date>
    <heure>10:00</heure>
    <status>EN_ATTENTE</status>
    <patientId>1</patientId>
    <medecinId>2</medecinId>
  </appointment>
</appointments>
```

### Validation XSD

Chaque fichier XML est validé contre un schéma XSD :

```xml
<!-- appointment.xsd -->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="appointment">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="date" type="xs:date"/>
        <xs:element name="heure" type="xs:time"/>
        <xs:element name="status" type="statusType"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

### Transformations XSLT

Les transformations XSLT génèrent des rapports HTML/PDF :

```xml
<!-- appointmentReport.xslt -->
<xsl:stylesheet version="1.0" 
  xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:template match="/">
    <html>
      <body>
        <h1>Liste des Rendez-vous</h1>
        <table>
          <xsl:for-each select="appointments/appointment">
            <tr>
              <td><xsl:value-of select="date"/></td>
              <td><xsl:value-of select="heure"/></td>
            </tr>
          </xsl:for-each>
        </table>
      </body>
    </html>
  </xsl:template>
</xsl:stylesheet>
```

---

## 🌐 Internationalisation

L'application supporte **3 langues** avec support RTL pour l'arabe.

### Langues Disponibles

| Langue | Code | Direction | Drapeau |
|--------|------|-----------|---------|
| Français | `fr` | LTR | 🇫🇷 |
| Arabe | `ar` | **RTL** | 🇸🇦 |
| Anglais | `en` | LTR | 🇬🇧 |

### Fichiers de Traduction

**Français** (`public/locales/fr/common.json`) :
```json
{
  "nav": {
    "home": "Accueil",
    "appointments": "Rendez-vous",
    "profile": "Profil"
  },
  "actions": {
    "login": "Connexion",
    "register": "Inscription",
    "logout": "Déconnexion"
  }
}
```

**Arabe** (`public/locales/ar/common.json`) :
```json
{
  "nav": {
    "home": "الرئيسية",
    "appointments": "المواعيد",
    "profile": "الملف الشخصي"
  },
  "actions": {
    "login": "تسجيل الدخول",
    "register": "التسجيل",
    "logout": "تسجيل الخروج"
  }
}
```

### Changement de Langue

L'utilisateur peut changer de langue via le composant `LanguageSwitcher` dans la navbar.

---

## 📡 API Endpoints

### Authentication
```
POST   /api/auth/register      - Inscription
POST   /api/auth/login         - Connexion
POST   /api/auth/logout        - Déconnexion
GET    /api/auth/me            - Profil actuel
```

### Appointments
```
GET    /api/appointments       - Liste des RDV
GET    /api/appointments/:id   - Détail d'un RDV
POST   /api/appointments       - Créer un RDV
PUT    /api/appointments/:id   - Modifier un RDV
DELETE /api/appointments/:id   - Annuler un RDV
PUT    /api/appointments/:id/validate  - Valider (Médecin)
PUT    /api/appointments/:id/refuse    - Refuser (Médecin)
```

### Users
```
GET    /api/users              - Liste utilisateurs (Admin)
GET    /api/users/:id          - Détail utilisateur
PUT    /api/users/:id          - Modifier profil
DELETE /api/users/:id          - Supprimer (Admin)
```

### Statistics
```
GET    /api/statistics         - Statistiques (Admin)
```

> **📖 Documentation complète** : Consultez [backend/README.md](./backend/README.md)

---

## 🧪 Tests

### Backend
```bash
cd backend
npm test
```

### Frontend
```bash
cd frontend
npm run lint
```

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Merci de suivre ces étapes :

1. **Fork** le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une **Pull Request**

---

## 📝 Licence

Ce projet est sous licence **ISC**.

---

## 📞 Support

Pour toute question ou problème :
- 📧 Email : support@medical-app.com
- 🐛 Issues : [GitHub Issues](https://github.com/votre-username/medical-appointment-system/issues)
- 📖 Documentation : [Wiki](https://github.com/votre-username/medical-appointment-system/wiki)

---

## 🙏 Remerciements

Merci à tous les contributeurs et aux technologies open-source utilisées dans ce projet.

---

<div align="center">

**Fait avec ❤️ pour améliorer la gestion des rendez-vous médicaux**

[⬆ Retour en haut](#-système-de-gestion-de-rendez-vous-médicaux)

</div>
