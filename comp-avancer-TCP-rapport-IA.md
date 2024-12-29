## IA: Perplexity
## prompte

Donne moi un un résumé expliquant le protocole TCP avec 

Les mécanismes mis en oeuvre pour garantir la fiabilité de la transmission

Les mécanismes de contrôle de congestion


## Réponse

Voici une synthèse sur les mécanismes avancés de TCP pour garantir la fiabilité de la transmission et le contrôle de congestion :

### Mécanismes de fiabilité de TCP

TCP met en œuvre plusieurs mécanismes sophistiqués pour assurer une transmission fiable des données sur un réseau IP non fiable :

### Numérotation et acquittement des segments
Chaque octet transmis est numéroté séquentiellement. Le récepteur envoie des acquittements (ACK) pour confirmer la bonne réception des données. Cela permet de détecter les pertes et les doublons [1](https://totozhang.github.io/2016-01-03-tcp-reliable-communication/).

### Détection et retransmission des pertes
Si l'émetteur ne reçoit pas d'ACK pour un segment dans un certain délai, il considère que le segment est perdu et le retransmet. TCP utilise également un mécanisme de "fast retransmit" basé sur la réception de 3 ACK dupliqués [2](https://en.wikipedia.org/wiki/Fast_retransmit).

### Contrôle d'intégrité
Un checksum est calculé sur chaque segment TCP pour détecter d'éventuelles corruptions. Les segments corrompus sont simplement ignorés par le récepteur[4](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=2512&context=cstech)
.
Réordonnancement
Les numéros de séquence permettent au récepteur de réordonner correctement les segments reçus dans le désordre[1](https://totozhang.github.io/2016-01-03-tcp-reliable-communication/).

### Mécanismes de contrôle de congestion
Pour éviter la congestion du réseau, TCP ajuste dynamiquement son débit d'émission :

### Slow Start
Au début de la connexion, la fenêtre de congestion (cwnd) est initialisée à une petite valeur. Elle est ensuite augmentée exponentiellement à chaque RTT jusqu'à atteindre un seuil [2](https://en.wikipedia.org/wiki/Fast_retransmit).

### Congestion Avoidance
Une fois le seuil atteint, cwnd est augmentée linéairement (+1 par RTT). En cas de perte, cwnd est divisée par [2](https://en.wikipedia.org/wiki/Fast_retransmit) [2](https://en.wikipedia.org/wiki/Fast_retransmit) [4](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=2512&context=cstech).

### Fast Recovery
Après une perte détectée par 3 ACK dupliqués, cwnd est réduite de moitié mais la transmission continue à un débit réduit [2](https://en.wikipedia.org/wiki/Fast_retransmit).

### Variantes
Différentes variantes de TCP (Tahoe, Reno, NewReno, SACK, etc.) implémentent ces mécanismes de manière légèrement différente pour améliorer les performances[3](http://www.ajbasweb.com/old/ajbas/2011/December-2011/1345-1352.pdf) [4](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=2512&context=cstech). 
Ces mécanismes permettent à TCP de s'adapter dynamiquement aux conditions du réseau pour maximiser le débit tout en évitant la congestion. Ils assurent une transmission fiable et efficace des données sur Internet.

## Suite
J'ai fais des modifs par la suite en me servant des référence donné par l'IA et cela m'a permis de passer la malédiction de la page blanche