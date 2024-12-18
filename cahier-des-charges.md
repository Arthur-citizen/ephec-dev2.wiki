# Cahier des charges

## Contexte
Une entreprise locale souhaite mieux gérer ses stocks représentés par plusieurs fichiers CSV. L’objectif est de consolider ces fichiers en une base unique, permettre une recherche rapide d’informations, et générer des rapports exportables. 

## Objectif principal
Développer une application en ligne de commande qui :
1. Consolide les fichiers CSV en un fichier unique.
2. Permet des recherches rapides d'informations (par produit, catégorie, prix, etc.).
3. Génère un rapport récapitulatif sous forme de fichier CSV exportable.

---

## Fonctionnalités

### 1. Consolidation des fichiers CSV  
- Fusionner plusieurs fichiers CSV d’un répertoire dans un fichier unique.
- Vérifier que les en-têtes des fichiers sont identiques avant la fusion. En cas de divergence, lever une erreur explicative.
- Gérer l’encodage en UTF-8.

### 2. Génération de rapport récapitulatif  
- Produire un rapport avec les colonnes suivantes :  
  - **Catégorie**
  - **Prix moyen** (pondéré par quantité)
  - **Quantité en stock** totale par catégorie.  
- Ignorer les lignes avec des données invalides (prix ou quantité non valides, colonnes manquantes).

### 3. Interface ligne de commande  
- Commande `consolidate`:  
  - Entrée : chemin du répertoire contenant les fichiers CSV, nom du fichier de sortie.  
  - Sortie : un fichier CSV consolidé.  

- Commande `summarize`:  
  - Entrée : fichier consolidé, nom du fichier de rapport.  
  - Sortie : fichier CSV contenant les statistiques par catégorie.  

### 4. Robustesse et gestion des erreurs  
- Afficher des messages d'erreur clairs en cas de problème (fichiers manquants, données invalides, etc.).
- Garantir un fonctionnement fluide même avec des données partiellement incorrectes.

---

## Contraintes techniques

### 1. Technologies
- Langage : Python 3.x
- Format d’entrée et de sortie : CSV (UTF-8).

### 2. Structure de données
- Les fichiers CSV doivent contenir les colonnes suivantes :  
  - **Nom du produit** (str)  
  - **Catégorie** (str)  
  - **Quantité** (int)  
  - **Prix** (float).  

### 3. Exécution
- Application en ligne de commande uniquement. Aucune interface graphique.  

---

## Livrables

1. **Code source** : fichier Python exécutant les fonctionnalités demandées.
2. **Documentation utilisateur** : instructions claires pour installer et utiliser l’application.
3. **Exemples de données** : quelques fichiers CSV fictifs pour tester les fonctionnalités.

---

## Critères de validation

1. Consolidation correcte des fichiers CSV avec vérification des en-têtes.
2. Rapport récapitulatif conforme au format attendu.
3. Gestion robuste des erreurs (fichiers absents, données incorrectes, etc.).
4. Interface ligne de commande intuitive et sans ambiguïté.
