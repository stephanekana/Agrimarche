# 🌿 AgriMarché

**Plateforme de mise en relation agriculteurs & acheteurs publics**

> Circuit court pour la restauration collective — hôpitaux, écoles, mairies, cantines.

---

## 📁 Structure du projet

```
agrimarche/
├── index.html              ← Page d'accueil
├── css/
│   └── style.css           ← Feuille de styles complète
├── js/
│   └── main.js             ← Logique JavaScript
└── pages/
    ├── produits.html        ← Catalogue produits filtrable
    ├── agriculteurs.html    ← Annuaire des producteurs
    ├── publier.html         ← Formulaire de publication d'offre
    ├── messages.html        ← Messagerie interne
    ├── connexion.html       ← Page de connexion
    └── inscription.html     ← Page d'inscription (agriculteur / acheteur)
```

## 🚀 Démarrage rapide

### Option 1 — Ouvrir directement
Double-cliquez sur `index.html` dans votre explorateur de fichiers.

### Option 2 — Serveur local (recommandé)
```bash
# Avec Python 3
cd agrimarche
python -m http.server 8080
# → ouvrir http://localhost:8080

# Avec Node.js (npx)
npx serve .
```

### Option 3 — GitHub Pages
1. Créez un dépôt GitHub (ex: `agrimarche`)
2. Poussez tous les fichiers :
   ```bash
   git init
   git add .
   git commit -m "Initial commit — AgriMarché"
   git remote add origin https://github.com/VOTRE_USER/agrimarche.git
   git push -u origin main
   ```
3. Allez dans **Settings → Pages → Source → main branch**
4. Votre site sera disponible sur `https://VOTRE_USER.github.io/agrimarche/`

---

## 🎨 Stack technique

- **HTML5** sémantique
- **CSS3** pur — variables CSS, Grid, Flexbox, animations
- **JavaScript** vanilla — aucune dépendance
- **Google Fonts** — Playfair Display + DM Sans

## ✨ Fonctionnalités

- Page d'accueil avec hero animé, statistiques, "Comment ça marche"
- Catalogue produits avec filtres (catégorie, région, certification)
- Annuaire des agriculteurs partenaires
- Formulaire de publication d'offre
- Messagerie interne simulée
- Pages connexion & inscription avec sélection de rôle
- Design responsive (mobile, tablette, desktop)
- Animations au scroll

## 🔧 Pour aller plus loin

Pour une version production, vous pouvez ajouter :
- **Backend** : Node.js / Express ou Django
- **Base de données** : PostgreSQL ou MongoDB
- **Auth** : JWT ou OAuth
- **Paiement** : Stripe pour les transactions

---

*© 2026 AgriMarché — Tous droits réservés*
