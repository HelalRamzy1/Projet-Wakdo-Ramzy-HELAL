# Projet-Wakdo-Ramzy-HELALWakdo – Borne de commande & Back-office
Présentation du projet
Ce projet est réalisé afin d'etre couronné de la certification RNCP 37805 – Développeur Web.
Il consistera à concevoir une solution complète de digitalisation pour un restaurant de type fast-food (Wakdo), inspiré du fonctionnement des bornes de commande modernes.
Cette application permettrait aux clients de passer commande, en se passant des traditionnels serveurs ou serveuses, de manière autonome via une borne tactile, puis de récupérer les commandes directement au comptoir grâce à un numéro unique.
Le projet comprend un back-office aussi qui permettra à l'équipe interne de gérer les produits, le menu et les commandes.
Architecture du projet
Le projet est en 3 parties principales :
Front borne comme partie 1 : interface client (HTML, CSS, JavaScript)
Back-office & API comme parie 2 : gestion des données (Node.js, Express, MySQL)
Application React comme partie 3 : recherche de restaurants sur carte (React + Vite)
Fonctionnalités principales
Borne de commande :
Parcours utilisateur simple et intuitif
Navigation par catégories (menus, burgers, boissons, desserts…)
Composition de menus (burger + accompagnement + boisson + sauce)
Personnalisation des produits
Gestion du panier en temps réel
Validation de la commande avec un numéro
Back-office :
Authentification des utilisateurs
Gestion des rôles (administration, préparation, accueil)
Gestion des produits et menus
Suivi des commandes
Mise à jour des statuts (en préparation, prêt, livré)
 API :
Récupération des produits et menus
Envoi des commandes (POST /api/orders)
Communication entre le front et le back
Application React : 
Recherche de ville
Affichage sur carte (react-leaflet)
Sélection d’un restaurant
Interaction utilisateur dynamique
Base de données :
Une base de données MySQL a été mise en place pour gérer :
les utilisateurs
les produits
les menus
les commandes
Initialisation via :
schema.sql
seed.sql
Sécurité
Le projet inclut :
authentification des utilisateurs
gestion des rôles et permissions
validation des données côté serveur
protection des routes API
