
![email](https://github.com/user-attachments/assets/e724fc1e-4ad6-46ab-894f-1091b651844a)
### Classe email
La classe Email représente un message composé d’un titre et d’un texte, tous deux optionnels. Elle contient également les informations obligatoires de l'expéditeur et du destinataire.

Un Email peut comporter une liste de fichiers joints. Chaque fichier joint est représenté par la classe Fichier_joint, qui contient un nom, une taille et un chemin d’accès.

La relation entre Email et Fichier_joint est une composition : un email peut posséder de zéro à plusieurs fichiers joints, qui dépendent directement de l'email.


### Pourquoi une composition ?
La composition est utilisée ici car les fichiers joints sont des parties intégrantes de l’email. Leur existence dépend directement de celle de l’email :
- Si un email est supprimé, les fichiers joints associés n’ont plus de raison d’exister dans le contexte du système.
- La relation est donc une relation forte où les instances de FichierJoint sont considérées comme appartenant exclusivement à une instance d’Email.

### Pourquoi pas une agrégation ?
L’agrégation représente une relation plus faible, où les objets associés peuvent exister indépendamment. Ce n’est pas le cas ici, car un fichier joint n’a pas de signification en dehors de l’email auquel il est attaché.

![classe_etude](https://github.com/user-attachments/assets/c738b961-68b3-4222-a90a-02d5ad95ea12)

### Class classe

Les classes Élève et Professeur héritent de la classe Personne, qui centralise les informations communes.

Chaque Classe possède un professeur et entre 1 et 30 élèves. Ces éléments sont gérés directement dans la classe Classe.

Les Coordonnees (adresse et téléphone) sont uniques à chaque personne et ne peuvent pas exister indépendamment d’elle. Cette relation est une composition entre Personne et Coordonnees.

La classe `Classe` représente un groupe d’élèves supervisé par un professeur. Elle contient :
- Un attribut **professeur**, qui référence un objet de type `Professeur`.
- Une liste d’objets **élève**, contenant entre 1 et 30 instances de la classe `Élève`.

La méthode `ajouter_élève` permet d’ajouter un élève à la liste, en respectant les contraintes de cardinalité.

#### Héritage : `Personne` > `Élève` et `Professeur`
Les classes `Élève` et `Professeur` héritent de la classe `Personne`, qui regroupe les attributs et comportements communs, notamment :
- **étatCivil** : informations d’état civil (nom, prénom, etc.).
- **coordonnees** : une association avec un objet de type `Coordonnees`.

L’héritage permet d’éviter la duplication de code et centralise les caractéristiques communes dans une seule classe.


La classe `Coordonnees` contient les informations suivantes :
- **adresse** : l’adresse postale d’une personne.
- **téléphone** : le numéro de téléphone d’une personne.

La relation entre `Personne` et `Coordonnees` est une **composition**, pour les raisons suivantes :
- **Pourquoi une composition ?**  
  Les coordonnées (adresse et téléphone) sont des éléments constitutifs et exclusifs d’une personne. Elles n’ont pas de sens sans leur personne associée :  
  - Si une instance de `Personne` est supprimée, ses coordonnées doivent l’être également.  
  - Cette relation exprime une dépendance forte et une co-destruction entre les objets.

- **Pourquoi pas une agrégation ?**  
  Une agrégation aurait impliqué que les coordonnées puissent exister indépendamment ou être partagées par plusieurs personnes, ce qui n’est pas le cas ici.

- **Pourquoi pas une association simple ?**  
  Une association simple serait trop faible pour traduire la relation d’appartenance et de dépendance entre une personne et ses coordonnées.

#### Relation entre `Classe`, `Élève` et `Professeur`
- La classe `Classe` est associée à un seul objet de type `Professeur` et à une liste contenant entre 1 et 30 objets de type `Élève`.  
- Les relations sont des **associations simples** car ni le professeur ni les élèves ne dépendent directement de l’existence de la classe `Classe`. Ils peuvent exister indépendamment de celle-ci.



#### Résumé
- **Héritage** : Utilisé pour éviter la redondance entre `Élève` et `Professeur`.
- **Composition** : Utilisée pour refléter la dépendance forte entre `Personne` et ses `Coordonnees`.
- **Associations simples** : Utilisées pour modéliser les relations entre `Classe`, `Professeur` et `Élève`, qui sont moins contraignantes.


![animaux UML](https://github.com/user-attachments/assets/dfec2780-dfc5-4917-9506-dc1d4f51a593)

### Class animal

La classe `Animal` représente une entité générique décrivant les caractéristiques communes à tous les animaux. Elle possède les attributs suivants :
- **régime** : le régime alimentaire de l’animal (herbivore, carnivore, etc.).
- **habitat** : une association avec un objet de type `Habitat`.
- **tête**, **corps** et **membre** : des composants physiques de l’animal.

La méthode `ajouterMembre` permet d’ajouter des membres (pattes, ailes, etc.) à un animal.

Les relations entre la classe `Animal` et les classes `Tête`, `Corps` et `Membres` sont des **compositions**, pour les raisons suivantes :
- **Tête et Corps** :  
  Chaque animal possède exactement une tête et un corps. Ces parties sont essentielles et n’ont pas d’existence propre en dehors de l’animal.  
  - Si l’animal est détruit, sa tête et son corps le sont également.  
  - Une composition exprime bien cette dépendance forte.

- **Membres** :  
  Un animal peut avoir plusieurs membres (ex. pattes, ailes). Les membres appartiennent exclusivement à un seul animal et sont détruits en même temps que l’animal. Une composition est donc également appropriée ici.

La relation entre `Animal` et `Habitat` est une **agrégation**, pour les raisons suivantes :
- Un **Habitat** (ex. forêt, prairie) peut être partagé par plusieurs animaux (cardinalité 0..n).  
- L’existence d’un habitat n’est pas conditionnée par celle d’un animal. Un habitat peut continuer d’exister même si aucun animal ne l’occupe.  
- Une agrégation est utilisée pour refléter cette relation flexible et indépendante.

#### Héritage : `Animal` > `Lapin` et `Tigre`
Les classes `Lapin` et `Tigre` héritent de la classe `Animal` pour représenter des espèces spécifiques.  
- L’héritage permet de spécialiser la classe `Animal` en ajoutant des comportements ou attributs propres à chaque espèce (ex. type de nourriture, vitesse).  
- Cela permet d’éviter la redondance et favorise une architecture claire et évolutive.

#### Résumé des relations
1. **Composition** : Utilisée pour les parties essentielles d’un animal (`Tête`, `Corps`, `Membres`) qui dépendent de son existence.  
2. **Agrégation** : Utilisée pour modéliser la relation flexible et indépendante entre un animal et son habitat.  
3. **Héritage** : Utilisé pour représenter les sous-classes spécifiques (comme `Lapin` et `Tigre`) et éviter les duplications de code.
