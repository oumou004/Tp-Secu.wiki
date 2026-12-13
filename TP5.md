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

Pas encore faite (manque de temps en séance) : il s'agit de modifier dans Burp la quantité d'un 
article en valeur négative pour obtenir un total de commande négatif, révélant une faille de 
logique métier (l'API ne vérifie pas que la quantité ou le total ont un sens).