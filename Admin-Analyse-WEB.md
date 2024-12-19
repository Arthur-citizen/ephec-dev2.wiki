# HTTP 1.1

![image](https://github.com/user-attachments/assets/ff046b93-3a92-470e-ba5b-d3c28eee6364)

## Demande client

Le client envoie une demande au serveur, dans la trace wireshark la requête est: GET /connecttest.txt HTTP/1.1 à la ligne 6495. Le client demande ici d'envoyer le fichier connecttest.txt. GET qui signifie "je veux cette ressource", le chemin, et la version d'HTTP.

## Réponse serveur

Une fois la requête reçue, le serveur répond ( ligne 6500 ) HTTP/1.1 200 OK (text/plain). Le serveur confirme que c'est bon avec le code 200 OK, et il précise que le type de contenu qu'il renvoie est du txt (text/plain). Cela permet au client de savoir quel type de données il va recevoir.

## En-têtes HTTP

Les en-têtes sont comme des étiquettes supplémentaires qui accompagnent les requêtes et les réponses. Elles fournissent des infos importantes comme l'hôte cible ou le type de contenu.

Requête, l'en-tête Host dit au serveur où se trouve la ressource demandée : Host: /connecttest.txt.

Réponse, l'en-tête Content-Type indique que le rtour est du HTML : Content-Type: text/plain.

Ces en-têtes permettent aux deux côtés traiter les données correctement.

## Corps de la Requête et de la Réponse

Le corps est la partie qui contient les données réelles envoyées. Dans une requête, il peut y avoir des informations comme des paramètres de formulaire, tandis que dans la réponse, c’est le contenu réel que le serveur envoie au client. Par exemple, dans la réponse du serveur, le corps contiendra texte qui sera affiché dans le navigateur du client. En résumé, le corps des échanges HTTP contient les données principales que les deux parties veulent partager.

# HTTP 2 vs HTTP 1.1

## Ce que change HTTP/2

HTTP/2 améliore considérablement HTTP/1.1 en introduisant des fonctionnalités modernes :  
- Les données sont envoyées sous forme binaire, ce qui les rend plus compactes et rapides à transmettre.
- Les échanges se font via des trames spécifiques comme `HEADERS` et `DATA`.

#### Exemple :
Une image PNG est transférée plus efficacement grâce à l'encodage binaire.

## Les Améliorations Apportées par HTTP/2

1. **Multiplexage** : Plusieurs requêtes peuvent être envoyées simultanément sur une même connexion, éliminant les délais d'attente.
2. **Compression des en-têtes** : Réduit la taille des données envoyées, accélérant ainsi la communication.
3. **Priorisation** : Permet de traiter certaines requêtes en priorité pour une meilleure réactivité.

## En Pratique

HTTP/2 transforme la communication réseau en la rendant plus rapide et fluide. Les améliorations notables incluent :
- Réduction des délais grâce au multiplexage.
- Transmission optimisée avec la compression des données.
- Priorisation des requêtes pour un traitement plus intelligent.


## En Résumé

Cette analyse met en lumière les différences majeures entre **HTTP/1.1** et **HTTP/2** :
- HTTP/1.1 repose sur des mécanismes simples pour les requêtes et réponses.
- HTTP/2, avec ses nouvelles fonctionnalités comme le multiplexage et la compression, rend les échanges plus efficaces.

HTTP/2 est une avancée significative qui améliore la vitesse et la fluidité des communications sur le web.

Fait avec l'aide de chatGPT