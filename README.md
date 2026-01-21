# 🥪 Les Sandwichs du Docteur - Marketplace

Une plateforme de commande en ligne moderne pour la sandwicherie locale **"Les Sandwichs du Docteur"**. Cette solution permet aux clients anonymes de naviguer librement entre les boutiques, de passer des commandes sans création de compte, et offre la possibilité d'intégrer des boutiques tiers à l'avenir.

### 🎨 Caractéristiques Principales

- **Clients Anonymes** : Navigation et commande sans authentification requise
- **Multi-Boutiques** : Support pour plusieurs restaurants/boutiques
- **Paiement Sécurisé** : Intégration KKiaPay pour les transactions en ligne
- **Sans Contraintes** : Liberté totale pour les clients de naviguer et commander
- **Architecture Extensible** : Prête pour l'intégration de boutiques partenaires

## 🎯 Objectifs

- ✅ Permettre aux clients de consulter le menu et passer des commandes
- ✅ Gestion simple et intuitive des commandes
- ✅ Interface utilisateur moderne et responsive
- 🔄 Architecture extensible pour intégrer des boutiques partenaires

## 🛠️ Stack Technologique

- **Frontend** : React 18+ avec Vite
- **Styling** : CSS moderne
- **Build Tool** : Vite (performances optimales)
- **Code Quality** : ESLint

## 🚀 Installation

### Prérequis

- Node.js 16+
- npm ou yarn

### Étapes

1. **Cloner le dépôt**

```bash
git clone https://github.com/theprotagonist3610/les-sandwichs-du-docteur-marketplace-v1.git
cd les-sandwichs-du-docteur-marketplace-v1
```

2. **Installer les dépendances**

```bash
npm install
```

3. **Démarrer le serveur de développement**

```bash
npm run dev
```

4. **Accéder à l'application**

```
http://localhost:5173
```

## 📝 Scripts disponibles

- `npm run dev` - Démarre le serveur de développement
- `npm run build` - Construit la version optimisée pour la production
- `npm run preview` - Prévisualise la build production en local
- `npm run lint` - Exécute ESLint pour vérifier le code

## 📁 Structure du projet

```
src/
├── App.jsx           # Composant principal
├── main.jsx          # Point d'entrée
├── index.css         # Styles globaux
└── assets/           # Ressources statiques
```

## 🔮 Roadmap

### Phase 1 : Fondations

- [ ] Page d'accueil et navigation entre boutiques
- [ ] Catalogue de produits (menus dynamiques)
- [ ] Panier persistant (localStorage)
- [ ] Interface de commande intuitive

### Phase 2 : Paiement & Commandes

- [ ] Intégration **KKiaPay** pour les paiements sécurisés
- [ ] Récapitulatif et confirmation de commande
- [ ] Gestion du statut des commandes (en cours, prête, livrée)
- [ ] Notification client par email/SMS

### Phase 3 : Client Anonyme (Sans authentification)

- [ ] Navigation libre entre les boutiques sans compte
- [ ] Historique des commandes (basé sur le numéro de commande)
- [ ] Suivi de commande sans login
- [ ] Profil optionnel pour les clients récurrents

### Phase 4 : Gestion des Boutiques

- [ ] Dashboard boutique (connexion sécurisée)
- [ ] Gestion des menus et produits
- [ ] Gestion des commandes entrantes
- [ ] Statistiques et rapports de ventes
- [ ] Configuration horaires d'ouverture/fermeture

### Phase 5 : Marketplace Multi-Boutiques

- [ ] API pour l'intégration de boutiques partenaires
- [ ] Catalogue multi-boutiques unifié
- [ ] Paiement centralisé (répartition automatique)
- [ ] Système de commission/frais

### Phase 6 : Optimisations & Évolutions

- [ ] Système de notation et avis par boutique
- [ ] Panier multi-boutiques (commandes groupées)
- [ ] Gestion des promo codes et offres spéciales
- [ ] Application mobile (PWA/React Native)

## 📧 Support

Pour toute question ou suggestion, contactez-nous via GitHub.

## 📄 Licence

À définir
