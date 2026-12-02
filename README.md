# LiaisonDonnees — bibliothèque de classes C# (base GESPER)

> Exercice de BTS SIO : créer une bibliothèque de classes C# (DLL) qui représente et interroge la base de données GESPER (employés, diplômes, services), réutilisable dans une application console.

![C#](https://img.shields.io/badge/C%23-.NET_Framework-239120?logo=csharp&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

## Contexte

Travail pratique de **BTS SIO** (avril 2019). [À COMPLÉTER : intitulé exact du TP]

## Contenu

- Classes métier `Employe`, `Diplome`, `Service`, avec attributs privés, propriétés (accesseurs) et listes liées (un diplôme connaît ses employés).
- Classe `Données` : méthodes d'accès à la base MySQL `gesper` (requêtes de lecture et de mise à jour).
- Le projet est compilé en **DLL** puis référencée dans une application console : la bibliothèque est réutilisable sans recréer les classes.
- Schémas fournis : base de données, diagramme de classes, explorateur de solutions, ajout de la référence.

## Stack technique

C#, Visual Studio, MySQL (connecteur .NET).

## Utilisation

Ouvrir la solution dans Visual Studio, compiler la bibliothèque, ajouter la DLL (`librairieGesper`) aux références de l'application console. La base `gesper` est nécessaire. [À COMPLÉTER : script de création de la base GESPER, non fourni]

## Ce que ce projet m'a appris

- Séparer métier / accès aux données dans une bibliothèque réutilisable.
- Les propriétés C#, les relations entre classes et le mapping objet-relationnel « à la main ».

## Pistes d'amélioration

- La chaîne de connexion (avec identifiants) est répétée dans plusieurs méthodes : la centraliser et la sortir du code.
- Requêtes paramétrées, `using` pour les connexions, tests unitaires.
- Remplacer l'accès manuel par un ORM (Entity Framework).
- Remplacer les liens d'images du README par des chemins relatifs, et ajouter les images manquantes (`BdGesper.png`, `DiagrammeDeClasseGesper.png`).
- Dépôt pédagogique : candidat à l'**archivage**.
