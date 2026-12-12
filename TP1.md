# TP1 — OSINT : ACME-BE

Pour ce TP, on devait faire de la reconnaissance (OSINT) sur une fausse entreprise, ACME-BE, 
pour comprendre comment un fraudeur rassemble des informations avant une attaque de phishing, 
sans jamais rien pirater.

[fiche_TP1](https://github.com/oumou004/Tp-Secu/wiki/fiche_tp1)
## Mission 0 — Lancer la cible

J'ai cloné le dépôt du cours puis lancé le site ACME-BE en local avec Docker (`docker compose up -d` 
dans le dossier `TP1-osint/cible`), accessible sur `http://localhost:8080`.

## Mission 1 — La vitrine (flags 1 et 2)

En regardant le code source de la page d'accueil, j'ai trouvé un commentaire HTML oublié 
par erreur qui contient un flag et qui révèle l'existence d'un dossier caché `/interne-old/`.


<img width="1456" height="695" alt="mission1-1" src="https://github.com/user-attachments/assets/3377ba73-d230-460e-a1e8-4ea2bae71bf2" />


En visitant ce dossier, j'ai trouvé un deuxième flag et des informations très sensibles : le nom 
de l'administrateur système, le fait que le webmail et le VPN utilisent les mêmes identifiants que 
la session Windows, et que la double authentification (MFA) n'est pas encore activée.


<img width="1200" height="683" alt="mission1-2" src="https://github.com/user-attachments/assets/a3ad1b63-fdd9-4b7e-a0a8-18bc2f5c1c56" />


**Défense** : ce dossier n'était protégé que par une mention dans `robots.txt`, qui n'est qu'une 
indication pour les moteurs de recherche et pas une vraie protection d'accès. Il faudrait soit 
supprimer ce dossier, soit le protéger par une authentification réelle.

## Mission 2 — Les fichiers parlent (flags 3, 4, 9)

La page d'accueil pointait vers une médiathèque (`/files/`), qui s'est révélée être un dossier 
avec listing ouvert (autoindex), listant tous les fichiers publics de l'entreprise.


<img width="1920" height="1080" alt="mission2-1" src="https://github.com/user-attachments/assets/3860baae-2864-46d1-9c37-82f17a1c544f" />


En analysant les métadonnées de ces fichiers avec `exiftool`, j'ai trouvé plusieurs flags et des 
informations cachées : la position GPS du siège dans une photo prise avec un iPhone 13, et l'auteur 
réel de plusieurs documents (révélant par exemple le nom d'utilisateur Windows de l'administrateur).


<img width="1920" height="1080" alt="mission2-2" src="https://github.com/user-attachments/assets/78275525-549c-4f0c-b0a0-33ae8c732c56" />


**Défense** : il faudrait nettoyer les métadonnées des fichiers avant publication (avec un outil 
comme `mat2`) et désactiver le listing automatique des dossiers sur le serveur web.

## Mission 3 — Les fichiers qui mentent (flags 6, 7, 8)

Trois fichiers n'étaient pas ce qu'ils semblaient être. Un fichier texte contenait une chaîne 
encodée en base64 (pas chiffrée, juste encodée — donc lisible par n'importe qui qui sait la décoder). 
Une image carrée noire et blanche était en fait un QR code, que j'ai scanné et qui donnait les 
identifiants Wi-Fi invités de l'entreprise.


<img width="1920" height="1080" alt="mission3-1" src="https://github.com/user-attachments/assets/96b0181c-78d7-4220-a818-795b8903b449" />


**Défense** : encoder une information (base64) n'est pas la chiffrer — ça ne protège rien, c'est 
juste un format de transport. Il ne faut jamais se fier à l'extension ou l'apparence d'un fichier 
pour juger de son contenu réel.

## Mission 4 — ephec.be vu de l'extérieur

En appliquant la même démarche sur le vrai domaine public de l'école (en lecture seule, sans jamais 
se connecter à ses serveurs), j'ai utilisé whois et dig pour voir que la messagerie est hébergée sur 
Microsoft 365, crt.sh pour lister des sous-domaines intéressants (comme un sous-domaine d'administration 
Moodle ou un environnement de développement), la Wayback Machine pour comparer d'anciennes versions du 
site, et des Google dorks pour retrouver des PDF publics indexés.

**Défense** : même sans rien pirater, une entreprise ou une école expose beaucoup d'informations via 
ses enregistrements DNS, ses certificats et les moteurs de recherche — il faut en avoir conscience 
avant de les rendre publics.

## Mission 5 — Le profil de la cible

En rassemblant toutes les informations trouvées (qui dirige, qui paie les factures, le format des 
e-mails, les absences du dirigeant, les détails internes trouvés dans la fuite), j'ai construit le 
profil complet qu'un fraudeur utiliserait pour préparer une fraude au CEO crédible contre ACME-BE.