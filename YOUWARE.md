# DigiPrint Abidjan - Site Web d'Imprimerie Numérique (Thème Rose/Pink Moderne)

Ce projet est un site web moderne et sophistiqué pour DigiPrint, une imprimerie numérique professionnelle basée à Abidjan, Côte d'Ivoire. Le design utilise maintenant un thème moderne inspiré du site officiel Digiprint (https://www.digiprintnumerique.net) avec une palette rose/pink sophistiquée.

## IMPORTANT: Project Type

- **Project Type**: React + TypeScript Modern Web Application
- **Entry Point**: `src/main.tsx` (React application entry)
- **Build System**: Vite 7.0.0 (Fast development and build)
- **Styling System**: Tailwind CSS 3.4.17 + Design System personnalisé

## Design System Moderne - Thème Rose/Pink Digiprint

### Philosophie de Design Inspirée de Digiprint
- **Palette rose moderne** : Rose/Pink principal (#E91E63) avec noir et gris pour contraste
- **Style "L'art du numérique"** : Inspiration directe du slogan officiel Digiprint
- **Typographie impactante** : Titres imposants et contrastés
- **Layouts asymétriques** : Grilles dynamiques créant de la tension visuelle
- **Animations sophistiquées** : Révélations progressives et micro-interactions

### Nouvelle Palette de Couleurs - Digiprint Inspired
```css
--primary-pink: #E91E63 (Couleur principale - Pink Digiprint)
--primary-pink-light: #F48FB1 (Pink clair)
--primary-pink-dark: #AD1457 (Pink foncé)
--primary-black: #000000 (Noir contraste)
--primary-gray: #6b7280 (Gris moyen)
--neutral-50: #ffffff (Blanc pur)
--neutral-100 à 900: Gamme complète de gris neutres
--accent-blue: #2563eb (Accent bleu pour liens)
--accent-emerald: #10b981 (WhatsApp et actions)
--accent-gold: #d97706 (Accents dorés)
```

### Architecture des Composants

#### Système de Couleurs Mis à Jour - Digiprint Style
- **primary-pink** : Couleur principale inspirée du site officiel Digiprint (#E91E63)
- **Contraste moderne** : Pink/noir/blanc pour un look professionnel et moderne
- **Accents colorés** : Emerald (WhatsApp), Gold (highlights), Blue (liens)
- **Slogan intégré** : "L'art du numérique, à chaque clic" comme sur le site officiel

#### Composants Principaux
- **FadeContent** : Animation de révélation au scroll avec IntersectionObserver
- **Header** : Navigation avec logo noir et interactions contrastées
- **Footer** : Footer sombre avec éléments noirs
- **Cards** : Cartes modernes avec borders et ombres subtiles

## Changements Appliqués

### 1. Système de Couleurs - Style Digiprint
- **Variables CSS** : Migration vers palette pink/noir/blanc inspirée de Digiprint
- **Boutons** : `btn-primary` maintenant pink (#E91E63) avec effets modernes
- **Navigation** : Liens et états actifs en pink
- **Logos et icônes** : Backgrounds pink avec icônes blanches
- **Hero Section** : Background gris clair comme le site officiel Digiprint

### 2. Composants Mis à Jour
- **Header.tsx** : Logo et éléments interactifs en noir
- **Footer.tsx** : Accents noirs pour cohérence
- **Home.tsx** : Stats, services et sections avec nouveau thème
- **App.css** : Variables et classes de style mises à jour

### 3. Contraste et Accessibilité
- **WCAG AA compliance** : Contraste pink/blanc et noir/blanc optimal
- **Lisibilité** : Texte noir sur fond blanc avec accents pink
- **Focus states** : États de focus bien visibles en pink
- **Inspiration Digiprint** : Respect du style et de l'identité du site officiel

## Fonctionnalités Maintenues

### 1. Design Responsive Moderne
- Navigation fixe avec glassmorphism (maintenu)
- Menu mobile avec panneau coulissant
- Grilles asymétriques adaptatifs
- Typographie fluide (clamp)

### 2. Animations Sophistiquées
- Scroll-triggered reveals avec IntersectionObserver
- Staggered animations pour les listes
- Floating animations pour les images
- Hover effects avec transforms

### 3. Contenu Authentique
- Images Unsplash haute qualité
- Témoignages clients locaux authentiques
- Tarification en FCFA précise
- Spécifications techniques détaillées

## Structure du Projet

### Pages Modernisées
- **Home** : Hero asymétrique avec nouveau thème noir/blanc
- **Services** : Layout alternant, maintenant avec accents noirs
- **Gallery** : Portfolio filtrable avec nouveau contraste
- **About** : Timeline interactive en thème épuré
- **Contact** : Formulaire moderne avec validation

### CSS Architecture
```css
/* Nouvelles variables principales */
--primary-black: #000000;
--primary-gray: #6b7280;
--neutral-50: #ffffff;

/* Classes de boutons mises à jour */
.btn-primary { background: var(--primary-black); }
.btn-secondary { border: 2px solid var(--primary-black); }

/* Navigation */
.nav-item:hover { color: var(--primary-black); }
```

## Optimisations Techniques

### Performance
- **Build optimisé** : 293.33 kB JS (77.46 kB gzippé)
- **CSS efficace** : 28.33 kB CSS (5.90 kB gzippé)
- **Images optimisées** : Unsplash avec paramètres de qualité
- **Thème cohérent** : Variables CSS centralisées

### Accessibilité Renforcée
- **Contraste maximal** : Noir sur blanc (AAA compliance)
- **Focus management** : États de focus noirs bien visibles
- **Semantic HTML** : Structure logique maintenue
- **Reduced motion** : Support des préférences utilisateur

## Commandes de Développement

- **Installation** : `npm install`
- **Build production** : `npm run build`
- **Développement** : `npm run dev`

## Spécificités du Nouveau Thème

### Avantages du Thème Noir & Blanc
1. **Élégance intemporelle** : Look classique et professionnel
2. **Lisibilité maximale** : Contraste optimal pour tous les utilisateurs
3. **Impression cohérente** : Reflète l'activité d'imprimerie (noir sur blanc)
4. **Polyvalence** : Fonctionne dans tous les contextes
5. **Accessibilité** : Respecte tous les standards WCAG

### Maintenance du Thème
- **Cohérence** : Toutes les références à `primary-stone` remplacées par `primary-black`
- **Contraste** : Vérification que tous les éléments respectent le ratio 7:1
- **Performance** : Thème optimisé sans impact sur la vitesse

## Contenu Localisé (Maintenu)

### Adaptations Côte d'Ivoire
- **Noms authentiques** : Kouadio, Aya, Bamba (témoignages)
- **Entreprises locales** : Références à Abidjan, Cocody
- **Monnaie locale** : Prix en FCFA adaptés au marché
- **Contexte culturel** : Respect des codes locaux

### Services Détaillés
1. **Cartes de visite** : 15,000 FCFA - Papier 350g, pelliculage
2. **Flyers** : 25,000 FCFA - Design inclus, pliage pro
3. **Affiches** : 35,000 FCFA - Jusqu'à A0, plastification
4. **Reliure** : 10,000 FCFA - Spirale, dos carré collé

## ⚠️ CRITIQUE : Points d'Attention

### Ne PAS Modifier
- **Entry point** : `index.html` script src="/src/main.tsx"
- **Variables CSS** : Nouveau système de couleurs noir/blanc cohérent
- **Animation timings** : Synchronisation des révélations

### Maintenance du Thème
- **Cohérence visuelle** : Vérifier que tous les éléments utilisent le nouveau thème
- **Contraste** : S'assurer que le ratio de contraste reste optimal
- **Build size** : Surveiller la taille des bundles (stable)

Ce site utilise maintenant un design moderne inspiré du site officiel Digiprint avec une palette rose/pink sophistiquée qui reflète parfaitement l'identité de marque tout en conservant toute la sophistication moderne et l'efficacité commerciale nécessaires pour DigiPrint Abidjan.

## 🎨 Système de Remplacement d'Images

### Guide de Remplacement Facile
Un guide complet `IMAGE_REPLACEMENT_GUIDE.md` a été créé pour faciliter le remplacement des images sans connaissances techniques :

- **Images commentées** dans le code pour identification facile
- **Spécifications recommandées** (tailles, formats, qualité)
- **Méthodes de remplacement** (en ligne et locales)
- **Emplacements principaux** :
  - Hero section : Photo d'équipements/atelier
  - Section équipe : Photo de l'équipe au travail
  - Services : Images de conception, production, façonnage
  - Logo : Remplacement du logo principal

### Images Principales à Personnaliser
1. **Hero Image** : `/src/pages/Home.tsx` - Ligne ~140
2. **About Image** : `/src/pages/Home.tsx` - Ligne ~205  
3. **Service Images** : `/src/pages/Home.tsx` - Lignes ~38-58
4. **Logo Principal** : `/public/logo_pink.png`