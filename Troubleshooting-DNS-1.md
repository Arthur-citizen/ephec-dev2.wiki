# Situation 1
## identification du problème
Après avoir démarré les différents serveurs (dhcp: `dhcpd`, resolveur: `named -g`, SOA: `named -g`), ensuite, depuis le poste de direction, je `ping 1.1.1.1` sans problème mais`ping www.google.com`, `ping www.woodytoys.lab` et `ping mail.woodytoys.lab` affiche l'erreur **Temporary failure in name resolution**. Cela indique un problème dans la résolution DNS de la zone interne et externe depuis le poste de direction.

![image](https://github.com/user-attachments/assets/61e3676e-0ee9-4781-b087-38c927faf6dd)

## Collecte des symptômes
### Wireshark
wireshark entre le résolveur et le switch

![392429179-5534f7c3-a84e-4376-afe2-6c0a1fc5af8a](https://github.com/user-attachments/assets/092c5355-ec40-4a32-960d-bef07ba4c576)

Le ping est lancé et est **REFUSED**
### Logs du resolver

![image](https://github.com/user-attachments/assets/37cfc3e0-71c1-4d5c-b61c-0db562f27f0f)

L'erreur affiché est: **allow-query-cache did not match**
## Description du problème

L'erreur provient du fichier de configuration de `named.conf`.
Elle est présente dans la section allow-recursion, le premier réseau (`192.168.1.0/24`) n'est pas correct 

![image](https://github.com/user-attachments/assets/78bfb6c8-1c2c-4099-997a-87e67fd02cba)

## Proposition de solution
Pour résoudre le problème il faut changer le réseau à `192.168.0.0/24`
![image](https://github.com/user-attachments/assets/318a7482-028b-4975-a308-95b0eee6123c)


On peut finalement vérifier si le problème est résolut grâce à un ping depuis la direction.
![image](https://github.com/user-attachments/assets/7813ea16-1c81-465f-b620-72183ecd916f)
