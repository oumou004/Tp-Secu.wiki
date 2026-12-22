# TP7 · Mission 1 — Lire une capture réseau comme un défenseur


## Vérification du fichier avant de l'ouvrir

Avant d'ouvrir la capture, j'ai vérifié son empreinte SHA-256 avec le script fourni :

```
bash TP7-blueteam-detection-forensic/ressources/traces.sh
```

Le script m'a répondu `OK ... (empreinte vérifiée)`. Cela prouve que j'ai exactement le même fichier que celui attendu (un seul bit modifié changerait toute l'empreinte). Attention : cela prouve seulement que c'est le même fichier que celui qui a servi au calcul, pas qu'il vient de l'auteur d'origine — pour ça, il faudrait que l'empreinte vienne de l'auteur lui-même.

## Q1 — Quelles machines se parlent ? Laquelle a commencé ?

J'ai ouvert **Statistics > Conversations**, onglet **IPv4**.


<img width="1308" height="535" alt="mission1-1-conversation" src="https://github.com/user-attachments/assets/d19798f0-962d-497e-8972-a1bea59023b7" />


Il n'y a qu'une seule conversation dans toute la capture, entre deux machines :
- `172.16.0.8` → adresse **privée**, c'est une machine d'un réseau interne.
- `64.13.134.52` → adresse **publique**, une machine sur Internet.

C'est `172.16.0.8` qui a commencé : la conversation démarre à `Rel Start = 0.000000` (tout premier instant de la capture), et c'est elle qui envoie presque tout (1 994 paquets contre seulement 17 en retour). Toute l'activité dure `Duration = 23` secondes.

## Q2 — Que fait-elle ? (une phrase + preuve)

`172.16.0.8` réalise un **scan de ports** sur `64.13.134.52`.

Preuve : elle envoie un seul petit paquet (58 octets) vers énormément de ports différents, toujours depuis les mêmes ports source, et elle ne termine jamais la connexion, même quand un port répond. C'est le comportement typique d'un outil de scan automatisé (type Nmap), pas d'une navigation humaine.

## Q3 — Combien de ports différents, en combien de temps ?

J'ai ouvert **Statistics > Endpoints**, onglet **TCP**.


<img width="1032" height="743" alt="mission1-3-endpoints" src="https://github.com/user-attachments/assets/ac44914e-cd76-46a9-84d7-45f1eebd4e2e" />


L'onglet affiche **TCP · 1003**. En retirant les ports source de la machine attaquante (36050, 36051, 36061), il reste **1000 ports différents** scannés sur la cible. Ce chiffre rond correspond aux 1000 ports les plus courants testés par défaut par Nmap. Chaque port a été testé deux fois, soit 1994 connexions, le tout en **23 secondes**.


<img width="1333" height="743" alt="mission1-2-ports" src="https://github.com/user-attachments/assets/e69e09cf-61ef-4c12-bfb1-90cd91706dc4" />


On voit bien que les ports visés sont des services connus : 21 (FTP), 22 (SSH), 23 (Telnet), 25 (SMTP), 53 (DNS), 80 (HTTP), 443 (HTTPS), 3306 (MySQL)...

## Q4 — Lesquels répondent ? Que veut dire chaque réponse ?

Pour ne garder que les réponses de la cible, j'ai appliqué le filtre d'affichage :

```
ip.src==64.13.134.52
```


<img width="1032" height="743" alt="mission1-4-reponses" src="https://github.com/user-attachments/assets/d9fb3018-5b37-4a26-b624-006ff4bf96db" />


Sur ~2000 sollicitations, seulement 17 réponses. Trois cas :
- **`[SYN, ACK]`** = le port est **ouvert** (la machine écoute). Ports : **22, 53, 80**.
- **`[RST, ACK]`** = le port est **fermé** (personne n'écoute). Ports : **25, 70, 113, 31337**.
- **Aucune réponse** (tous les autres, ~993 ports) = le port est **filtré** : un pare-feu jette le paquet silencieusement.

Les lignes `[TCP Retransmission]` montrent que la cible renvoie plusieurs fois son "oui" (SYN-ACK) car l'attaquant ne finit jamais la poignée de main : il envoie le premier paquet, regarde la réponse, puis passe au suivant. C'est la signature d'un **scan SYN (« half-open »)**, le mode par défaut de Nmap.

## Q5 — Dans quelle tactique ATT&CK ?

Pour un scan de ports, deux tactiques sont possibles :
- **Reconnaissance** (*T1595 Active Scanning*) : l'attaquant sonde sa cible **depuis l'extérieur**, avant d'être entré.
- **Discovery** (*T1046 Network Service Discovery*) : l'attaquant est **déjà à l'intérieur** du réseau et explore autour de lui.

Ici c'est **Reconnaissance** : le scan part d'une machine (`172.16.0.8`) vers une machine qui n'est pas dans son réseau, sur Internet. L'attaquant n'est pas encore dans la place, il repère sa cible de l'extérieur.

## D3FEND — quelle parade ?

Sur le site D3FEND, dans **Offensive Lookup**, j'ai tapé la technique **T1595**.


<img width="1721" height="897" alt="mission1-5-d3fend" src="https://github.com/user-attachments/assets/c571dbae-42a9-4262-888d-3698be2c5a35" />


Résultat : *« There are no artifacts defined on this offensive technique »* — D3FEND ne propose **aucune parade automatique** pour cette technique.

C'est une **limite de D3FEND** à retenir : il relie une attaque à ses parades via des artefacts (un compte, un fichier, du trafic), et quand aucun artefact n'est défini, le lien automatique ne donne rien — même si, dans la réalité, un scan reste détectable.

Une parade qui aurait quand même **vu** ce scan existe dans la tactique **Detect** (analyse du trafic / des tentatives de connexion) : repérer ~2000 tentatives de connexion vers une même machine en 23 secondes, c'est anormal et ça déclenche une alerte.