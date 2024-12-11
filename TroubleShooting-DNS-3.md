# Situation 1
## Identification du problème
Après avoir démarré les différents serveurs (dhcp:`dhcpd`, resolveur:`named -g`, SOA:`named -g`), depuis le poste de direction, je `ping 1.1.1.1` et `ping www.google.com` sans problème mais `ping www.woodytoys.lab` et `ping mail.woodytoys.lab` affiche l'erreur **NAME OR SERVICE NOT KNOW**. Cela indique un problème possible dans la résolution DNS de la zone `woodytoys.lab` depuis le poste de direction.

![image](https://github.com/user-attachments/assets/a9964b6c-24bf-4096-972e-0fe52b06e770)

## Collecte des symptômes
### Wireshark
trace entre le switch et le résolveur.

![image](https://github.com/user-attachments/assets/ad9c860e-b85e-4301-b730-030141631c4c)

- Requêtes DNS échouées: les adresses ip `192.168.0.10` et `192..168.0.2` envoient les requêtes pour résoudre `www.woodytoys.lab` et `mail.woodytoys.lab`. La réponse est **NO SUCH NAME**. Le DNS ne reconnaît pas ces domaines en IPV4 ou IPV6.

- Manque de configuration des zones: Lors des tentatives de résolution, le serveur DNS semble rechercher les enregistrements en amont mais ne parvient pas à obtenir de réponse valide. Cela suggère que la zone woodytoys.lab n’est pas correctement configurée ou n’est pas accessible sur le serveur.

### Logs du résolveur

log du resolveur

![image](https://github.com/user-attachments/assets/5c443e45-4b80-4333-89b1-9341dbb05287)

- on peut voir **NETWORK UNREACHABLE RESOLVING** vers une adresse IPV6 d'un serveur root `2001:500:9f::42`, cela indique que la redirection du résolveur vers le SOA ne fonctionne pas, probablement dû à une mauvaise configuration de la zone.

## Description du problème
La configuration de `named.conf` du résolveur est incomplète. Les zones du domaines `woodytoys.lab` ne sont pas définies. 

![image](https://github.com/user-attachments/assets/ae53831c-5a9f-4be1-8c74-791d07973ac4)

## Proposition de solution
rajouter les zones `woodytoys.lab` et `0.168.192.in-addr.arpa` dans `named.conf` du résolveur

![392569793-87a4d3e8-0e8c-4299-aa62-b9ac97d517ed](https://github.com/user-attachments/assets/46d5d3d7-3e31-44d1-874f-588d4a675336)

## vérification de la solution

![image](https://github.com/user-attachments/assets/3dd90cbd-b5f4-429f-936a-50414d082f48)


