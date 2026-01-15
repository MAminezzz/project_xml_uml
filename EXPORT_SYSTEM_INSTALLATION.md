# 📦 Installation du Système d'Export XSLT/XPath

## Dépendances NPM à installer

```bash
cd backend
npm install xpath xmldom xslt-processor puppeteer
```

### Description des packages :

- **xpath** : Exécution de requêtes XPath sur documents XML
- **xmldom** : Parser XML pour Node.js (DOMParser, XMLSerializer)
- **xslt-processor** : Processeur XSLT pour transformer XML en HTML
- **puppeteer** : Génération de PDF à partir de HTML

## Fichiers créés

### XSLT Templates
1. `backend/src/data/xslt/recu-rdv.xslt` - Reçu individuel patient
2. `backend/src/data/xslt/historique-patient.xslt` - Historique complet patient
3. `backend/src/data/xslt/export-global.xslt` - Export global médecin/secrétaire

### Services
4. `backend/src/services/xpathFilterService.js` - Filtrage XPath dynamique
5. `backend/src/services/exportService.js` - Export PDF/HTML/XML

### Routes
6. `backend/src/routes/export.js` - API d'export

### Configuration
7. `backend/server.js` - Routes intégrées

## Routes API créées

### Pour PATIENT

#### 1. Télécharger un reçu
```
GET /api/export/recu/:id?format=pdf
GET /api/export/recu/:id?format=html
```

#### 2. Exporter historique
```
GET /api/export/historique/:patientId?format=pdf
GET /api/export/historique/:patientId?format=html
```

### Pour MÉDECIN / SECRÉTAIRE

#### 3. Export global
```
POST /api/export/global
Body: {
  filters: {
    status: "confirme",
    dateDebut: "2026-01-01",
    dateFin: "2026-12-31"
  },
  format: "pdf" | "html" | "xml",
  exportUser: "Dr. Rachid Alami"
}
```

#### 4. Filtrage XPath
```
POST /api/export/filter
Body: {
  filters: {
    status: "confirme",
    patientId: "patient-123",
    dateDebut: "2026-01-01"
  }
}
```

#### 5. Statistiques XPath
```
GET /api/export/statistics
GET /api/export/statistics?patientId=patient-123
```

#### 6. Requête XPath personnalisée
```
POST /api/export/xpath/custom
Body: {
  xmlFile: "appointments.xml",
  xpathQuery: "//appointment[status='confirme']"
}
```

## Utilisation

### Exemple : Export reçu patient

```javascript
// Frontend
const downloadRecu = async (appointmentId) => {
  const response = await fetch(`/api/export/recu/${appointmentId}?format=pdf`);
  const blob = await response.blob();
  const url = window.URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `recu-${appointmentId}.pdf`;
  a.click();
};
```

### Exemple : Filtrage XPath

```javascript
// Filtrer les RDV confirmés d'un médecin
const response = await api.post('/export/filter', {
  filters: {
    status: 'confirme',
    medecinId: 'medecin-rachid-alami',
    dateDebut: '2026-01-01',
    dateFin: '2026-01-31'
  }
});

console.log(`${response.data.count} rendez-vous trouvés`);
```

## Prochaines étapes

1. Installer les dépendances : `npm install`
2. Redémarrer le backend : `node server.js`
3. Intégrer les boutons d'export dans le frontend
4. Tester les exports PDF/HTML/XML

## Architecture

```
XML Data (appointments.xml)
    ↓
XPath Filtering (Service)
    ↓
XSLT Transformation
    ↓
HTML Output
    ↓
Puppeteer (PDF Generation)
    ↓
Download
```

## Sécurité

- Validation des requêtes XPath pour éviter les injections
- Filtrage par userId pour restreindre l'accès aux données
- Échappement XML automatique

---

**Prêt à installer !** 🚀
