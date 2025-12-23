# 🎬 MovieApp – React Native & Expo

MovieApp est une application mobile et web développée avec React Native et Expo.  
Elle utilise l’API TMDB (The Movie Database) pour afficher des films populaires et propose une navigation moderne avec React Navigation.

## 🚀 Fonctionnalités actuelles

- Structure de projet React Native + Expo
- Navigation avec Stack Navigator et Bottom Tab Navigator
- Écran d’accueil affichant les films populaires depuis l’API TMDB
- Écrans principaux disponibles :
  - Home
  - Search
  - Favorites
  - Login
  - Details
- Application compatible mobile et web

## 🧱 Technologies utilisées

- React Native
- Expo
- React Navigation
- JavaScript
- TMDB API

## 📂 Structure du projet

movieapp-react-native/
├── App.js  
├── index.js  
├── src/  
│   ├── screens/  
│   │   ├── HomeScreen.js  
│   │   ├── DetailsScreen.js  
│   │   ├── SearchScreen.js  
│   │   ├── FavoritesScreen.js  
│   │   └── LoginScreen.js  
│   └── components/  
│       └── (à venir)  
└── README.md  

## 🔧 Installation et lancement

1. Cloner le projet  
git clone https://github.com/Wvssim/movieapp-react-native.git  
cd movieapp-react-native  

2. Installer les dépendances  
npm install  
ou  
yarn install  

3. Lancer l’application  

Mode web :  
expo start --web  

Mode mobile :  
expo start  
Puis scanner le QR code avec Expo Go.

## 🔑 Configuration TMDB

- Créer un compte sur https://www.themoviedb.org  
- Générer une clé API  
- Ajouter la clé API dans le code sous forme de variable JavaScript (non versionnée)

## 🛣️ Roadmap

- Création du composant réutilisable MovieCard  
- Implémentation de la recherche de films  
- Détails complets d’un film  
- Gestion des favoris avec AsyncStorage  
- Amélioration du design UI  
- Optimisation et bonnes pratiques

## 🎯 Objectif du projet

Ce projet a pour objectif d’apprendre et de pratiquer :
- React Native et Expo
- La navigation mobile et web
- La consommation d’API externes
- Le développement progressif d’une application évolutive

