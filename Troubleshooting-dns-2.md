# Situation 2
## Identification du problème
Après avoir démarré les différents serveurs (dhcp:dhcpd, resolveur:named -g, SOA:named -g), depuis le poste de direction, je `ping 1.1.1.1` et `ping www.google.com`, les deux aboutissent. Le dns externe fonctionne. par contre pour en interne `www.woodytoys.lab` et `mail.woodytoys.lab` échouent avec l'erreur **Name or service not known**. L'erreur provient probablement d'une erreur dans de configuration de la zone dns du serveur. 
![image](https://github.com/user-attachments/assets/d68ded3a-626e-4906-a0fc-600911d1f87c)
## Collecte des symptômes
### Wireshark
Wireshark entre résolveur et SOA
correspond au `ping mail.woodytoys.lab`
![392551901-a01e5355-d2bc-42af-af11-19e6d87e5e0e](https://github.com/user-attachments/assets/2b460ff6-cf2c-4c0a-842d-d4b3f63fcef7)

correspond au `ping www.woodytoys.lab`
![392552591-293aacb5-b94f-4c83-852f-171849c05f79](https://github.com/user-attachments/assets/7b896c61-e996-4891-aa59-a234435991aa)

- Requêtes DNS vers **mail.woodytoys.lab** :

> Le client (**192.168.0.11**) envoie plusieurs requêtes DNS pour résoudre l'adresse IP associée à **mail.woodytoys.lab**.
    
> Le serveur DNS (**192.168.0.2**) répond avec **No such name (NXDOMAIN)**, indiquant que l'enregistrement demandé n'existe pas.

- Erreur ICMP : Destination Unreachable :

> À plusieurs reprises, l'adresse **IP 192.168.0.3** envoie des messages **ICMP Destination Unreachable (Port unreachable)** à **192.168.0.2**.

> Cela signifie que la machine **192.168.0.2** a tenté de contacter **192.168.0.3** sur un port qui n'est pas ouvert ou sur lequel aucun service ne répond.

### Logs du resolver
Les log du résolveur dns montre **Timed out resolving** et **Network unreachable** dans les deux cas le résolveur n'obtient pas de réponse dans le délai de la part du dns SOA

![image](https://github.com/user-attachments/assets/38ef422b-c12e-4f54-98d9-5e21ebf1701a)

## Description du problème
Le serveur SOA(**192.168.0.3**) ne répond pas aux requêtes du résolveur (**192.168.0.2**). Le problème vient très probablement de la configuration du SOA.

![image](https://github.com/user-attachments/assets/946cd82c-4b2d-4c38-943f-b41147913056)

## Proposition de solution

Pour résoudre le problème il faut modifier le fichier named.conf du SOA dans la partie **listen-on** et **allow-query**.

Les ping fonctionne à nouveau

![392561084-d0727e2c-8e7e-4565-8548-b73964d86b07](https://github.com/user-attachments/assets/339f61ff-5580-405a-b877-27b7f3c5d115)
