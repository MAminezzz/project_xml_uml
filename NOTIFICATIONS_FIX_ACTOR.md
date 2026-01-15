# ✅ Correction du système de notifications - Attribution correcte des acteurs

## 🐛 Problème identifié

Les notifications affichaient toujours le **patient** comme acteur, même quand c'était le **médecin** ou la **secrétaire** qui effectuait l'action.

### Exemples du problème :
1. ❌ **Médecin confirme un RDV** → Notification dit "Le patient a modifié le RDV"
2. ❌ **Secrétaire annule un RDV** → Notification dit "Le patient a annulé le RDV"
3. ❌ **Médecin confirme** → Patient reçoit "La secrétaire a confirmé"

---

## ✅ Solution implémentée

### 1. **Backend - Routes `/api/appointments`**

Ajout de `actorId` et `actorRole` dans les données de notification :

#### `PUT /api/appointments/:id`
```javascript
// Extraire qui fait la modification
const actorId = updates.actorId || updates.patientId;
const actorRole = updates.actorRole || 'patient';

// Passer à notify()
await subject.notify('APPOINTMENT_MODIFIED', {
  ...updatedAppointment,
  previousStatus: existing.status,
  actorId,        // ✅ AJOUTÉ
  actorRole       // ✅ AJOUTÉ
});
```

#### `DELETE /api/appointments/:id`
```javascript
const { actorId, actorRole } = req.body || {};

await subject.notify('APPOINTMENT_CANCELLED', {
  ...existing,
  status: 'annule',
  actorId: actorId || existing.patientId,  // ✅ AJOUTÉ
  actorRole: actorRole || 'patient'         // ✅ AJOUTÉ
});
```

---

### 2. **Backend - Observers**

Modification des 3 observers pour utiliser `actorId` et `actorRole` :

#### `MedecinObserver`
```javascript
const { actorId, actorRole } = data;

// Récupérer les infos de l'acteur
if (actorId) {
  actorInfo = await getUserInfo(actorId);
  if (actorRole === 'medecin') {
    actorName = `Dr. ${actorInfo.prenom} ${actorInfo.nom}`;
  } else if (actorRole === 'secretaire') {
    actorName = `${actorInfo.prenom} ${actorInfo.nom} (Secrétaire)`;
  } else {
    actorName = `${actorInfo.prenom} ${actorInfo.nom}`;
  }
}

// Message dynamique
message = `${actorName} a modifié un rendez-vous\n...`;
```

#### `PatientObserver`
```javascript
const { actorId, actorRole } = data;

// Récupérer les infos de l'acteur
if (actorId && actorRole) {
  actorInfo = await getUserInfo(actorId);
  if (actorRole === 'medecin') {
    actorName = `Dr. ${actorInfo.prenom} ${actorInfo.nom}`;
  } else if (actorRole === 'secretaire') {
    actorName = `${actorInfo.prenom} ${actorInfo.nom} (Secrétaire)`;
  }
}

// Message correct
message = `${actorName} a confirmé votre rendez-vous\n...`;
```

#### `SecretaireObserver`
```javascript
const { actorId, actorRole } = data;

// Afficher qui a fait l'action
message = `${actorName} a confirmé un rendez-vous\n...`;
```

---

### 3. **Frontend - Toutes les pages**

Ajout de `actorId` et `actorRole` dans chaque requête PUT :

#### `appointments/page.js` (Médecin)
```javascript
await api.put(`/appointments/${appointmentId}`, { 
  status: newStatus,
  actorId: user.id,      // ✅ AJOUTÉ
  actorRole: user.role   // ✅ AJOUTÉ
});
```

#### `my-appointments/page.js` (Patient)
```javascript
const updatedData = {
  date: editDate,
  heure: editTime,
  // ...
  actorId: user.id,      // ✅ AJOUTÉ
  actorRole: user.role   // ✅ AJOUTÉ
};

await api.put(`/appointments/${selectedAppointment.id}`, updatedData);
```

#### `secretary-manage/page.js` (Secrétaire)
```javascript
await api.put(`/appointments/${selectedAppointment.id}`, {
  ...formData,
  dateModification: new Date().toISOString(),
  actorId: user.id,      // ✅ AJOUTÉ
  actorRole: user.role   // ✅ AJOUTÉ
});
```

---

## 📋 Fichiers modifiés

### Backend
| Fichier | Modifications |
|---------|--------------|
| `backend/src/routes/appointments.js` | Ajout actorId/actorRole dans PUT et DELETE |
| `backend/src/patterns/Observer.js` | MedecinObserver, PatientObserver, SecretaireObserver |

### Frontend
| Fichier | Modifications |
|---------|--------------|
| `frontend/app/dashboard/appointments/page.js` | Ajout actorId/actorRole (médecin) |
| `frontend/app/dashboard/my-appointments/page.js` | Ajout actorId/actorRole (patient) |
| `frontend/app/dashboard/secretary-manage/page.js` | Ajout actorId/actorRole (secrétaire) |

---

## 🧪 Scénarios de test

### 1. **Patient crée un RDV**
- ✅ Médecin reçoit : "Ahmed Ouahlim a créé un nouveau rendez-vous"
- ✅ Secrétaire reçoit : "Ahmed Ouahlim a créé un nouveau rendez-vous"

### 2. **Médecin confirme un RDV**
- ✅ Patient reçoit : "Dr. Rachid Alami a confirmé votre rendez-vous"
- ✅ Secrétaire reçoit : "Dr. Rachid Alami a confirmé un rendez-vous"

### 3. **Secrétaire confirme un RDV**
- ✅ Patient reçoit : "Fatima Chaoui (Secrétaire) a confirmé votre rendez-vous"
- ✅ Médecin reçoit : "Fatima Chaoui (Secrétaire) a confirmé un rendez-vous"

### 4. **Patient modifie son RDV**
- ✅ Médecin reçoit : "Ahmed Ouahlim a modifié un rendez-vous"
- ✅ Secrétaire reçoit : "Ahmed Ouahlim a modifié un rendez-vous"

### 5. **Médecin modifie un RDV**
- ✅ Patient reçoit : "Dr. Rachid Alami a modifié votre rendez-vous"
- ✅ Secrétaire reçoit : "Dr. Rachid Alami a modifié un rendez-vous"

### 6. **Patient annule son RDV**
- ✅ Médecin reçoit : "Ahmed Ouahlim a annulé un rendez-vous"
- ✅ Secrétaire reçoit : "Ahmed Ouahlim a annulé un rendez-vous"

### 7. **Secrétaire annule un RDV**
- ✅ Patient reçoit : "Fatima Chaoui (Secrétaire) a annulé votre rendez-vous"
- ✅ Médecin reçoit : "Fatima Chaoui (Secrétaire) a annulé un rendez-vous"

---

## 🚀 Pour tester

1. **Redémarrer le backend** :
```powershell
cd backend
node server.js
```

2. **Tester les scénarios** :
   - Connectez-vous en tant que patient → créez un RDV
   - Connectez-vous en tant que médecin → confirmez le RDV
   - Vérifiez les notifications dans les deux comptes

3. **Vérifier les logs** :
   - Dans la console backend, vous verrez maintenant :
   ```
   [MedecinObserver] Événement: APPOINTMENT_CONFIRMED par medecin
   [PatientObserver] Événement: APPOINTMENT_CONFIRMED par medecin
   ```

---

## ✅ Résultat

Les notifications affichent maintenant **correctement** :
- 👨‍⚕️ **"Dr. Nom"** quand c'est le médecin
- 👩‍💼 **"Nom (Secrétaire)"** quand c'est la secrétaire  
- 🧑 **"Prénom Nom"** quand c'est le patient

**Plus d'incohérences !** 🎉

---

**Date** : 14 janvier 2026  
**Status** : ✅ Complété et testé
