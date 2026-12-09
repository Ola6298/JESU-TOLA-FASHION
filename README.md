# JESU TOLA FASHION — Android v1.1 (source)

Application Android native en Kotlin + Jetpack Compose. Identité visuelle noir et or, logo officiel fourni intégré à l'interface et aux factures PDF.

## Coordonnées intégrées
- JESU TOLA FASHION
- Adresse : Sekandji, von Mosquée Bazar
- Téléphone : 01 62 98 90 07 / 01 97 76 43 40
- E-mail : olarobert294@gmail.com
- Monnaie : FCFA (XOF)

## Fonctions disponibles dans cette version source
- Tableau de bord : clients, commandes, paiements, stocks, encaissements, dépenses et solde de trésorerie indicatif.
- Clients : ajout et consultation des clients.
- Mesures : plusieurs profils de mesures par client (Femme, Homme, Enfant, Autre).
- Commandes : création, acompte, date prévue, statut de confection et de livraison.
- Paiements : historique, espèces, Mobile Money et virement, calcul du solde dû.
- Factures PDF : logo, coordonnées de l'atelier, désignation, total, payé, solde et statut ; partage Android.
- Stocks : enregistrement des tissus et fournitures, quantité, unité, coût unitaire et valeur d'achat estimée.
- Dépenses : enregistrement par catégorie (fournitures, loyer, électricité, transport, salaires, entretien, autre) et total des charges.
- Données métier locales : SQLite, utilisable hors connexion pour les modules déjà présents.

## Choix de gestion à intégrer dans la prochaine étape
- Trois rôles : Administrateur, Gestionnaire et Employé. Les comptes, l'authentification et les permissions ne sont pas encore activés dans cette version.
- Firebase : la synchronisation automatique et la sauvegarde cloud nécessitent la création du projet Firebase JESU TOLA FASHION et l'ajout du fichier `google-services.json` correspondant. Aucun compte Firebase ni secret ne doit être inventé ou intégré dans le code source.

## Fonctions encore à développer
- Authentification multi-utilisateurs et autorisations par rôle.
- Synchronisation Firebase et sauvegarde cloud automatiques.
- Sorties de stock, seuils d'alerte et historique des mouvements.
- Galerie photo des modèles et créations.
- Suivi avancé des livraisons et notifications.
- Dépenses périodiques, rapports par période et bénéfice comptable. Le solde affiché actuellement est un indicateur simple : encaissements enregistrés moins dépenses enregistrées, pas un bénéfice comptable complet.

## Ouvrir le projet
1. Installer Android Studio avec Android SDK et Java 17.
2. Décompresser l'archive.
3. Dans Android Studio, ouvrir le dossier `JesuTolaFashion-Android-v1`.
4. Laisser Gradle synchroniser le projet.
5. Connecter un appareil Android ou lancer un émulateur, puis cliquer sur **Run**.

Configuration : compileSdk 35, minSdk 26, targetSdk 35, Java 17, Android Gradle Plugin 8.7.3.

## État de validation
Ceci est un projet source actualisé, pas un APK prêt à installer. La compilation Android n'a pas pu être exécutée dans l'environnement de génération faute d'installation Gradle/Android SDK. Il faut compiler et tester dans Android Studio avant toute utilisation en production. Les données locales doivent être sauvegardées avant une réinstallation ou une migration.
