# TP5 — Contrôle d'accès (OWASP Juice Shop)

Ce TP portait sur le contrôle d'accès : une fois connecté à une application, qu'est-ce qui empêche 
de voir ou faire ce qui ne nous appartient pas ? On a travaillé sur une instance OWASP Juice Shop 
en mode CTF (chaque faille exploitée affiche un flag).

## Mission 0 — Lancer la cible

J'ai lancé l'instance Juice Shop du TP5 (mode ctf, différent de celle du TP4) avec `docker compose up -d` 
dans le dossier `TP5-web-owasp-2-controle-acces/ressources`, puis créé un compte client normal.

## Mission 1 — Regarder le panier d'un autre client (IDOR)

Après avoir ajouté un produit à mon panier, j'ai ouvert les DevTools du navigateur (Session Storage) 
et trouvé la valeur `bid` (l'identifiant de mon panier). En la changeant (6 → 5), l'application m'a 
affiché le panier d'un autre client sans rien vérifier.


<img width="970" height="915" alt="mission1-1(1)" src="https://github.com/user-attachments/assets/c78934ce-197d-40aa-92f9-d6808de2de2e" />


**Défense** : c'est une IDOR (Insecure Direct Object Reference). Le serveur doit vérifier, à chaque 
requête, que l'objet demandé appartient bien à l'utilisateur connecté — un identifiant envoyé par 
le navigateur ne prouve rien.

## Mission 2 — Se connecter en administrateur (force brute)

L'application ne limite pas le nombre de tentatives de connexion (pas de rate limiting), et le mot 
de passe de l'admin est faible. J'ai utilisé `ffuf` pour tester automatiquement des milliers de mots 
de passe (liste rockyou) contre le compte `admin@juice-sh.op`, jusqu'à trouver le bon.

**Défense** : il faut cumuler plusieurs protections — politique de mot de passe robuste, limitation 
du nombre de tentatives (rate limiting), authentification à plusieurs facteurs (MFA), et ne jamais 
laisser de compte par défaut.

## Mission 2b — Se fabriquer son propre compte admin (mass assignment)

En créant un nouveau compte, j'ai intercepté la requête d'inscription avec Burp Suite et ajouté 
manuellement le champ `"role":"admin"` dans le corps JSON avant de la laisser passer. Le serveur 
a accepté ce champ sans le vérifier, et mon nouveau compte est devenu administrateur — avec accès 
à la page Administration et à la liste des utilisateurs enregistrés.


<img width="970" height="915" alt="mission2-1(1)" src="https://github.com/user-attachments/assets/085ad909-99d7-4dff-9adc-3684848b7998" />


<img width="970" height="915" alt="mission2b-1" src="https://github.com/user-attachments/assets/84ecaf61-dccd-4c87-9e3d-6f23cf668353" />


**Défense** : c'est du mass assignment. Le serveur ne doit jamais recopier en bloc tous les champs 
envoyés par le client. Un champ sensible comme `role` doit être fixé côté serveur, jamais lu depuis 
la requête — on utilise une liste blanche des champs acceptés à l'inscription.

## Mission 3 — Passer une commande qui vous enrichit

Après avoir ajouté un produit au panier, j'ai intercepté avec Burp Suite la requête qui modifie la 
quantité d'un article (`PUT /api/BasketItems/9`), envoyée dans Repeater. J'ai remplacé la quantité 
par `-100` et envoyé la requête : le serveur l'a acceptée sans broncher (`"status":"success"`).


<img width="987" height="664" alt="mission3-1(1)" src="https://github.com/user-attachments/assets/d879c80e-5341-4b06-ab18-a6d628393eb9" />


En retournant sur le site, l'icône du panier affichait déjà un nombre négatif d'articles.


<img width="961" height="253" alt="mission3-2" src="https://github.com/user-attachments/assets/c62017bc-5eac-483d-85c7-1001ab1d5787" />


En passant la commande, le total est devenu négatif et le flag s'est affiché : **Payback Time 
(Place an order that makes you rich.)**.


<img width="963" height="759" alt="mission3-3" src="https://github.com/user-attachments/assets/0a7c7f2a-3679-4d74-838f-b56ce91fef48" />


**Défense (A06 Insecure Design)** : l'application vérifie seulement que la quantité envoyée est un 
nombre, pas qu'elle a un sens métier. Il faut valider côté serveur que la quantité est positive et 
que le total final ne peut jamais être négatif. Ce n'est pas un oubli d'échappement, c'est un défaut 
de conception.