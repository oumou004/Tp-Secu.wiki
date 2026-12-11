# TP3 — Attaques réseau : ARP, DNS, TCP

## Exercice 1 — ARP Cache Poisoning + MITM Telnet

J'ai empoisonné le cache ARP de deux machines (A et B) en envoyant depuis l'attaquant (M) de faux paquets ARP associant l'adresse IP de chacune à l'adresse MAC de M. Résultat : le cache ARP de A, qui montrait la vraie MAC de B, affichait ensuite la MAC de M (et inversement pour B) — preuve que les deux machines croyaient parler directement entre elles alors que tout passait par M.

J'ai testé les 3 variantes : une requête ARP forgée (Task 1 A) et une réponse ARP non sollicitée (Task 1 B) fonctionnent toutes les deux, à condition qu'une entrée existe déjà dans le cache ciblé (sinon la machine ignore la réponse non sollicitée).

Avec les deux caches empoisonnés et l'IP forwarding activé sur M, j'ai intercepté une connexion Telnet entre A et B : le flux capturé (tcpdump) montrait en clair l'identifiant `seed` tapé par l'utilisateur, preuve que Telnet ne chiffre rien.

**Pourquoi ARP se laisse tromper :** le protocole fait confiance à n'importe quelle réponse reçue, sans authentification ni vérification que l'émetteur a bien le droit de répondre pour cette IP.

**Défense :** ARP statique/sécurisé (DAI - Dynamic ARP Inspection) sur les switches, et chiffrement du trafic applicatif (SSH au lieu de Telnet) pour que même interceptée, la donnée reste illisible.


<img width="663" height="566" alt="ex1-1" src="https://github.com/user-attachments/assets/6bb62fc2-2d76-401e-a7ce-7e8853ac6f68" />


<img width="1058" height="921" alt="ex1-2" src="https://github.com/user-attachments/assets/92f0ebc0-a4da-4bbd-bf6c-080e33140ffd" />


<img width="1058" height="921" alt="ex1-3" src="https://github.com/user-attachments/assets/3e56d8f2-dd5a-4af3-bf1c-a7a6fe8ab715" />


<img width="1058" height="921" alt="ex1-4" src="https://github.com/user-attachments/assets/59df46ca-6893-4ac4-8c3f-3da0603807c7" />


<img width="927" height="775" alt="ex1-5" src="https://github.com/user-attachments/assets/e8d5a4ee-c608-4760-8560-688e5de420f8" />


## Exercice 2 — DNS Cache Poisoning

J'ai lancé le script fourni sur l'attaquant, qui sniffe les requêtes DNS envoyées par le résolveur local et répond plus vite que le vrai serveur avec une adresse falsifiée. Résultat : `dig www.example.net @10.9.0.53` a renvoyé `10.0.2.5` au lieu de la vraie adresse, avec un flag `aa` anormal (le résolveur local n'est pas censé être autoritaire) et de faux enregistrements NS (`ns1.example.net` / `ns2.example.net`).

**Pourquoi DNS se laisse tromper :** une requête DNS classique n'est protégée que par un identifiant de transaction et un port source, tous deux devinables ou interceptables ; le premier à répondre avec les bonnes valeurs est accepté, qu'il soit légitime ou non.

**Défense :** DNSSEC (signature cryptographique des réponses), qui rend impossible de forger une réponse valide sans la clé privée du vrai domaine.

**Combien de temps la victime reste trompée :** tant que le TTL de l'entrée empoisonnée n'expire pas, et pour tous les noms sous le domaine touché par les faux enregistrements NS, pas seulement le nom demandé au départ.


<img width="787" height="791" alt="ex2-1" src="https://github.com/user-attachments/assets/8f5f6fac-9320-45f2-a5f4-ebd17523fb55" />


## Exercice 3 — SYN Flood (déni de service)

J'ai écrit un script Python/Scapy envoyant en boucle des paquets TCP SYN vers la victime, avec une adresse IP source aléatoire à chaque paquet (spoofing). Comme la victime répond à chaque SYN par un SYN-ACK et attend l'ACK final (qui ne viendra jamais, puisque l'adresse source est fausse), les connexions restent "à moitié ouvertes" (état `SYN_RECV`) jusqu'à saturer la file d'attente du serveur.

J'ai vérifié au préalable que la protection SYN cookies était désactivée sur la victime (`net.ipv4.tcp_syncookies = 0`), ce qui est fait exprès par le labo pour que l'attaque soit efficace, avec une file d'attente de 256 connexions (`net.ipv4.tcp_max_syn_backlog = 256`).

Avec un seul script lancé, j'ai observé jusqu'à 129 connexions simultanées en `SYN_RECV` sur la victime — un effet réel mais pas encore suffisant pour bloquer une vraie connexion, la file n'étant pas totalement saturée. En essayant de lancer plusieurs instances du script en parallèle pour augmenter le débit, ma VM (ressources limitées) a fini par saturer et devenir instable, ce qui m'a empêchée de pousser l'attaque jusqu'au blocage complet d'une connexion légitime. Je n'ai donc pas pu confirmer visuellement l'échec puis la réussite d'une connexion `user1 → victime` pendant/après l'arrêt du flood, faute de ressources machine suffisantes pour aller plus loin ce soir-là.

**Pourquoi le serveur est vulnérable dès le SYN :** TCP réserve de la mémoire pour chaque connexion dès la réception du premier SYN, avant même de savoir si le client va répondre — un attaquant exploite cette confiance en ne finissant jamais la poignée de main.

**Défense :** les SYN cookies, qui permettent au serveur de ne garder aucun état avant le dernier ACK (l'info nécessaire est encodée directement dans le numéro de séquence du SYN-ACK renvoyé), rendant le flood inefficace même avec de nombreuses fausses connexions.

**Pourquoi le labo désactive cette protection :** pour que l'effet du flood soit visible et mesurable pendant l'exercice — en conditions réelles (SYN cookies actifs), l'attaque demanderait un débit bien plus important pour avoir un effet similaire.

## Ce que les 3 attaques ont en commun

Dans les trois cas, le protocole fait confiance à une information qu'il ne peut pas vérifier (une adresse MAC annoncée, une réponse DNS qui arrive en premier, une adresse IP source dans un paquet SYN) sans authentification ni preuve d'identité. L'attaquant n'a pas besoin de casser un chiffrement : il profite simplement du fait que le protocole n'a jamais prévu de vérifier qui parle vraiment.