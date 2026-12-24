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


#  Mission 2 — Choisir les parades d'un incident réel (Colonial Pipeline)

## Le contexte de l'attaque

En mai 2021, Colonial Pipeline — un des plus grands oléoducs de carburant des États-Unis — est frappé par le ransomware **DarkSide**. Les attaquants sont entrés par un **compte VPN qui ne servait plus**, avec un **mot de passe compromis**, et **sans authentification à deux facteurs (MFA)**. Une fois à l'intérieur, ils ont **chiffré l'informatique de gestion**. Par précaution, l'entreprise a arrêté l'oléoduc pendant 5 jours et payé une rançon d'environ 4,4 millions de dollars.

## Étape 1 — Mes 4 parades

Voici 4 parades (protections) qui auraient arrêté ou ralenti l'attaque, réparties dans plusieurs tactiques D3FEND.

**Parade 1 — Authentification à deux facteurs (MFA)**
- **Tactique : Harden** (rendre l'attaque plus dure, avant qu'elle arrive)
- **Étape cassée : l'entrée.** Même avec le mot de passe volé, le pirate aurait eu besoin d'un deuxième facteur (un code sur le téléphone du vrai employé) pour se connecter au VPN. Il ne l'avait pas, donc il n'entre pas.

**Parade 2 — Supprimer / désactiver les comptes inutilisés**
- **Tactique : Harden**
- **Étape cassée : l'entrée.** Le compte VPN "ne servait plus". S'il avait été supprimé ou désactivé quand on a arrêté de l'utiliser, il n'y aurait eu aucune porte où entrer, même avec le bon mot de passe.

**Parade 3 — Cloisonner le réseau (séparer la gestion et l'industriel)**
- **Tactique : Isolate** (limiter ce que l'attaque atteint)
- **Étape cassée : la propagation.** Une fois entré, le ransomware a pu toucher toute l'informatique. Avec un réseau découpé en zones étanches, le pirate serait resté coincé dans une petite partie au lieu de tout atteindre.

**Parade 4 — Détecter les connexions anormales**
- **Tactique : Detect** (voir l'attaque)
- **Étape cassée : l'accès discret.** Une connexion VPN depuis un vieux compte inutilisé est anormale. Un outil de surveillance l'aurait repérée et aurait alerté, pour réagir avant le chiffrement.

### La parade qui, à elle seule, aurait bloqué l'entrée

**La MFA.** C'est la réponse à la question "qu'est-ce qui aurait rendu le mot de passe volé inutile ?". Avec la MFA, connaître le mot de passe ne suffit plus : il faut aussi le deuxième facteur, que le pirate n'a pas. L'entrée est bloquée dès le départ.

## Étape 2 — Comparaison avec l'analyse de MITRE

J'ai ouvert le graphe officiel de MITRE (page D3FEND for OT → « Colonial Pipeline Incident »). La ligne rose représente le déroulé de l'attaque (vol d'identifiants → mot de passe compromis → accès VPN / External Remote Services → fichier malveillant → chiffrement → arrêt de l'oléoduc). Les cases bleues sont les parades.


<img width="1721" height="897" alt="mission2-1-graphe-mitre" src="https://github.com/user-attachments/assets/4d94fb1c-389d-478c-8f0b-69f8512867fe" />


**Lesquelles de mes parades sont dans le graphe de MITRE ?**
- MFA → oui, case « Multi-factor Authentication », reliée au compte utilisateur.
- Supprimer / désactiver les comptes inutilisés → oui (équivalent), case « Account Locking ».
- Détecter les connexions anormales → oui, case « Administrative Network Activity Analysis ».
- Cloisonner le réseau → présent mais formulé autrement : « Kernel-based Process Isolation » et « Directional Network Link » (séparation IT / OT).

Mes 4 parades sont donc toutes présentes, ou avec un équivalent très proche.

**Laquelle de MITRE m'a échappé ?**
« **Executable Allowlisting** » (liste blanche d'exécutables) : seuls les programmes approuvés à l'avance peuvent s'exécuter. Le fichier du ransomware n'étant pas dans la liste, il n'aurait pas pu se lancer, donc pas de chiffrement. Je ne l'avais pas proposée.

**Laquelle des miennes est formulée différemment chez MITRE ?**
Mon « cloisonnement réseau ». MITRE ne met pas de case « segmentation » classique, mais exprime l'isolation autrement (isolation des processus, lien réseau à sens unique). Mon idée reste valable : c'est le même objectif (empêcher la propagation), avec un vocabulaire différent.