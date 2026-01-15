# Structure Complète du Projet

## 📂 Arborescence Détaillée

```
medical/
│
├── backend/                                # Backend Node.js + Express
│   ├── src/
│   │   ├── controllers/                    # Contrôleurs API
│   │   │   ├── authController.js           # Gestion authentification
│   │   │   ├── appointmentController.js    # CRUD rendez-vous
│   │   │   ├── userController.js           # Gestion utilisateurs
│   │   │   ├── statisticsController.js     # Statistiques (Admin)
│   │   │   └── .gitkeep
│   │   │
│   │   ├── models/                         # Modèles de données
│   │   │   ├── User.js                     # Modèle utilisateur
│   │   │   ├── Appointment.js              # Modèle rendez-vous
│   │   │   ├── Notification.js             # Modèle notification
│   │   │   └── .gitkeep
│   │   │
│   │   ├── routes/                         # Routes API
│   │   │   ├── auth.js                     # Routes authentification
│   │   │   ├── appointments.js             # Routes rendez-vous
│   │   │   ├── users.js                    # Routes utilisateurs
│   │   │   ├── statistics.js               # Routes statistiques
│   │   │   └── .gitkeep
│   │   │
│   │   ├── services/                       # Services métier
│   │   │   ├── xmlService.js               # Manipulation XML
│   │   │   ├── xsdValidator.js             # Validation XSD
│   │   │   ├── xsltTransformer.js          # Transformations XSLT
│   │   │   ├── authService.js              # Logique authentification
│   │   │   ├── appointmentService.js       # Logique rendez-vous
│   │   │   ├── notificationService.js      # Logique notifications
│   │   │   └── .gitkeep
│   │   │
│   │   ├── middleware/                     # Middlewares Express
│   │   │   ├── auth.js                     # Vérification JWT
│   │   │   ├── roleCheck.js                # Vérification rôles
│   │   │   ├── validation.js               # Validation données
│   │   │   ├── errorHandler.js             # Gestion erreurs
│   │   │   └── .gitkeep
│   │   │
│   │   ├── config/                         # Configuration
│   │   │   ├── database.js                 # Config XML database
│   │   │   ├── jwt.js                      # Config JWT
│   │   │   ├── cors.js                     # Config CORS
│   │   │   └── .gitkeep
│   │   │
│   │   ├── utils/                          # Utilitaires
│   │   │   ├── xmlParser.js                # Parser XML
│   │   │   ├── dateHelper.js               # Helper dates
│   │   │   ├── pdfGenerator.js             # Génération PDF
│   │   │   ├── validator.js                # Validateurs
│   │   │   └── .gitkeep
│   │   │
│   │   ├── observers/                      # Pattern Observer
│   │   │   ├── Subject.js                  # Interface Subject
│   │   │   ├── Observer.js                 # Interface Observer
│   │   │   ├── AppointmentSubject.js       # Subject pour rendez-vous
│   │   │   ├── NotificationObserver.js     # Observer notifications
│   │   │   ├── MedecinObserver.js          # Observer pour médecin
│   │   │   ├── PatientObserver.js          # Observer pour patient
│   │   │   └── .gitkeep
│   │   │
│   │   ├── data/                           # Données XML
│   │   │   ├── xml/                        # Fichiers de données
│   │   │   │   ├── users.xml               # Données utilisateurs
│   │   │   │   ├── appointments.xml        # Données rendez-vous
│   │   │   │   ├── notifications.xml       # Données notifications
│   │   │   │   ├── availability.xml        # Disponibilités médecins
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   ├── xsd/                        # Schémas de validation
│   │   │   │   ├── user.xsd                # Schéma utilisateur
│   │   │   │   ├── appointment.xsd         # Schéma rendez-vous
│   │   │   │   ├── notification.xsd        # Schéma notification
│   │   │   │   ├── availability.xsd        # Schéma disponibilité
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   └── xslt/                       # Transformations XSLT
│   │   │       ├── userList.xslt           # Liste utilisateurs
│   │   │       ├── appointmentReport.xslt  # Rapport rendez-vous
│   │   │       ├── statistics.xslt         # Statistiques
│   │   │       ├── calendar.xslt           # Vue calendrier
│   │   │       └── .gitkeep
│   │   │
│   │   └── server.js                       # Point d'entrée
│   │
│   ├── tests/                              # Tests
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── models/
│   │   └── .gitkeep
│   │
│   ├── .env.example                        # Exemple variables env
│   ├── .gitignore                          # Git ignore
│   ├── package.json                        # Dépendances
│   └── README.md                           # Documentation
│
│
├── frontend/                               # Frontend Next.js 14
│   ├── src/
│   │   ├── app/                            # App Router
│   │   │   ├── layout.tsx                  # Layout racine
│   │   │   ├── page.tsx                    # Page d'accueil
│   │   │   ├── globals.css                 # Styles globaux
│   │   │   │
│   │   │   ├── (auth)/                     # Groupe auth
│   │   │   │   ├── login/
│   │   │   │   │   └── page.tsx            # Page login
│   │   │   │   └── register/
│   │   │   │       └── page.tsx            # Page inscription
│   │   │   │
│   │   │   ├── admin/                      # Dashboard Admin
│   │   │   │   ├── layout.tsx
│   │   │   │   ├── page.tsx                # Dashboard
│   │   │   │   ├── users/                  # Gestion utilisateurs
│   │   │   │   └── statistics/             # Statistiques
│   │   │   │
│   │   │   ├── medecin/                    # Dashboard Médecin
│   │   │   │   ├── layout.tsx
│   │   │   │   ├── page.tsx                # Dashboard
│   │   │   │   ├── calendar/               # Calendrier
│   │   │   │   ├── appointments/           # Rendez-vous
│   │   │   │   └── availability/           # Disponibilités
│   │   │   │
│   │   │   ├── secretaire/                 # Dashboard Secrétaire
│   │   │   │   ├── layout.tsx
│   │   │   │   ├── page.tsx                # Dashboard
│   │   │   │   ├── appointments/           # Gestion RDV
│   │   │   │   ├── waiting-list/           # Liste d'attente
│   │   │   │   └── leaves/                 # Congés
│   │   │   │
│   │   │   ├── patient/                    # Dashboard Patient
│   │   │   │   ├── layout.tsx
│   │   │   │   ├── page.tsx                # Dashboard
│   │   │   │   ├── book/                   # Prendre RDV
│   │   │   │   ├── appointments/           # Mes RDV
│   │   │   │   ├── profile/                # Mon profil
│   │   │   │   └── notifications/          # Notifications
│   │   │   │
│   │   │   └── .gitkeep
│   │   │
│   │   ├── components/                     # Composants React
│   │   │   ├── common/                     # Composants partagés
│   │   │   │   ├── Navbar.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Modal.tsx
│   │   │   │   ├── Card.tsx
│   │   │   │   ├── Input.tsx
│   │   │   │   ├── Select.tsx
│   │   │   │   ├── Table.tsx
│   │   │   │   ├── Pagination.tsx
│   │   │   │   ├── Loading.tsx
│   │   │   │   ├── Toast.tsx
│   │   │   │   ├── LanguageSwitcher.tsx
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   ├── admin/                      # Composants Admin
│   │   │   │   ├── UserManagement.tsx
│   │   │   │   ├── UserTable.tsx
│   │   │   │   ├── Statistics.tsx
│   │   │   │   ├── Dashboard.tsx
│   │   │   │   ├── Charts.tsx
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   ├── medecin/                    # Composants Médecin
│   │   │   │   ├── Calendar.tsx
│   │   │   │   ├── AppointmentList.tsx
│   │   │   │   ├── AppointmentCard.tsx
│   │   │   │   ├── ValidateAppointment.tsx
│   │   │   │   ├── RefuseAppointment.tsx
│   │   │   │   ├── Availability.tsx
│   │   │   │   ├── TimeSlotPicker.tsx
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   ├── secretaire/                 # Composants Secrétaire
│   │   │   │   ├── AppointmentManager.tsx
│   │   │   │   ├── WaitingList.tsx
│   │   │   │   ├── ConfirmAppointment.tsx
│   │   │   │   ├── LeaveManagement.tsx
│   │   │   │   ├── PatientProfile.tsx
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   └── patient/                    # Composants Patient
│   │   │       ├── BookAppointment.tsx
│   │   │       ├── AppointmentHistory.tsx
│   │   │       ├── AppointmentDetails.tsx
│   │   │       ├── ModifyAppointment.tsx
│   │   │       ├── CancelAppointment.tsx
│   │   │       ├── Notifications.tsx
│   │   │       ├── ProfileForm.tsx
│   │   │       └── .gitkeep
│   │   │
│   │   ├── lib/                            # Bibliothèques
│   │   │   ├── api.ts                      # Client API
│   │   │   ├── axios.ts                    # Config Axios
│   │   │   ├── utils.ts                    # Utilitaires
│   │   │   ├── constants.ts                # Constantes
│   │   │   └── .gitkeep
│   │   │
│   │   ├── hooks/                          # Hooks personnalisés
│   │   │   ├── useAuth.ts                  # Hook auth
│   │   │   ├── useAppointments.ts          # Hook RDV
│   │   │   ├── useNotifications.ts         # Hook notifications
│   │   │   ├── useLocale.ts                # Hook langue
│   │   │   ├── useUsers.ts                 # Hook utilisateurs
│   │   │   └── .gitkeep
│   │   │
│   │   ├── contexts/                       # Contexts React
│   │   │   ├── AuthContext.tsx             # Context auth
│   │   │   ├── NotificationContext.tsx     # Context notifications
│   │   │   ├── LocaleContext.tsx           # Context langue
│   │   │   └── .gitkeep
│   │   │
│   │   ├── types/                          # Types TypeScript
│   │   │   ├── user.ts                     # Types utilisateur
│   │   │   ├── appointment.ts              # Types RDV
│   │   │   ├── notification.ts             # Types notification
│   │   │   ├── api.ts                      # Types API
│   │   │   └── .gitkeep
│   │   │
│   │   └── styles/                         # Styles
│   │       ├── globals.css                 # Styles globaux
│   │       └── .gitkeep
│   │
│   ├── public/                             # Fichiers publics
│   │   ├── locales/                        # Traductions i18n
│   │   │   ├── fr/                         # Français
│   │   │   │   ├── common.json
│   │   │   │   ├── auth.json
│   │   │   │   ├── appointments.json
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   ├── ar/                         # Arabe
│   │   │   │   ├── common.json
│   │   │   │   ├── auth.json
│   │   │   │   ├── appointments.json
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   └── en/                         # Anglais
│   │   │       ├── common.json
│   │   │       ├── auth.json
│   │   │       ├── appointments.json
│   │   │       └── .gitkeep
│   │   │
│   │   └── images/                         # Images
│   │       ├── logo.png
│   │       └── favicon.ico
│   │
│   ├── .env.local.example                  # Exemple variables env
│   ├── .gitignore                          # Git ignore
│   ├── next.config.js                      # Config Next.js
│   ├── tailwind.config.js                  # Config Tailwind
│   ├── postcss.config.js                   # Config PostCSS
│   ├── tsconfig.json                       # Config TypeScript
│   ├── package.json                        # Dépendances
│   └── README.md                           # Documentation
│
├── README.md                               # Documentation principale
└── STRUCTURE.md                            # Ce fichier

```

## 📊 Schémas UML Fournis

Les schémas UML fournis dans le projet incluent :

1. **Diagrammes de Cas d'Usage** - 3 acteurs principaux (Médecin, Secrétaire, Patient, Administrateur, Visiteur)
2. **Diagramme de Packages** - Organisation des classes par rôle
3. **Diagramme d'Activité** - Flux de prise de rendez-vous
4. **Diagramme de Séquence** - Interactions système pour les rendez-vous

## 🎯 Pattern Observer Implémenté

### Backend
- `observers/Subject.js` - Interface Subject
- `observers/Observer.js` - Interface Observer
- `observers/AppointmentSubject.js` - Gère les événements de RDV
- `observers/NotificationObserver.js` - Écoute et envoie notifications

### Fonctionnement
1. Un rendez-vous est créé/modifié/annulé
2. `AppointmentSubject` notifie tous ses observers
3. Les observers (médecin, patient, secrétaire) reçoivent la notification
4. Chaque observer traite la notification selon son rôle

## 🗄️ Gestion des Données XML

### Structure des fichiers
- `data/xml/` - Fichiers de données XML
- `data/xsd/` - Schémas de validation XSD
- `data/xslt/` - Transformations pour rapports et vues

### Services
- `xmlService.js` - CRUD sur fichiers XML
- `xsdValidator.js` - Validation des données contre schéma
- `xsltTransformer.js` - Transformation XML vers HTML/PDF

## 🌐 Système Multi-langue

### Langues supportées
- 🇫🇷 Français (fr) - Par défaut
- 🇸🇦 Arabe (ar) - Avec support RTL
- 🇬🇧 Anglais (en)

### Organisation
- Fichiers JSON par namespace (common, auth, appointments)
- Hook `useLocale()` pour changer de langue
- Composant `LanguageSwitcher` dans la navbar
- Direction RTL automatique pour l'arabe

## 🔐 Système d'Authentification

### Rôles
- `ADMIN` - Accès complet
- `MEDECIN` - Gestion calendrier et validation
- `SECRETAIRE` - Gestion administrative
- `PATIENT` - Prise et suivi de RDV

### Sécurité
- JWT pour l'authentification
- Middleware de vérification des rôles
- Hachage bcrypt des mots de passe
- Protection CORS

## 📱 Interface Utilisateur

### Design System
- **Composants** : Réutilisables et atomiques
- **Styles** : Tailwind CSS avec thème médical
- **Responsive** : Mobile-first approach
- **Accessibilité** : ARIA labels et navigation clavier

### Dashboards par Rôle
Chaque rôle a son interface dédiée avec ses fonctionnalités spécifiques.

## 🚀 Prochaines Étapes

1. ✅ Structure des dossiers créée
2. ⏳ Implémentation backend (API, services, XML)
3. ⏳ Implémentation frontend (composants, pages)
4. ⏳ Intégration i18n
5. ⏳ Tests et validation
6. ⏳ Déploiement
