
![email](https://github.com/user-attachments/assets/e724fc1e-4ad6-46ab-894f-1091b651844a)
### Classe email
La classe Email représente un message composé d’un titre et d’un texte, tous deux optionnels. Elle contient également les informations obligatoires de l'expéditeur et du destinataire.

Un Email peut comporter une liste de fichiers joints. Chaque fichier joint est représenté par la classe Fichier_joint, qui contient un nom, une taille et un chemin d’accès.

La relation entre Email et Fichier_joint (je me suis trompé dans la classe UML) est une composition : un email peut posséder de zéro à plusieurs fichiers joints, qui dépendent directement de l'email.

![classe_etude](https://github.com/user-attachments/assets/c738b961-68b3-4222-a90a-02d5ad95ea12)

### Class classe

Les classes Élève et Professeur héritent de la classe Personne, qui centralise les informations communes.

Chaque Classe possède un professeur et entre 1 et 30 élèves. Ces éléments sont gérés directement dans la classe Classe.

Les Coordonnees (adresse et téléphone) sont uniques à chaque personne et ne peuvent pas exister indépendamment d’elle. Cette relation est une composition entre Personne et Coordonnees.

![animaux UML](https://github.com/user-attachments/assets/dfec2780-dfc5-4917-9506-dc1d4f51a593)

### Class animal

Chaque animal possède exactement 1 tête et 1 corps (composition). Il peut avoir plusieurs membres. Les membres appartiennent à un seul animal. Habitat :

Chaque animal peut avoir 1 habitat. Un habitat peut être partagé par 0 à n animaux (agrégation). Héritage :

Les espèces (comme Lapin, Tigre) sont des sous-classes de la classe Animal.