# TP4 — Sécurité web : SQL Injection & XSS (OWASP Juice Shop)

## Mission 1 — Connexion admin sans mot de passe

J'ai intercepté la requête de connexion avec Burp Suite et modifié le champ email pour y injecter du SQL : `admin@juice-sh.op'--`. L'apostrophe casse la requête SQL du serveur, et `--` commente tout ce qui suit, donc la vérification du mot de passe n'a jamais lieu. Le serveur m'a répondu avec le compte admin (`umail: admin@juice-sh.op`), et j'ai pu accéder à `/#/administration`.

**Défense :** utiliser des requêtes paramétrées, pour que la saisie de l'utilisateur soit toujours traitée comme une donnée et jamais comme du code SQL.

Requête de connexion normale interceptée
<img width="1040" height="933" alt="mission1-1" src="https://github.com/user-attachments/assets/0ff8a1cd-d54d-4a8f-8769-cd4ba8d5327b" />

Requête modifiée avec l'injection et réponse umail admin
<img width="1040" height="933" alt="mission1-2" src="https://github.com/user-attachments/assets/ea1c828f-3fbd-4e75-9063-9a3cbd9d30fd" />

Page d'administration accessible après connexion
<img width="1040" height="933" alt="mission1-3" src="https://github.com/user-attachments/assets/fdf40167-ece2-48c8-b3a5-73e06be5bcb8" />


## Mission 2 — Extraire des données via UNION SELECT

J'ai utilisé le champ de recherche de produits pour injecter du SQL. D'abord, une apostrophe seule (`apple'`) a provoqué une erreur SQL qui m'a révélé la requête complète du serveur. Ensuite, avec `ORDER BY`, j'ai testé différents nombres de colonnes jusqu'à trouver la limite exacte : la table `Products` a 10 colonnes (`ORDER BY 10` fonctionne, `ORDER BY 11` donne une erreur).

Avec cette information, j'ai construit un `UNION SELECT` pour faire apparaître des données de la table `Users` à la place des résultats de recherche normaux, et j'ai obtenu la liste des emails et mots de passe hachés de tous les utilisateurs de la boutique.

**Défense :** la même qu'en Mission 1 (requêtes paramétrées), et en plus des messages d'erreur qui ne révèlent jamais la structure interne de la base de données.

Erreur SQL révélant la requête complète avec apple'
<img width="1010" height="966" alt="mission2-1" src="https://github.com/user-attachments/assets/85628cda-1811-4979-9b5b-174cadeeb035" />

ORDER BY 10 réussi (200 OK)
<img width="1010" height="966" alt="mission2-2" src="https://github.com/user-attachments/assets/74af3480-7030-484d-bcc3-cf4f8013e0f3" />

ORDER BY 11 en erreur (hors limite)
<img width="1010" height="966" alt="mission2-3" src="https://github.com/user-attachments/assets/f008e77b-49ac-4f60-a304-88bcbf99d841" />

UNION SELECT montrant la correspondance des colonnes
<img width="1010" height="966" alt="mission2-4" src="https://github.com/user-attachments/assets/e6cbe102-1dd0-424d-bce7-91a7e8f953c9" />

UNION SELECT final avec les emails et mots de passe extraits
<img width="1010" height="966" alt="mission2-5" src="https://github.com/user-attachments/assets/4bad5726-b00f-48b0-a7da-8981153873e9" />


## Mission 3 — XSS (partie DOM XSS réalisée)

J'ai tapé `<iframe src="javascript:alert('xss')">` dans la barre de recherche, et une pop-up JavaScript s'est affichée. Cela prouve qu'une donnée que je saisis moi-même peut être réinjectée telle quelle dans la page et exécutée comme du code par le navigateur, sans aucune vérification.

**Défense :** encoder la sortie selon le contexte (HTML, attribut, JavaScript), pour que le texte saisi reste toujours du texte affiché et jamais du code exécuté.

Pop-up "xss" affichée après la recherche
<img width="1010" height="966" alt="mission3-1" src="https://github.com/user-attachments/assets/bb4bae52-3402-419a-ad90-b40ec95b8386" />


