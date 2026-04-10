# Portfolio - RAVOLATSARA Onitriniaina Anjelycia

## 👋 À propos

Bienvenue sur le portfolio professionnel de **RAVOLATSARA Onitriniaina Anjelycia Tranombiby**, Ingénieure en Intelligence Artificielle et Internet des Objets (IoT) basée à Madagascar.

### 🎯 Spécialités
- **Intelligence Artificielle & Machine Learning**
- **Architecture IoT & Systèmes Embarqués**
- **Cybersécurité & Sécurité des Données**
- **Cloud Computing & Infrastructure**
- **Gestion de Projet & Pilotage d'Équipes**

---

## 📂 Structure du Projet

```
portfolio/
├── index.html              # Page principale du portfolio
├── styles/
│   └── style.css          # Feuille de style principale
├── scripts/
│   └── script.js          # Fichier JavaScript pour interactions
├── README.md              # Ce fichier
└── .gitignore             # Fichiers à ignorer pour Git
```

---

## 🚀 Démarrage Rapide

### Déroulement Local
1. Clonez ou téléchargez ce repository
2. Ouvrez le fichier `index.html` dans votre navigateur
3. Le portfolio s'affichera dans toute sa splendeur !

### Avec un Serveur Local
Si vous souhaitez servir le portfolio localement :

**Python 3:**
```bash
python -m http.server 8000
```

**Python 2:**
```bash
python -m SimpleHTTPServer 8000
```

**Node.js (http-server):**
```bash
npx http-server -p 8000
```

Puis ouvrez `http://localhost:8000` dans votre navigateur.

---

## 📋 Sections du Portfolio

### 1️⃣ **Navigation**
- Menu de navigation fluide et responsive
- Liens ancrés vers les différentes sections

### 2️⃣ **Accueil (Hero Section)**
- Présentation personnelle avec appel à l'action
- Design moderne avec dégradé attractif

### 3️⃣ **À Propos**
- Biographie professionnelle
- Coordonnées de contact
- Niveaux de langues avec barres visuelles

### 4️⃣ **Compétences Techniques**
- **6 domaines d'expertise:**
  - Intelligence Artificielle
  - Internet des Objets (IoT)
  - Développement
  - Bases de Données
  - Cloud & Infrastructure
  - Sécurité & Réseaux
- **Compétences transversales** (Agile, Leadership, etc.)

### 5️⃣ **Projets Techniques**
- Système de Détection d'Intrusion (ESP32 + IA)
- Surveillance Température & Humidité (Arduino/Raspberry)
- Feu Tricolore Intelligent
- Contrôleur de Domaine

### 6️⃣ **Expériences Professionnelles**
- Timeline interactive des expériences
- Détails des missions et compétences
- Chronologie 2022-2025

### 7️⃣ **Formation**
- Master 2 en IA et Objets Connectés (ENI)
- Master 1 en Commerce International
- Licence en Informatique (ISMT)
- Baccalauréat Scientifique

### 8️⃣ **Contact**
- Formulaire de contact fonctionnel
- Liens de contact directs (email, téléphone)
- Localisation

### 9️⃣ **Pied de Page**
- Informations générales
- Liens rapides
- Liens vers les réseaux sociaux

---

## 🎨 Caractéristiques de Design

### 🌈 Thème Moderne
- **Palette de couleurs**: Bleu primaire (#0066cc), Cyan accent (#00d4ff)
- **Typographie**: Segoe UI, clean et lisible
- **Contraste**: Blanc et gris clair pour meilleure lisibilité

### 📱 Responsive Design
- **Desktop**: Affichage complet sur large écran
- **Tablette**: Adaptation optimale (768px)
- **Mobile**: Version entièrement responsive (480px et moins)

### ✨ Interactions
- Animations au scroll
- Transitions fluides
- Bouton scroll-to-top
- Effets de hover sur les cartes
- Formulaire de contact interactif

---

## 💻 Technologies Utilisées

### Frontend
- **HTML5** - Structure sémantique
- **CSS3** - Styles modernes avec Flexbox et Grid
- **JavaScript (Vanilla)** - Interactions sans dépendances

### Design & UX
- **Font Awesome** - Icônes vectorielles
- **CSS Grid & Flexbox** - Layouts modernes
- **Animations CSS** - Transitions fluides

---

## 📝 Customisation

### Modifier les Informations de Contact
Éditez le fichier `index.html` et recherchez :
```html
<!-- Section About -->
<a href="mailto:ravolatsaraanjelycia@gmail.com">ravolatsaraanjelycia@gmail.com</a>
<a href="tel:+261330862769">033 08 62 769</a>
```

### Changer les Couleurs
Modifiez les variables CSS au début de `styles/style.css`:
```css
:root {
    --primary-color: #0066cc;       /* Changez cette couleur */
    --accent-color: #00d4ff;        /* Et celle-ci */
    /* ... autres variables */
}
```

### Ajouter des Projets
Dupliquez un élément `.project-card` dans la section projets et modifiez le contenu.

### Ajouter des Expériences
Dupliquez un élément `.timeline-item` et adaptez les informations.

---

## 🌐 Déploiement

### Option 1: GitHub Pages
1. Créez un repository GitHub
2. Poussez tous les fichiers
3. Allez dans Settings → Pages
4. Sélectionnez `main` comme source
5. Votre portfolio sera accessible à `https://[username].github.io/[repo-name]`

### Option 2: Netlify
1. Connectez votre repository GitHub
2. Déployez automatiquement à chaque push
3. Site disponible sur le domaine Netlify

### Option 3: Vercel
1. Importez le repository
2. Vercel génère un domaine automatiquement
3. Domaine personnel disponible contre paiement

### Option 4: Hébergement personnalisé
- Uploadez les fichiers via FTP/SFTP
- Servez depuis un serveur web (Apache, Nginx)

---

## 🔒 Sécurité

### Bonnes Pratiques
- ✅ Aucune donnée personnelle sensible stockée côté client
- ✅ Formulaire sans traitement backend (simulation)
- ✅ Scripts validés et sans dépendances externes dangereuses
- ✅ Responsive et AA WCAG compliant

---

## 📊 Performances

### Optimisations Intégrées
- ✅ CSS minifié
- ✅ JavaScript optimisé (Vanilla JS, pas de bibliothèques)
- ✅ Images vectorielles (Font Awesome)
- ✅ LCP prédictif, CLS minimal, FID optimal

---

## 🐛 Débogage

### Vérifier la Console Chrome
Ouvrez DevTools (F12) → Console pour voir les logs de démarrage

### Vérifications Communes
- ✅ Font Awesome charge correctement via CDN
- ✅ Tous les fichiers CSS/JS sont accessibles
- ✅ Pas d'erreurs 404 en console
- ✅ Formulaire envoie des messages de confirmation

---

## 📧 Support & Contact

- **Email:** ravolatsaraanjelycia@gmail.com
- **Téléphone:** +261 33 08 62 769
- **Localisation:** Madagascar

---

## 📄 Licence

Ce portfolio est créé à titre de présentation professionnelle.

---

## 🙏 Remerciements

Merci d'avoir visité le portfolio ! N'hésitez pas à me contacter pour discuter des opportunités de collaboration.

---

**Mise à jour:** Avril 2026  
**Version:** 1.0.0  
**Status:** ✅ Production Ready

