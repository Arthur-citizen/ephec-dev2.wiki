# Mécanismes de fiabilité de transmission TCP

TCP (Transmission Control Protocol) est conçu pour fournir une communication fiable, ordonnée et sans erreur entre les applications sur un réseau IP. Voici les principaux mécanismes mis en œuvre pour garantir cette fiabilité :

## 1. Numéros de séquence et acquittements
- TCP utilise des numéros de séquence pour suivre l'ordre des segments de données et des acquittements pour confirmer leur réception.
- Chaque octet transmis est numéroté, permettant au récepteur de remettre les données reçues dans l'ordre correct à l'application destinataire.

## 2. Somme de contrôle (Checksum)
- Une somme de contrôle est ajoutée à chaque segment TCP pour permettre la détection d'erreurs.
- Le récepteur peut ainsi vérifier l'intégrité des données reçues.

## 3. Retransmission des données perdues
- En cas de perte de segments, TCP utilise un mécanisme de retransmission.
- Si l'émetteur ne reçoit pas d'acquittement dans un délai imparti (timeout) ou s'il reçoit trois acquittements dupliqués consécutifs, il retransmet les segments non acquittés.

## 4. Fenêtre coulissante
- TCP emploie un mécanisme de fenêtre coulissante (sliding window) qui permet l'envoi d'un certain nombre d'octets sans attendre d'acquittement.
- Cela optimise le débit de la transmission.

# Mécanismes de contrôle de congestion TCP

Le contrôle de congestion vise à éviter la surcharge du réseau. TCP implémente plusieurs algorithmes pour gérer efficacement la congestion :

## 1. Slow Start
- Au début de la transmission, TCP utilise l'algorithme Slow Start. 
- La fenêtre de congestion (cwnd) commence à 1 segment et double à chaque RTT (Round-Trip Time) jusqu'à atteindre un seuil (ssthresh) ou jusqu'à la détection d'une congestion.

## 2. Congestion Avoidance
- Une fois le seuil atteint, TCP passe en mode Congestion Avoidance.
- La fenêtre de congestion augmente alors linéairement, s'incrémentant d'un segment par RTT.

## 3. Fast Retransmit et Fast Recovery
- En cas de réception de trois acquittements dupliqués, TCP active le Fast Retransmit.
- Le segment manquant est retransmis immédiatement sans attendre le timeout.
- **Fast Recovery** permet ensuite de maintenir un débit élevé pendant la phase de récupération.

## 4. Algorithme AIMD
- TCP utilise l'algorithme AIMD (Additive Increase, Multiplicative Decrease).
  - En l'absence de congestion, la fenêtre augmente de manière additive.
  - En cas de congestion détectée, elle est réduite de manière multiplicative (généralement divisée par deux).

Ces mécanismes travaillent de concert pour assurer une transmission fiable et efficace des données tout en s'adaptant aux conditions du réseau. TCP parvient ainsi à maintenir un équilibre entre performance et stabilité du réseau.

### Bibliographie:
- https://cours.zaretti.be/courses/networking/bases-des-reseaux/lessons/le-protocole-tcp/
- https://totozhang.github.io/2016-01-03-tcp-reliable-communication/
- https://www.avast.com/fr-fr/c-what-is-tcp-ip
- https://fr.wikipedia.org/wiki/Algorithme_TCP
- https://en.wikipedia.org/wiki/Fast_retransmit
- 

### Rapport utilisation de l'IA
https://github.com/Arthur-citizen/ephec-dev2/wiki/comp-avancer-TCP-rapport-IA