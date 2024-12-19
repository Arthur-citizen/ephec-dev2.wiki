# Analyse des protocoles TCP et UDP

## Caractéristiques des protocoles TCP et UDP

### **TCP (Transmission Control Protocol)**
- **Orienté connexion** : Nécessite un établissement préalable de connexion via un processus en trois étapes (Three-Way Handshake).
- **Fiabilité** : Garantit que toutes les données sont reçues dans l’ordre et sans erreur grâce à des mécanismes de retransmission.
- **En mode flux d’octets** : Les données sont envoyées de manière continue sans structure de message spécifique.
- **Adapté aux usages critiques** : Exemples : HTTP/HTTPS (pages web), SMTP/POP/IMAP (courriers électroniques), FTP (transferts de fichiers).

### **TLS (Transport Layer Security)**
- Une surcouche sécurisé sur le protocol TCP 
- Transmet les data

### **UDP (User Datagram Protocol)**
- **Sans connexion** : Envoi direct de datagrammes sans établissement de connexion préalable.
- **Non fiable** : Aucune garantie de livraison ou d’ordre, mais chaque datagramme inclut un checksum pour la détection d’erreurs.
- **Rapidité** : Idéal pour les applications en temps réel où quelques pertes de données sont acceptables, comme la visioconférence, les jeux en ligne, et les requêtes DNS.

---

## En-têtes des protocoles

### **En-tête TCP**
- Plus complexe avec des champs pour assurer la fiabilité :
  - **Ports source et destination** : Identification des services.
  - **Numéro de séquence** : Ordre des données.
  - **Flags de contrôle** : Indiquent l’état de la connexion (SYN, ACK, FIN, etc.).
  - **Checksum** : Vérification de l’intégrité des données.

### **En-tête UDP**
- Minimaliste et rapide :
  - **Ports source et destination** : Identification des applications.
  - **Longueur et checksum** : Taille des données et contrôle d’intégrité.

---

## Déroulement des échanges
### **Session TCP**
![image](https://github.com/user-attachments/assets/bfde23cc-507a-48d9-8658-d30cb7c9247e)

1. **Établissement de connexion** :
   - SYN → SYN-ACK → ACK.
2. **Échange de données** :
   - Mécanismes de retransmission pour garantir la fiabilité.
3. **Fermeture de connexion** :
   - Utilisation des flags FIN/ACK pour une terminaison propre ou RST pour une coupure brutale.

Dans cette trace, 
- Un début de connexion est établit à la ligne 99
- Une fin de connexion à la ligne 124
- À la ligne 133 il y une perte de paquet détecté, une retransmission est demandé.

### **Transmission UDP**
![image](https://github.com/user-attachments/assets/e6d3e8dd-9bca-4754-a038-92535c41ec3a)

- Envoi de datagrammes indépendants sans contrôle d’ordre ou de réception.
- Dans cette trace il y des échanges de mon pc vers la box.
- Une demande de résolution pour wpad.fritz.box est émise pour détecter un fichier de configuration automatique de proxy.
- Une réponse est émise avec les résolution pour les adresse IPV4 et IPV6
- Une demande de résolution pour client.wns.windows.com: c'est un domaine lié aux services de notification push de Windows.
- Une réponse contenant le CNAME avec des adresses IPV4 et IPV6

---

## Différence entre TCP et UDP

| **Critères**       | **TCP**                              | **UDP**                       |
|---------------------|--------------------------------------|--------------------------------|
| **Connexion**       | Orienté connexion                   | Sans connexion                |
| **Fiabilité**       | Transmissions garanties             | Non fiable                    |
| **Délais**          | Plus longs (contrôle et retransmis.) | Très courts (aucun contrôle)  |
| **Exemples**        | HTTP, FTP, SSH                      | DNS, jeux vidéo, visioconf.   |

---

## Résumé

Cette analyse des protocoles TCP et UDP montre leurs forces respectives dans des contextes variés. TCP est conçu pour des transmissions fiables et ordonnées, tandis qu’UDP privilégie la rapidité et l’efficacité dans des environnements où les pertes de données sont acceptables.


Fais avec une aide de chatGPT
