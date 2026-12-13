# TP5 — Contrôle d'accès (OWASP Juice Shop)

Ce TP portait sur le contrôle d'accès : une fois connecté à une application, qu'est-ce qui empêche 
de voir ou faire ce qui ne nous appartient pas ? On a travaillé sur une instance OWASP Juice Shop 
en mode CTF (chaque faille exploitée affiche un flag).

## Mission 0 — Lancer la cible

J'ai lancé l'instance Juice Shop du TP5 avec `docker compose up -d` 
dans le dossier `TP5-web-owasp-2-controle-acces/ressources`, puis créé un compte client normal.

## Mission 1 — Regarder le panier d'un autre client (IDOR)

Après avoir ajouté un produit à mon panier, j'ai ouvert les DevTools du navigateur (Session Storage) 
et trouvé la valeur `bid` (l'identifiant de mon panier). En la changeant (6 → 5), l'application m'a 
affiché le panier d'un autre client sans rien vérifier.


<img width="1456" height="695" alt="mission1-1" src="https://github.com/user-attachments/assets/2c1e3543-064d-4779-8833-bc457a4776b2" />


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


<img width="1920" height="1080" alt="mission2-1" src="https://github.com/user-attachments/assets/2ad17b34-bbac-4356-8062-5530e201bd36" />


<img width="970" height="915" alt="mission2b-1" src="https://github.com/user-attachments/assets/986f7d52-6918-43fa-afcb-033039ac13ac" />


**Défense** : c'est du mass assignment. Le serveur ne doit jamais recopier en bloc tous les champs 
envoyés par le client. Un champ sensible comme `role` doit être fixé côté serveur, jamais lu depuis 
la requête — on utilise une liste blanche des champs acceptés à l'inscription.

## Mission 3 — Passer une commande qui vous enrichit

