# Page admin (voyages et articles des pays)

> À mettre à jour à chaque modification de cette section. Pour tout ce qui concerne la **sécurité** de cette page (mots de passe, connexion), voir `docs/securite.md` en détail — ce fichier-ci reste focalisé sur le fonctionnement de l'outil.

## Fichiers concernés

- `admin/admin.php` — la page (formulaire d'ajout + liste "Voyages existants" avec suppression + éditeur d'article)
- `admin/admin.js` — logique côté navigateur (formulaire d'ajout, chargement de la liste, suppression)
- `admin/admin.css` — mise en page de la page admin
- `admin/save-voyage.php` — écrit un nouveau voyage côté serveur
- `admin/delete-voyage.php` — supprime un voyage (entrée + photos + son article) côté serveur
- `admin/admin-article.js` — éditeur d'article côté navigateur (voir ci-dessous)
- `admin/save-article.php`, `admin/delete-article.php` — créent / modifient / suppriment l'article d'un pays côté serveur
- `admin/common.php` — code partagé par les deux endpoints d'article (auth, réponses JSON, conversion WebP, écriture atomique)
- `admin/login.php`, `admin/auth.php`, `admin/config.php` *(non versionné)* — connexion et secrets (détails dans `docs/securite.md`)

## Comment ça marche

1. **Connexion** : `admin/login.php` demande un mot de passe, ouvre une session PHP si correct, redirige vers `admin.php`. Toute tentative d'accès à `admin.php`, `save-voyage.php` ou `delete-voyage.php` sans session valide est bloquée (`requireAdminAuth()` dans `auth.php`).
2. **Ajout** (`admin.php`) : pays, date de départ, durée, transport, coordonnées GPS, photo de couverture + 2 "moments forts" (titre, texte, photo chacun). L'id de la destination (`slug`, ex : `"Costa Rica"` → `"costa-rica"`) est calculé en direct à l'écriture du nom du pays, avec un avertissement si l'id existe déjà dans `data/voyages.json`. Validé côté navigateur (`admin.js`, retour immédiat) *et* côté serveur (`save-voyage.php`, la seule qui compte vraiment).
3. **Enregistrement** (`save-voyage.php`) : vérifie le mot de passe + la session, valide tous les champs, convertit les 3 photos en WebP (via GD ; copie le fichier tel quel si l'hébergement ne supporte pas la conversion), écrit les photos dans `assets/images/`, puis **ajoute** (sans jamais supprimer) le nouveau voyage à `data/voyages.json`.
4. **Suppression** : la section "Voyages existants" en haut de `admin.php` liste tous les voyages (chargés depuis `data/voyages.json` via `fetch`, comme pour l'aperçu d'id). Chaque voyage a un bouton "Supprimer" qui demande confirmation (`window.confirm`), puis envoie l'id + la clé d'accès à `delete-voyage.php`, qui retire l'entrée de `voyages.json` **et** supprime ses photos listées dans `photos` (pas en devinant un nom de fichier — lit les chemins réels). La liste se recharge automatiquement après un ajout ou une suppression réussie.
4b. **Modifier un voyage** (24 novembre) : chaque ligne de « Voyages existants » a un bouton « Modifier le voyage » (`admin-voyage.js` + `update-voyage.php`). Le formulaire s'ouvre rempli avec les valeurs actuelles : pays, année, durée, transport, coordonnées, texte du premier écran (vide = texte automatique « En 2026, 6 semaines en van. »), titres/textes des 2 moments forts, et les 3 photos (remplacées seulement si on en choisit une nouvelle). L'**id ne change jamais** (il sert au lien vers l'article et au dossier de photos) : renommer le pays ne casse rien. Une photo remplacée reçoit un nouveau nom de fichier (sinon le navigateur garde l'ancienne en cache) et l'ancienne est supprimée si plus personne ne l'utilise. Les champs non gérés (ex : `"article": true`) sont conservés. Une valeur absente de la liste de transport (ex : « À COMPLÉTER ») est gardée telle quelle jusqu'à ce qu'on la change.
5. **Articles des pays** (13 novembre) : chaque ligne de « Voyages existants » a un bouton « Créer l'article » (ou « Modifier l'article » + lien « Voir » si l'article existe). Il ouvre un panneau avec : titre, texte d'intro, photo du haut de page, galerie (3 photos minimum, sans maximum, avec une zone où l'on peut glisser plusieurs photos ou un dossier entier — 24 novembre), et des blocs texte + photo (0 à 20). Chaque liste a des boutons ↑ ↓ ✕ pour réordonner / retirer, et un bouton pour ajouter. Un compteur indique le nombre total de photos par rapport au minimum du cahier des charges (8).
   - **Modifier** : l'article existant est rechargé ; une photo « actuelle » est conservée sauf si on choisit un autre fichier pour la remplacer.
   - **Enregistrer** : le navigateur réduit d'abord chaque *nouvelle* photo (2000 px max, 3000 px pour le hero, WebP qualité 90 — sinon 15 photos de téléphone dépasseraient la limite d'envoi du serveur), puis envoie tout en une requête à `save-article.php` : le texte en JSON (`payload`) + les nouvelles photos (`photo_s0`, `photo_s1`…). Le PHP valide tout, convertit les photos en WebP (1600 px de large max, 2400 px pour le hero, qualité 90), écrit `data/articles/<id>.json`, ajoute `"article": true` au voyage, puis **supprime les anciennes photos devenues inutiles** (photo remplacée, retirée, bloc supprimé).
   - **Supprimer l'article** (`delete-article.php`) retire le JSON, le dossier de photos et le drapeau `article` ; le voyage est conservé. Supprimer un *voyage* supprime aussi son article.
   - Détail de la page publique : `docs/pays.md`.

## Historique / ce qu'on a fait

- **30 septembre** : première version, utilisant l'API File System Access du navigateur (Chrome uniquement, écriture directe sur le disque local) — fonctionnait seulement en local, jamais une fois le site hébergé.
- **30 septembre** : remplacée par un vrai backend PHP (`save-voyage.php`), qui fonctionne sur n'importe quel hébergement PHP classique, dans n'importe quel navigateur.
- **6 octobre** : la page est devenue accessible publiquement (lien dans le footer du site) → tout un travail de sécurisation, détaillé dans `docs/securite.md` (clé d'accès → tentative Apache échouée → Basic Auth PHP → page de connexion par session, solution actuelle).
- **6 octobre** : bug "Unexpected end of JSON input" lors de l'enregistrement — causé par une erreur de syntaxe PHP (`const` avec un appel de fonction), introduite pendant la sécurisation. Trouvée grâce à un test avec un vrai interpréteur PHP local (MAMP) plutôt qu'en devinant. Détail complet dans `docs/securite.md`.
- **29 octobre** : **suppression de voyage ajoutée**. Nouvelle section "Voyages existants" dans `admin.php` (liste + bouton "Supprimer" par voyage) et nouvel endpoint `admin/delete-voyage.php`, même structure que `save-voyage.php` (auth, filet de sécurité JSON, clé d'accès). Testé de bout en bout (connexion, liste, suppression réussie, clé manquante, clé invalide) sur une copie isolée du projet avant tout déploiement, pour ne jamais risquer les vraies données pendant les tests.
- **12 novembre** : `save-voyage.php` redimensionne les photos envoyées à 1200 px de large maximum avant la conversion WebP (`imagescale`). Une photo de téléphone de 4000 px passe ainsi de plusieurs centaines de Ko à quelques dizaines, sans différence visible sur le site. Les photos déjà plus petites ne sont pas touchées. Testé sur une copie isolée du projet.
- **13 novembre** : **éditeur d'articles ajouté** (voir point 5 ci-dessus). Testé de bout en bout sur une copie isolée avec un vrai PHP 8.3 (`php -S`) et Playwright : création, modification (retirer / remplacer / réordonner), nettoyage des photos orphelines, suppression d'article, suppression de voyage en cascade, session absente, mauvaise clé, id piégé (`../data`), chemin de photo piégé (`../../data/voyages.json`), fichier qui n'est pas une image, envoi trop lourd (message clair au lieu d'une réponse vide), textes manquants, galerie hors limites.
- **13 novembre** : le champ « Date de départ » est remplacé par « Année du voyage » (nombre entre 1900 et 2100, validé dans le navigateur et dans `save-voyage.php`). Le voyage est enregistré avec `annee` au lieu de `ordre_depart`, et le texte de la fiche pratique devient « En 2026, 3 jours en van. ». Testé sur une copie isolée (année valide acceptée, « abc » refusée).

## Points d'attention / pièges rencontrés

- **`admin/config.php` n'est jamais commité** (`.gitignore`) — après un nouveau `git clone` (nouvelle machine, nouvel hébergement), il faut copier `admin/config.example.php` vers `admin/config.php` et y remettre les vrais identifiants, sinon la page affiche une erreur claire au lieu de planter.
- **Toujours valider côté serveur**, jamais seulement côté navigateur — `admin.js` ne sert qu'au confort (retour immédiat), `save-voyage.php` revalide tout.
- Les coordonnées GPS saisies ne sont validées côté serveur que pour leur format (nombre, plage -90/90 et -180/180) — une valeur dans la plage mais géographiquement fausse (ex : mauvais pays) ne sera pas détectée automatiquement. Voir `docs/hero.md` pour l'impact d'une coordonnée invalide sur la carte du hero.
- Pas de linter/interpréteur PHP disponible par défaut dans cet environnement de développement — **MAMP** (déjà installé sur la machine) fournit plusieurs versions de PHP utilisables en ligne de commande (`/Applications/MAMP/bin/php/php8.3.30/bin/php`) pour tester (`-l` pour la syntaxe, `-S` pour un serveur local complet). À utiliser systématiquement avant de renvoyer du PHP sur l'hébergement, pour éviter de redécouvrir des bugs après coup.
- **La suppression est irréversible** : `delete-voyage.php` ne passe pas par une corbeille, il réécrit directement `data/voyages.json` sans l'entrée et supprime ses fichiers photo. Toute modification ou test de ce script doit se faire sur une copie du projet (voir comment c'est fait dans l'historique ci-dessus), jamais directement avec `data/voyages.json` réel.
- **Limite d'envoi du serveur** (`post_max_size`, souvent 8 Mo par défaut en local) : quand elle est dépassée, PHP vide `$_POST` et `$_FILES` sans prévenir. `common.php` le détecte et répond « les photos sont trop lourdes (limite : 8M) ». La réduction des photos côté navigateur (`admin-article.js`) évite normalement le problème ; si ça arrive quand même, enregistrer l'article en plusieurs fois (le premier enregistrement avec quelques photos, puis « Modifier » pour ajouter les autres).
- **Chemins de photos « conservées »** : `save-article.php` n'accepte un `keep` que s'il a exactement la forme `assets/articles/<id>/<nom>.webp` ET que le fichier existe — impossible de lui faire lire ou garder un autre fichier du site.
- **L'id d'un article est celui du voyage** (`voyages.json`) : on ne peut pas créer d'article pour un pays qui n'existe pas encore. Il faut d'abord créer le voyage.
- `save-voyage.php` et `delete-voyage.php` ont gardé leur propre copie du code commun (filet de sécurité JSON, `fail()`…) ; seuls les endpoints d'article utilisent `common.php`. À factoriser plus tard si besoin, pas urgent.

## Envoi des photos par lots (24 nov)

Quand un enregistrement d'article contient beaucoup de nouvelles photos (plus de 9), `admin-article.js` les envoie en plusieurs requêtes (`PHOTOS_PAR_ENVOI = 6` photos neuves par lot) au lieu d'un seul gros envoi, qui pouvait être coupé par `php -S` (« Failed to fetch »).

- Le 1er lot contient la couverture, les blocs et de quoi faire 3 photos de galerie (minimum valide) ; les lots suivants ajoutent la galerie.
- Les photos déjà sur le serveur sont toujours renvoyées avec leur chemin (`keep`) : sinon `save-article.php` les supprimerait en nettoyant les photos non utilisées.
- En cas de panne en cours de route, les lots déjà enregistrés restent ; un nouveau clic sur « Enregistrer l'article » n'envoie que les photos restantes.
- **1er décembre** : photos plus nettes, surtout le hero qui s'affiche en plein écran. Limites relevées : navigateur 2000 px (hero 3000 px), serveur 1600 px de large (hero 2400 px), WebP qualité 90 au lieu de 85. Les photos déjà enregistrées ne sont pas modifiées : il faut renvoyer l'original pour en profiter.
