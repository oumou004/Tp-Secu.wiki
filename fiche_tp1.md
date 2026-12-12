# TP1 — Fiche de renseignement ACME-BE (Oumou Fofana)

## Trouvailles

| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 | Jean Lefevre — CEO | equipe.html | navigation | Volontaire |
| 2 | Sophie Maes — Responsable IT — s.maes@acme-be.example | equipe.html | navigation | Volontaire |
| 3 | Karim Haddad — Développeur — k.haddad@acme-be.example | equipe.html | navigation | Volontaire |
| 4 | Format e-mail : 1ère lettre prénom + "." + nom + @acme-be.example | equipe.html | navigation | Volontaire |
| 5 | Nadia Peeters — comptabilité, paiements traités chaque vendredi | contact.html | navigation | Volontaire |
| 6 | Adresse déduite du CEO : j.lefevre@acme-be.example | déduction du format trouvé | raisonnement | Déduite |
| 7 | Jean Lefevre absent du 17 au 20 nov (salon EuroElec, Munich), injoignable sauf e-mail | blog.html | navigation | Volontaire (mais exploitable) |
| 8 | Dossier caché /interne-old/ listé dans robots.txt | index.html (commentaire HTML) + robots.txt | Ctrl+U, lecture robots.txt | Fuite |
| 9 | M. Vandenberghe — administrateur système (absent de la page équipe officielle) | /interne-old/ | navigation dossier caché | Fuite |
| 10 | Webmail + VPN = mêmes identifiants que la session Windows, MFA pas encore actif | /interne-old/ | navigation dossier caché | Fuite |
| 11 | Mot de passe admin partagé, fixé par Vandenberghe lui-même | /interne-old/ | navigation dossier caché | Fuite |
| 12 | Siège ACME : GPS 50°40'9.84"N, 4°36'51.84"E (iPhone 13, Sophie Maes, 12/03/2025) | siege.jpg (EXIF) | exiftool | Fuite |
| 13 | procedure-vpn.docx créé/modifié par m.vandenberghe → confirme l'admin système absent du site | procedure-vpn.docx (métadonnées) | exiftool | Fuite |
| 14 | rapport-2025.pdf : auteur j.lefevre (identifiant système du CEO) | rapport-2025.pdf (métadonnées) | exiftool | Fuite |
| 15 | Note interne : base64 n'est pas une protection, juste de l'encodage | notes.txt | lecture + décodage base64 | Fuite |
| 16 | /files/ a potentiellement l'autoindex activé (à vérifier) | notes.txt (memo MV) | lecture | Fuite |
17	Autoindex activé sur /files/ → tout le dossier est listé publiquement	http://localhost:8080/files/	navigation directe	Fuite
| 18 | QR code Wi-Fi invités ACME-Guest, WPA | files/qr.png | zbarimg | Fuite |

<table>
<tr><td>19</td><td>Messagerie ephec.be hébergée sur Microsoft 365 (MX → ephec-be.mail.protection.outlook.com)</td><td>dig MX</td><td>dig ephec.be MX +short</td><td>Fuite (infrastructure)</td></tr>
<tr><td>20</td><td>SPF révèle des outils tiers utilisés par ephec.be : emailing (ymlp.com, monarobase.net, emailsignatures365.com), vérifications (Google, Adobe, Hotjar)</td><td>dig TXT</td><td>dig ephec.be TXT +short</td><td>Fuite (infrastructure)</td></tr>
<tr><td>21</td><td>Sous-domaines intéressants via crt.sh : moodleadmin.ephec.be, dev.ephec.be, wiki.ephec.be, ticket.ephec.be, ravada.ephec.be</td><td>crt.sh</td><td>recherche crt.sh?q=ephec.be</td><td>Fuite (infrastructure)</td></tr>
<tr><td>22</td><td>Documents PDF publics indexés par Google (plans de cours, fiches formation) sur ephec.be/sites/default/files/</td><td>Google dork site:ephec.be filetype:pdf</td><td>recherche Google</td><td>Fuite (indexation)</td></tr>
<tr><td>23</td><td>site:ephec.be intitle:"index of" révèle cedoc.ephec.be (catalogue du centre de documentation)</td><td>Google dork</td><td>recherche Google</td><td>Fuite (indexation)</td></tr>
<tr><td>24</td><td>site:ephec.be inurl:login — aucun résultat (pas de portail de connexion indexé par Google)</td><td>Google dork</td><td>recherche Google</td><td>Rien trouvé</td></tr>
</table>
## Flags

| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | ACME{html_source_oublie} | index.html | Ctrl+U, commentaire HTML laissé par erreur |
| 2 | ACME{robots_cache_le_backup} | /interne-old/ | robots.txt indiquait Disallow: /interne-old/, visite directe du dossier |
| 3 | ACME{exif_garde_tout} | siege.jpg, champ User Comment | exiftool siege.jpg |
| 4 | ACME{pdf_metadata_auteur} | rapport-2025.pdf, champ Keywords | exiftool rapport-2025.pdf |
|  | ACME{base64_facile_a_lire} | notes.txt | décodage base64 |
| (flag) | ACME{qr_code_scanne} | qr.png | zbarimg qr.png |

## Le kit du fraudeur
## Le profil de la cible

| Question du fraudeur | Votre réponse | Source |
|---|---|---|
| Qui dois-je convaincre de faire un virement ? | Nadia Peeters (comptabilité, traite les paiements chaque vendredi) | contact.html |
| Au nom de qui vais-je écrire ? | Jean Lefevre (CEO) — classique "fraude au CEO" | equipe.html |
| Quelle adresse e-mail vais-je imiter ? | j.lefevre@acme-be.example (déduite du format publié, jamais affichée telle quelle) | format trouvé sur equipe.html |
| Quand frapper ? | Pendant l'absence de Jean Lefevre (17-20 nov, salon EuroElec à Munich), injoignable sauf par e-mail | blog.html |
| Quels détails internes rendront mon message crédible (au moins 2) ? | 1) Mention de M. Vandenberghe comme admin système ; 2) webmail/VPN utilisent les mêmes identifiants que la session Windows, MFA pas encore actif | /interne-old/ |
| Par quel portail l'employé se connecte-t-il ? | Portail webmail interne, mentionné dans /interne-old/ (mêmes identifiants que la session Windows) | /interne-old/ |

Question : le maillon le plus facile à casser pour ACME, c'est la fuite de /interne-old/ — une simple erreur de config (dossier oublié, mal protégé par robots.txt au lieu d'un vrai contrôle d'accès) qui révèle à elle seule l'admin, les mots de passe partagés et l'absence de MFA. Plus facile à corriger qu'à changer les habitudes de tout le personnel.


## Réponses aux questions

**Mission 1 — Fuite volontaire vs fuite non volontaire :**
La page équipe et la page contact sont des publications volontaires : ACME contrôle ce qu'elle montre (noms, rôles, adresses e-mail). À l'inverse, /interne-old/ est une fuite : ce contenu n'était pas destiné à être public, mais il reste accessible car robots.txt ne fait qu'indiquer aux moteurs de recherche de ne pas l'indexer — ce n'est pas une protection technique. La différence compte car une fuite révèle des détails internes sensibles (mots de passe partagés, absence de MFA, identité d'un admin système) qui rendent une attaque bien plus crédible et dangereuse qu'une simple info publicitaire.
