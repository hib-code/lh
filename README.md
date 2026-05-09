<div align="center">

```
███╗   ██╗███████╗██╗  ██╗██╗   ██╗███████╗    ████████╗███████╗ ██████╗██╗  ██╗
████╗  ██║██╔════╝╚██╗██╔╝██║   ██║██╔════╝    ╚══██╔══╝██╔════╝██╔════╝██║  ██║
██╔██╗ ██║█████╗   ╚███╔╝ ██║   ██║███████╗       ██║   █████╗  ██║     ███████║
██║╚██╗██║██╔══╝   ██╔██╗ ██║   ██║╚════██║       ██║   ██╔══╝  ██║     ██╔══██║
██║ ╚████║███████╗██╔╝ ██╗╚██████╔╝███████║       ██║   ███████╗╚██████╗██║  ██║
╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝       ╚═╝   ╚══════╝ ╚═════╝╚═╝  ╚═╝
```

# 🛡️ NEXUSTECH — Site Web Corporate

**Cybersécurité · Applications Web & Desktop · Infrastructure Réseau IT**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Canvas API](https://img.shields.io/badge/Canvas_API-00F5FF?style=for-the-badge&logo=html5&logoColor=black)](#)
[![No Dependencies](https://img.shields.io/badge/Dependencies-ZERO-00FF88?style=for-the-badge)](#)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)
[![Made in Morocco](https://img.shields.io/badge/Made_in-Morocco_🇲🇦-cc0001?style=for-the-badge)](#)

---

> *Site vitrine corporate ultra-moderne à thème cyberpunk/tech pour une entreprise spécialisée en cybersécurité, développement d'applications et infrastructure IT. Entièrement en HTML/CSS/JS vanilla — zéro framework, zéro dépendance.*

</div>

---

## 📸 Aperçu

<div align="center">

| Hero Section | Projets | Avis Clients |
|:---:|:---:|:---:|
| Particules animées + 3D SVG | Grille filtrée par catégorie | Système d'avis interactif |

</div>

---

## ✨ Fonctionnalités

### 🎨 Design & Effets Visuels
- **Curseur personnalisé** avec anneau de suivi fluide (lag effect)
- **Background Canvas** — réseau de particules connectées animées en temps réel + grille cyberpunk
- **Effet scanlines** + grain noise pour l'ambiance tech
- **SVG 3D perspectif** animé dans le hero (grid + hexagones orbitaux)
- **Effet Glitch** aléatoire sur le logo
- **Animations au scroll** — fade-up staggered avec `IntersectionObserver`
- **Compteurs animés** sur les statistiques hero (0 → valeur cible)
- **Typo distinctive** — Orbitron (sci-fi) + Syne (corps de texte)
- **Palette cohérente** — Cyan `#00F5FF`, Black `#020408`, Gold `#FFD700`, Green `#00FF88`

### 📐 Sections du Site

| # | Section | Description |
|---|---------|-------------|
| 1 | **Hero** | Titre animé, stats compteurs, SVG 3D perspectif, CTA doubles |
| 2 | **Services** | 6 cartes services avec icônes SVG, hover effects, numérotation |
| 3 | **Cybersécurité** | Visuel anneaux orbitaux + indicateurs de menaces temps réel |
| 4 | **Projets Réalisés** | 5 projets, grille asymétrique, filtre par catégorie |
| 5 | **Processus** | 4 étapes avec ligne de connexion animée |
| 6 | **Clients** | Marquee défilant infini |
| 7 | **Avis Clients** | 6 témoignages + système d'ajout d'avis interactif |
| 8 | **Contact** | Formulaire complet avec sélecteur de service |

### 🔧 Interactivité
- **Filtre projets** — filtrage instantané par catégorie (Cyber / Web / Desktop / Réseau)
- **Modal d'avis** — formulaire avec sélecteur d'étoiles, validation, ajout dynamique en DOM
- **Compteur d'avis** mis à jour automatiquement après soumission
- **Formulaire contact** avec feedback visuel sur soumission
- Smooth scroll navigation

---

## 🗂️ Structure du Projet

```
nexustech-website/
│
├── index.html          # Fichier unique — tout le site (HTML + CSS + JS)
├── README.md           # Documentation du projet
└── LICENSE             # Licence MIT
```

> **Architecture monofichier** — tout est intégré dans `index.html` : styles, scripts, markup. Idéal pour le déploiement statique sans build step.

---

## 🚀 Démarrage Rapide

### Option 1 — Ouvrir directement

```bash
# Cloner le dépôt
git clone https://github.com/votre-username/nexustech-website.git

# Naviguer dans le dossier
cd nexustech-website

# Ouvrir dans le navigateur
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

### Option 2 — Serveur local (recommandé)

```bash
# Avec Python 3
python3 -m http.server 8000

# Avec Node.js (npx)
npx serve .

# Avec VS Code
# → Installer l'extension "Live Server" → clic droit sur index.html → "Open with Live Server"
```

Puis ouvrir [http://localhost:8000](http://localhost:8000) dans votre navigateur.

### Option 3 — Déploiement immédiat

```bash
# Vercel (recommandé)
npx vercel --prod

# Netlify
npx netlify deploy --prod --dir .

# GitHub Pages
# → Settings → Pages → Source: main branch → /root
```

---

## 🎨 Personnalisation

### Changer le nom de l'entreprise

Rechercher/remplacer dans `index.html` :

```
NEXUSTECH  →  VOTRE_NOM
```

### Modifier les couleurs

Toutes les couleurs sont dans les variables CSS au début du fichier :

```css
:root {
  --black:  #020408;   /* Fond principal */
  --deep:   #040c14;   /* Fond cartes */
  --cyan:   #00f5ff;   /* Couleur accent principale */
  --green:  #00ff88;   /* Succès / éléments actifs */
  --red:    #ff2244;   /* Alertes / danger */
  --gold:   #ffd700;   /* Étoiles / highlight */
  --white:  #e8f4ff;   /* Texte principal */
}
```

### Modifier les projets

Chaque carte projet suit ce pattern dans le HTML :

```html
<div class="projet-card" data-cat="[cyber|web|desktop|reseau]">
  <div class="projet-visual">
    <div class="projet-bg proj-bg-[1-5]"></div>
    <!-- SVG illustratif -->
  </div>
  <div class="projet-info">
    <h3>Titre du Projet</h3>
    <p>Description courte...</p>
    <div class="projet-meta">
      <div class="projet-tech">
        <span class="tech-badge">Technologie</span>
      </div>
    </div>
  </div>
</div>
```

### Ajouter une catégorie de filtre

```html
<!-- Dans .projets-filter -->
<button class="filter-btn" data-filter="ma-categorie">Ma Catégorie</button>

<!-- Sur la carte -->
<div class="projet-card" data-cat="ma-categorie">...</div>
```

### Modifier les informations de contact

```html
<!-- Téléphone -->
<span>+212 5XX-XXXXXX</span>

<!-- Email -->
<span>contact@votreentreprise.ma</span>

<!-- Ville -->
<span>Rabat, Maroc</span>
```

---

## 🧩 Composants Techniques

### Système de particules (Canvas)

```javascript
// ~80 particules générées aléatoirement
// Connexions tracées si distance < 120px
// Grille de fond en CSS variable opacity
const PARTICLE_COUNT = 80;
```

### IntersectionObserver — Scroll Reveal

```javascript
// Chaque élément observable démarre à opacity:0, translateY(30px)
// Au passage dans le viewport → transition vers état final
// Stagger delay calculé par index pour effet cascade
observer.observe(element);
```

### Système d'avis dynamique

```javascript
// Validation : nom + note (étoiles) + texte requis
// Création DOM de la carte avis avec les données saisies
// Insertion en tête de grille + animation CSS keyframe
// Mise à jour du compteur d'avis affiché
document.getElementById('avisGrid').prepend(card);
```

---

## 🌐 Compatibilité Navigateurs

| Navigateur | Support |
|-----------|---------|
| Chrome 90+ | ✅ Complet |
| Firefox 88+ | ✅ Complet |
| Safari 14+ | ✅ Complet |
| Edge 90+ | ✅ Complet |
| Opera 76+ | ✅ Complet |
| IE 11 | ❌ Non supporté |

> **Note :** Le curseur personnalisé (`cursor: none`) ne s'affiche que sur desktop. Sur mobile, le curseur natif est restauré automatiquement.

---

## 📦 Polices Utilisées

| Police | Usage | Source |
|--------|-------|--------|
| **Orbitron** | Titres, navigation, éléments UI | Google Fonts |
| **Syne** | Corps de texte, descriptions | Google Fonts |

Chargées via CDN Google Fonts :
```html
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Syne:wght@300;400;600;800&display=swap" rel="stylesheet">
```

Pour un usage **hors-ligne**, télécharger et auto-héberger via [fontsource](https://fontsource.org).

---

## ⚡ Performance

- **Zéro dépendance** externe (hors Google Fonts)
- **Fichier unique** — 1 seule requête HTTP
- **Canvas optimisé** — `requestAnimationFrame` natif
- **CSS animations** — GPU-accelerated (`transform`, `opacity`)
- **IntersectionObserver** — pas de scroll listener

---

## 📋 Roadmap

- [ ] Mode clair / sombre toggle
- [ ] Version multilingue (FR / EN / AR)
- [ ] Intégration backend pour les avis (Node.js / Firebase)
- [ ] Formulaire contact fonctionnel (EmailJS / Formspree)
- [ ] Blog / Articles cybersécurité
- [ ] Page détail projet (modal ou page dédiée)
- [ ] Animation loading screen au démarrage
- [ ] PWA (Progressive Web App) support

---

## 🤝 Contribution

Les contributions sont les bienvenues !

```bash
# 1. Fork le projet
# 2. Créer une branche feature
git checkout -b feature/ma-super-feature

# 3. Commiter les changements
git commit -m "feat: ajouter ma super feature"

# 4. Pousser la branche
git push origin feature/ma-super-feature

# 5. Ouvrir une Pull Request
```

### Conventions de commit

```
feat:     Nouvelle fonctionnalité
fix:      Correction de bug
style:    Changements CSS/visuels
refactor: Refactoring sans changement fonctionnel
docs:     Documentation uniquement
```

---

## 📄 Licence

```
MIT License

Copyright (c) 2025 NEXUSTECH

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software...
```

Voir le fichier [LICENSE](LICENSE) pour le texte complet.

---

## 👨‍💻 Auteur

<div align="center">

**NEXUSTECH**

*Cybersécurité · Applications Web & Desktop · Infrastructure Réseau*

[![Email](https://img.shields.io/badge/Email-contact@nexustech.ma-00F5FF?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@nexustech.ma)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-NexusTech-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](#)
[![Website](https://img.shields.io/badge/Website-nexustech.ma-00FF88?style=for-the-badge&logo=google-chrome&logoColor=black)](#)

---

*Fait avec* ❤️ *au Maroc 🇲🇦*

</div>
