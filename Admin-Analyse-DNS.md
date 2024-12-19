# Présentation sur le DNS

## Fonctionnement du DNS

Le DNS (Domain Name System) est un système essentiel à l’Internet, qui traduit des noms de domaine compréhensibles par les humains (comme **facebook.com**) en adresses IP nécessaires pour la communication entre machines.

### Étapes principales :
1. Un client envoie une requête pour résoudre un nom de domaine (par exemple, obtenir l’adresse IP de **facebook.com**).
2. Un serveur DNS récursif traite la requête en interrogeant d'autres serveurs DNS de manière hiérarchique (serveur racine, TLD, serveur autoritaire).
3. Le serveur récursif retourne l'adresse IP correspondante au client.

---

## Hiérarchie des noms de domaine

1. **Racine (.)** : Point de départ de la hiérarchie DNS, représenté implicitement dans toutes les requêtes.
2. **TLD (Top-Level Domain)** : Extensions comme .com, .org, ou .net.
3. **Domaines de second niveau** : Exemple : **facebook.com**.
4. **Sous-domaines** : Exemple : **marketplace.facebook.com**.

---

## Les rôles des serveurs DNS

- **Serveurs racines** : Fournissent les informations sur les serveurs TLD.
- **Serveurs TLD** : Responsables des domaines d’une extension spécifique (par ex., .com).
- **Serveurs autoritaires** : Fournissent les réponses finales, comme l'adresse IP associée à un domaine.
- **Serveurs récursifs** : Effectuent les recherches en cascade jusqu’à obtenir une réponse.

---

## Protocoles utilisés

1. **DNS sur UDP (port 53)** : Rapide, utilisé pour la majorité des requêtes.
2. **DNS sur TCP (port 53)** : Pour des transferts volumineux (comme les zones DNS).
3. **DNS over HTTPS (DoH)** et **DNS over TLS (DoT)** : Sécurisés pour protéger la vie privée.

---

## Analyse des échanges DNS (capture Wireshark)
![image](https://github.com/user-attachments/assets/a6c8fe9c-9121-47c7-909b-1712c8c8c80b)


### Description des échanges capturés
Cette capture Wireshark montre une résolution DNS effectuée pour le domaine **www.facebook.com**. Voici un résumé des échanges principaux :

1. **Requêtes initiales** :
   - Le client **fd00::6b4:feff:fe9a:****** envoie deux requêtes DNS :
     - Une pour le type **A** (adresse IPv4).
     - Une autre pour le type **AAAA** (adresse IPv6).

2. **Résolutions par CNAME** :
   - La réponse indique un enregistrement **CNAME** (alias) redirigeant **www.facebook.com** vers **star-mini.c10r.facebook.com**.
   - Cela signifie que le domaine demandé utilise un alias pour pointer vers un autre nom de domaine.

3. **Résolutions finales** :
   - Le serveur DNS retourne les adresses **A** (IPv4) et **AAAA** (IPv6) associées au domaine **star-mini.c10r.facebook.com** :
     - Adresse IPv4 : **179.60.195.36**
     - Adresse IPv6 : **2a03:2880:f121:83:face:b00c:25de**

4. **Requêtes supplémentaires** :
   - Le client effectue d'autres requêtes DNS pour des sous-domaines, par exemple **fp2e7a.wpc.phicdn.net**, probablement dans le cadre de ressources complémentaires nécessaires au chargement du site.

---

### Étapes principales des échanges DNS

1. **Requêtes DNS du client** :
   - Les deux requêtes envoyées sont standard (type A et type AAAA) pour résoudre le domaine **www.facebook.com**.

2. **Réponses DNS avec CNAME** :
   - Les réponses initiales ne fournissent pas directement les adresses IP mais indiquent un alias (CNAME) :
     - **www.facebook.com** → **star-mini.c10r.facebook.com**.

3. **Résolutions finales via les serveurs DNS** :
   - Les serveurs DNS fournissent ensuite les enregistrements suivants :
     - **Type A** (IPv4) : **179.60.195.36**.
     - **Type AAAA** (IPv6) : **2a03:2880:f121:83:face:b00c:25de**.

4. **Requêtes supplémentaires** :
   - Le client continue la résolution pour un autre domaine, **fp2e7a.wpc.phicdn.net**, avec des réponses similaires contenant les adresses IPv4 et IPv6.

---

### Explication des champs DNS dans la capture

- **ID (Identification)** : Chaque requête DNS est associée à un identifiant unique. Par exemple, les requêtes **0x5059** et **0x7371** concernent **www.facebook.com**.
- **Flags** :
  - `QR` : Indique si le paquet est une requête (0) ou une réponse (1).
  - `Opcode` : Détermine le type de requête (généralement standard, 0).
  - `RD` : La récursivité est demandée par le client.
  - `RA` : La récursivité est autorisée par le serveur.
- **Questions** : Contient les types demandés (A et AAAA pour IPv4 et IPv6).
- **Answers** :
  - Les réponses incluent les enregistrements CNAME, A, et AAAA.
  - **CNAME** : Redirection vers un autre domaine.
  - **A et AAAA** : Adresses IP pour les domaines.

---

### Protocoles impliqués

- **DNS sur UDP (port 53)** :
  - Utilisé pour la majorité des requêtes DNS car il est rapide et léger.
- **ARP (Address Resolution Protocol)** :
  - Visible au début de la capture pour résoudre les adresses MAC nécessaires avant d'envoyer les paquets DNS.

---

### Points clés observés

- Le domaine principal (**www.facebook.com**) utilise un alias (**CNAME**) pour pointer vers un autre domaine.
- Les adresses IP finales obtenues (A et AAAA) permettent au client de se connecter à **facebook.com**.
- Les résolutions successives montrent l'importance des enregistrements CNAME dans les architectures DNS modernes.

---

## Types d’enregistrements DNS visibles

1. **A** : Résolution vers une adresse IPv4 (ex., **179.60.195.36** pour le domaine **star-mini.c10r.facebook.com**).
2. **AAAA** : Résolution vers une adresse IPv6 (ex., **2a03:2880:f121:83:face:b00c:25de** pour le domaine **star-mini.c10r.facebook.com**).
3. **CNAME** : Alias qui redirige un domaine vers un autre (ex., **www.facebook.com** → **star-mini.c10r.facebook.com**).

---

## Protocoles visibles dans la capture

1. **DNS sur UDP (port 53)** : Utilisé pour la majorité des requêtes DNS, permettant une résolution rapide des noms de domaine.
2. **ARP (Address Resolution Protocol)** : Présent au début de la capture pour résoudre les adresses MAC nécessaires à la communication au niveau du réseau local.

---

## Différence entre Domaine et Zone DNS

### Domaine
- Représente un espace logique dans la hiérarchie DNS.
- Inclut tous les sous-domaines associés (par exemple, **facebook.com** inclut **www.facebook.com** et **star-mini.c10r.facebook.com**).

### Zone
- Une portion spécifique du domaine, déléguée à un serveur DNS.
- Par exemple, **facebook.com** peut être une zone, tandis qu’une sous-zone déléguée peut gérer des sous-domaines comme **c10r.facebook.com**.

---

## Résumé

Cette capture Wireshark illustre une résolution DNS où :

1. Les requêtes initiales recherchent les enregistrements A (IPv4) et AAAA (IPv6) pour **www.facebook.com**.
2. Les réponses DNS incluent un alias (CNAME) redirigeant vers **star-mini.c10r.facebook.com**.
3. Les adresses finales IPv4 (**179.60.195.36**) et IPv6 (**2a03:2880:f121:83:face:b00c:25de**) sont obtenues pour le domaine cible.
4. Les protocoles DNS sur UDP et ARP permettent de gérer les communications réseau et les résolutions nécessaires.

fait avec l'aide de chatGPT 