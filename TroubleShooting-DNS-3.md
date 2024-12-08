# Situation 1
## Identification du problème
Après avoir démarré les différents serveurs (dhcp:`dhcpd`, resolveur:`named -g`, SOA:`named -g`), ensuite, depuis le poste de direction, je `ping 1.1.1.1` et `ping www.google.com` sans problème mais `ping www.woodytoys.lab` et `ping mail.woodytoys.lab` affiche l'erreur **NAME OR SERVICE NOT KNOW**. Cela indique un problème possible dans la résolution DNS de la zone `woodytoys.lab` depuis le poste de direction.

![image](https://github.com/user-attachments/assets/a9964b6c-24bf-4096-972e-0fe52b06e770)

## Collecte des symptômes
### Wireshark
trace entre le switch et le résolveur.
![image](https://github.com/user-attachments/assets/9fa9f97e-6ea3-46a4-9eea-fa3ddef62459)

- Requêtes DNS échouées: les adresses ip `192.168.0.10` et `192..168.0.2` envoient les requêtes pour résoudre ´www.woodytoys.lab´ et ´mail.woodytoys.lab´. La réponse est **NO SUCH NAME**. Le DNS ne reconnaît pas ces domaines.
- Il est possible que la zone woodytoys.lab soit mal configurée ou inaccessible.

### Logs du résolveur

log du resolveur
![image](https://github.com/user-attachments/assets/f2cd97b4-276d-4876-bd80-ca65d7b00967)

![image](https://github.com/user-attachments/assets/ad59169f-4959-4026-8a05-210d89d5c846)
-on peut voir **NETWORK UNREACHABLE RESOLVING**


## Description du problème
La configuration de `named.conf` du résolveur est incomplète. Les zones du domaines `woodytoys.lab` ne sont pas définies. 
![image](https://github.com/user-attachments/assets/ae53831c-5a9f-4be1-8c74-791d07973ac4)

## Proposition de solution
rajouter les zones ´woodytoys.lab´ et `0.168.192.in-addr.arpa` dans `named.conf`.
![392569793-87a4d3e8-0e8c-4299-aa62-b9ac97d517ed](https://github.com/user-attachments/assets/46d5d3d7-3e31-44d1-874f-588d4a675336)

vérification de la solution

![image](https://github.com/user-attachments/assets/3dd90cbd-b5f4-429f-936a-50414d082f48)


