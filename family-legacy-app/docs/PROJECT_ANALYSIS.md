# Analyse de Projet : Family Legacy App

## 1. Le problème réel à résoudre

### Contexte socio-culturel du Nord-Cameroun

Le Nord-Cameroun est une région riche en diversité culturelle, mais confrontée à des défis importants qui fragilisent les liens familiaux :
- **Migration économique** : De nombreux jeunes quittent les villages pour chercher du travail dans les grandes villes (Douala, Yaoundé) ou à l'étranger, créant une diaspora dispersée.
- **Fracture numérique** : L'accès limité à internet et aux smartphones dans les zones rurales isole les personnes âgées, qui sont les gardiennes de la mémoire familiale.
- **Tradition orale** : La transmission des histoires, généalogies et traditions se fait principalement oralement. Le décès d'un aîné peut entraîner la perte irréversible de pans entiers de l'histoire familiale.
- **Conflits et déplacements** : Des tensions sécuritaires dans la région peuvent également provoquer des déplacements de population et des ruptures de liens.

L'application vise à combler ce vide en offrant un outil moderne et adapté pour préserver et renforcer ces liens, en surmontant les barrières géographiques et générationnelles.

## 2. Les utilisateurs cibles

- **La diaspora** : Jeunes et adultes vivant en ville ou à l'étranger, ayant un smartphone et une connexion internet. Ils sont motivés par le désir de rester connectés à leurs racines, de faire connaître leur histoire à leurs enfants, et de participer à la vie familiale à distance.
- **Les jeunes instruits restés au pays** : Étudiants, jeunes professionnels dans les villes régionales. Ils peuvent jouer un rôle de "pont numérique" en collectant les informations auprès des aînés et en les numérisant dans l'application.
- **Les aînés (utilisateurs indirects)** : Gardiens de la mémoire familiale. Ils sont la source principale d'information (histoires, généalogies). L'application doit être conçue pour que les plus jeunes puissent facilement enregistrer leurs récits (audio/vidéo).

## 3. Les fonctionnalités clés

### Version MVP (Produit Minimum Viable)

1.  **Création d'un arbre généalogique simple** : Ajout de membres (parents, enfants, frères/sœurs) avec nom, prénom, date de naissance/décès.
2.  **Profil utilisateur basique** : Photo, informations de contact.
3.  **Galerie média par famille** : Ajout de photos avec légendes.
4.  **Messagerie familiale simple** : Un fil de discussion commun pour chaque famille.

### Version évoluée

1.  **Arbre généalogique interactif** : Visualisation dynamique, liens entre différentes branches familiales.
2.  **Enregistrements audio/vidéo** : Pour capturer les récits des aînés.
3.  **Calendrier familial partagé** : Anniversaires, événements importants.
4.  **Carte interactive des membres de la famille** : Pour visualiser la dispersion géographique.
5.  **Journal familial** : Chaque membre peut partager des nouvelles, des anecdotes.
6.  **Fonctionnalités de recherche avancées** : Retrouver des membres par nom, village, etc.

## 4. Les aspects techniques

- **Application mobile** :
    - **React Native** ou **Flutter** : Pour un développement cross-platform (iOS/Android) rapide et économique.
- **Application web** :
    - **React.js** ou **Vue.js** : Pour une interface web riche et interactive, utile pour la visualisation des grands arbres généalogiques sur ordinateur.
- **Backend** :
    - **Node.js (Express)** ou **Python (Django/FastAPI)** : Technologies robustes et scalables.
- **Base de données** :
    - **PostgreSQL** avec **pg_trgm** pour la recherche textuelle.
    - Une base de données NoSQL comme **MongoDB** pourrait être envisagée pour la flexibilité, mais un modèle relationnel semble plus adapté pour les arbres généalogiques.
- **Stockage de fichiers** :
    - **Amazon S3** ou équivalent (Scaleway, etc.) pour stocker les photos, vidéos et enregistrements audio de manière scalable et sécurisée.
- **Hébergement** :
    - **Vercel** ou **Netlify** pour le frontend.
    - **Heroku**, **Render** ou un VPS (OVH, Scaleway) pour le backend.

## 5. Le modèle économique possible

- **Freemium** :
    - **Version gratuite** : fonctionnalités de base (arbre limité en nombre de membres, stockage de photos limité).
    - **Version Premium (abonnement)** : Arbre illimité, stockage étendu, fonctionnalités avancées (vidéos, enregistrements audio).
- **Partenariats avec des associations de la diaspora** : Proposer des offres groupées pour leurs membres.
- **Services additionnels** :
    - Impression d'arbres généalogiques.
    - Création de livres de famille.

## 6. Les partenariats stratégiques

- **Associations culturelles et de développement local** : Pour promouvoir l'application et organiser des ateliers de collecte de mémoire.
- **Mairies et chefferies traditionnelles** : Pour obtenir un soutien institutionnel et accéder aux archives locales.
- **Associations de la diaspora camerounaise** : Pour atteindre les utilisateurs cibles vivant à l'étranger.
- **Opérateurs de téléphonie mobile locaux** : Pour proposer des offres de data sponsoring (accès à l'application sans consommer le forfait internet).

## 7. Les risques et défis

- **Adoption par les utilisateurs** : Le défi est de convaincre les gens de l'utilité de l'application et de les former à son utilisation.
    - **Solution** : Campagnes de sensibilisation, tutoriels vidéo simples, ateliers locaux.
- **Connectivité internet** : La faible connectivité dans certaines zones peut être un frein.
    - **Solution** : Fonctionnalités hors-ligne (créer/modifier l'arbre sans connexion et synchroniser plus tard).
- **Protection des données personnelles** : La gestion des données familiales est très sensible.
    - **Solution** : Se conformer aux réglementations (ex: RGPD si des utilisateurs sont en Europe), être transparent sur l'utilisation des données, mettre en place des paramètres de confidentialité granulaires.
- **Pérennité du projet** : Assurer la maintenance et l'évolution de l'application sur le long terme.
    - **Solution** : Un modèle économique solide et une communauté d'utilisateurs engagée.

## 8. Les indicateurs de succès

- **Nombre d'utilisateurs actifs** (par mois).
- **Nombre d'arbres généalogiques créés**.
- **Nombre de photos/vidéos/audios ajoutés**.
- **Taux de rétention des utilisateurs**.
- **Témoignages d'utilisateurs** (familles reconnectées, histoires sauvegardées).

## 9. Plan d’action (6-12 mois)

### Phase 1 : Conception et prototypage (Mois 1-3)

- **Mois 1** :
    - Interviews utilisateurs (diaspora, jeunes locaux) pour affiner les besoins.
    - Définition détaillée des fonctionnalités du MVP.
    - Création des maquettes (Figma).
- **Mois 2-3** :
    - Développement du backend (API, base de données).
    - Développement du frontend (application mobile/web).
    - Tests internes.

### Phase 2 : Lancement bêta et itérations (Mois 4-6)

- **Mois 4** :
    - Lancement d'une version bêta privée auprès d'un groupe d'utilisateurs pilotes.
    - Collecte des retours.
- **Mois 5-6** :
    - Correction des bugs.
    - Amélioration des fonctionnalités en fonction des retours.
    - Préparation du lancement public.

### Phase 3 : Lancement public et croissance (Mois 7-12)

- **Mois 7** :
    - Lancement public de l'application (App Store, Play Store, version web).
    - Communication (réseaux sociaux, partenariats).
- **Mois 8-12** :
    - Suivi des indicateurs de succès.
    - Support utilisateur.
    - Développement des fonctionnalités de la version évoluée.
