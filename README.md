# DealSport AI - PWA

## 🚀 Installation rapide sur ton téléphone Android

### Option 1 : Vercel (Recommandé)
1. Va sur [vercel.com](https://vercel.com) depuis ton téléphone ou ordinateur
2. Crée un compte gratuit (GitHub, Google, ou email)
3. Clique sur "Add New Project" → "Import Git Repository"
4. OU utilise le CLI Vercel (si tu as un ordinateur accessible)

### Option 2 : Netlify Drop (Ultra simple, pas de compte requis)
1. Va sur [netlify.com](https://netlify.com) depuis ton téléphone
2. Scrolle jusqu'à "Drag and drop your site folder here"
3. Depuis un ordinateur : glisse le dossier `dealsport-ai`
4. OU depuis téléphone : utilise l'app Netlify pour uploader le ZIP

### Option 3 : GitHub Pages (Gratuit)
1. Crée un repo GitHub
2. Uploade les fichiers
3. Active GitHub Pages dans Settings

## 📱 Ajouter à l'écran d'accueil Android

1. **Ouvre l'URL** de l'app dans Chrome Android
2. **Tap le menu** (3 points en haut à droite)
3. **Sélectionne** "Ajouter à l'écran d'accueil"
4. **Confirme** → L'icône apparaît comme une vraie app !

Alternative : Chrome affichera aussi une bannière "Installer DealSport AI" automatiquement.

## 🛠 Développement local (si tu changes d'avis)

```bash
# 1. Extraire le ZIP
cd dealsport-ai

# 2. Installer les dépendances
npm install

# 3. Lancer en mode développement
npm start

# 4. Build pour production
npm run build
```

## 📋 Fonctionnalités

- ✅ Design mobile natif sombre
- ✅ Calculateur marge / ROI
- ✅ Estimateur prix revente Vinted
- ✅ Dashboard profits avec graphiques
- ✅ Alertes promotions
- ✅ Filtres et recherche de deals
- ✅ Mode hors ligne (Service Worker)
- ✅ Installation PWA (écran d'accueil)

## ⚠️ Limites MVP

- Données de démonstration (mock data)
- Pas de scraping réel (contre les CGU des sites)
- Pas de paiement intégré
- Notifications push simulées

Pour passer en production réelle, il faudrait :
- API officielles des retailers (souvent payantes)
- Backend pour stocker les données utilisateur
- Compte développeur pour notifications push
