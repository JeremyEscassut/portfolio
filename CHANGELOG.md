# Changelog

Toutes les évolutions notables du portfolio sont consignées ici.
Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) : les changements en cours vont dans **Non publié**, puis passent sous un numéro de version au moment du déploiement.

Catégories : **Ajouté**, **Modifié**, **Corrigé**, **Supprimé**, **Sécurité**, **Documentation**.

## [Non publié]

### Sécurité
- Mentions légales : adresse postale retirée (article 6-III-2 de la LCEN pour un éditeur particulier) et adresse e-mail personnelle remplacée par l'adresse pro `jeremyescassut@gmail.com`.
- Historique Git réécrit : anciens CV (téléphone, e-mails des référents, âge) et adresse postale retirés de toutes les branches. Les tags `v0.2-mail`, `v0.3-projects-added` et `v1.0-stable` pointent encore vers l'ancien historique.
- Anciens CV retirés du site : ils contenaient le numéro de téléphone et les e-mails professionnels des référents.

### Supprimé
- CV « Développeur Full Stack orienté Produit & UX », « Chef de projet – Coordination internationale » et « Product Owner – Transformation digitale ».

### Ajouté
- Lien « Voir le code et les règles de ce portfolio » sous le paragraphe sur l'IA, vers le dépôt public GitHub.
- Aperçu des liens partagés (LinkedIn, messageries) : balises Open Graph et Twitter, avec une image d'aperçu en français et en anglais (`public/images/og-fr.jpg`, `og-en.jpg`).
- Référencement : URL canonique et liens `hreflang` FR/EN sur chaque page, données structurées `Person` (schema.org) sur l'accueil, `sitemap.xml` déclaré dans `robots.txt`.
- Page 404 bilingue avec retour à l'accueil, non indexée.
- Expérience Primever (développeur web, septembre à novembre 2026) en tête de la section Expérience : missions Okta, refonte de l'application de suivi de réunions, traduction automatique DeepL, et travail encadré avec Codex.
- Paragraphe « À propos » sur la pratique de l'IA générative : donner le contexte, cadrer, vérifier chaque résultat.
- Bandeau de consentement Google Analytics, court et non bloquant : « Refuser » et « Accepter » ont le même poids, GA ne se charge qu'après « Accepter », le choix est redemandé après 13 mois et le lien « Gérer les cookies » du pied de page permet d'en changer. Les mentions légales décrivent ce fonctionnement.
- Bouton de sections mobile et tablette : un hexagone en bas à droite qui ouvre les sections en éventail (quart de cercle), avec la section en cours surlignée.
- Défilement animé vers la section choisie dans l'éventail : on voit la page monter ou descendre jusqu'à la section. Saut direct si le téléphone demande de réduire les animations.
- Lien « Haut de page » (« Back to top ») en tête de l'éventail des sections sur mobile et tablette : remonte en douceur en haut de la page et replace le focus sur le nom.
- Toasts de confirmation et d'erreur après l'envoi du formulaire de contact.
- Repli en cas d'échec d'envoi : la fenêtre de contact se rouvre avec le texte conservé, et propose « Ouvrir dans ma messagerie » (e-mail déjà rédigé et adressé à l'adresse pro `jeremyescassut@gmail.com`) ou « Copier le message » (message + nom ; l'adresse de l'expéditeur est ajoutée par sa messagerie). Si aucune messagerie ne s'ouvre, un message l'indique avec l'adresse à utiliser.
- Groupe « IA » dans la stack : Claude Code, Codex et Lovable, avec leurs logos officiels (LobeHub Icons, licence MIT).
- Accroche sous le nom et légendes de la photo (originale / générée par IA), en FR et en EN.
- Ligne « Mon rôle » et liens écrits en toutes lettres (« Voir le site », « Voir le code ») pour chaque projet.
- Messages de validation du formulaire en français.
- Balise `meta description` et langue de la page (`lang`) conforme à la langue affichée.
- Carrousel Admiral : chaque capture est annoncée aux lecteurs d'écran (« Capture 2 sur 3 ») quand on change de capture, aux flèches, aux points ou au doigt.

### Modifié
- Profil Concepteur Développeur d'Applications ajouté aux postes recherchés : titre, description SEO et images d'aperçu mis à jour, et 4e CV « Concepteur Développeur d'Applications » (version portfolio, sans téléphone ni e-mail des référents) dans le choix de CV.
- Contenu aligné sur le Master Profile (source de vérité du profil), en FR et en EN : titre « Product owner, chef de projet IT et business analyst » (balises, données structurées et images d'aperçu `og-fr.jpg` / `og-en.jpg` comprises), paragraphes « À propos » (postes recherchés, profil junior en développement, disponibilité, mobilité, langues, certifications Scrum en préparation), expériences ADM et e2f (compte Apple, 10 à 20 projets en parallèle, remplacement du chef de projet), études (dates et contenus) et projet Admiral.
- Choix de CV : nouvelles versions Product Owner, Chef de projet IT et Business Analyst / AMOA, sans numéro de téléphone ni e-mail des référents ; la page `/cv` affiche la version Business Analyst / AMOA.
- Projets Livret CDA et Breaking Cat : rôle reformulé (« Conception et développement avec GitHub Copilot ») au lieu de « full stack ».
- Stack limitée aux technologies réellement pratiquées ou utilisées sur un projet livré (React, PHP, Symfony, PostgreSQL, Java, Spring Boot, Jira, Claude Code, Codex, Lovable).
- CV remplacés par les nouvelles versions de novembre 2026 (expérience Primever, références) pour les trois profils, sous les mêmes noms de fichiers. Photo recompressée : environ 165 Ko par fichier au lieu de 1,7 Mo.
- Titre de l'onglet de l'accueil : « Jérémy Escassut · » suivi du métier, au lieu de « Portfolio - Jérémy Escassut ».
- Les adresses inconnues renvoient une vraie page 404 au lieu de l'accueil (qui répondait avec un code 200). Les routes « attrape-tout » et le bloc de redirection devenu inaccessible sont supprimés de `routes/web.php`.
- Les toasts du formulaire de contact disparaissent après 10 secondes au lieu de 20 (toujours en pause au survol et au focus).
- CV mis à jour (versions de novembre 2026) pour les trois profils, allégés (photo recompressée : environ 140 Ko par fichier au lieu de 7 Mo) et renommés sans date (`ESCASSUT_JEREMY_-_CV_<profil>.pdf`). En anglais, la fenêtre de choix et la page CV précisent que les CV sont en français.
- Lien LinkedIn mis à jour vers le nouveau profil `https://www.linkedin.com/in/jeremyescassut` (icône de la colonne de gauche et lien de la recommandation).
- Titre : « Product owner, chef de projet IT et développeur UX/UI ».
- Police Schibsted Grotesk, texte plus foncé et lignes plus courtes pour la lisibilité.
- Sections séparées par un trait avec un titre visible ; colonne des dates réduite dans Expérience et Études.
- Recommandations : la citation passe en premier, la lettre de recommandation ensuite.
- Système de formes : hexagone pour les actions, rectangle à angles de 6 px pour les surfaces et images, de 4 px pour les étiquettes.
- Fond uni en mode clair (le dégradé est supprimé) ; le halo qui suit la souris reste.
- Icônes de la colonne de gauche agrandies à 48 px sur mobile ; cadre de la photo avec deux coupures égales et symétriques.
- Icônes de la stack harmonisées (Jira, MySQL, PHP).
- Liens des projets (« Voir le site », « Voir le code ») en boutons hexagonaux avec un logo plus grand, comme « Voir la démo » ; les trois passent en taille normale.
- Colonne de gauche sur desktop : les six boutons-icônes ont la même taille (44 px) et sont plus espacés ; le survol des boutons thème et langue est un hexagone vertical comme les autres (il était carré). Espacements resserrés sur les écrans de faible hauteur pour garder toutes les icônes visibles.
- Tous les messages du formulaire de contact passent par les fichiers de traduction (FR/EN).
- Les toasts disparaissent seuls au bout de 20 secondes (au lieu de 10), et le délai est suspendu tant que la souris ou le focus clavier est dessus.
- Thème clair/sombre : le site suit désormais le réglage du système par défaut ; le bouton force l'autre thème, et revenir au thème du système efface le choix enregistré.
- Fenêtres contact, choix du CV et vidéo de démo : élément `<dialog>` natif. Le focus clavier reste dans la fenêtre, le reste de la page est ignoré par les lecteurs d'écran, Échap et le geste retour sur mobile la ferment, le focus revient sur le bouton d'origine. Titres des fenêtres en `h1`.
- Carrousel Admiral : défilement natif avec points d'arrêt (scroll snap) ; les captures sont dans le HTML même sans JavaScript ; points de navigation agrandis à une zone de 24 px, point actif plus large (pas seulement une couleur) et cerclé pour rester visible sur les captures claires en mode sombre.
- Boutons secondaires (« Voir la démo », « Voir le site », « Annuler »…) en hexagone à contour, et étiquettes des projets et de la stack avec un filet fin, pour mieux ressortir en mode clair.
- Survol des icônes en mode sombre : hexagone discret, les icônes gardent leur couleur. Orange GitLab plus foncé en mode clair (contraste suffisant).
- Les classes Tailwind `dark:` suivent le bouton thème du site au lieu du réglage du système.

### Corrigé
- Flash blanc au chargement pour les visiteurs en mode sombre : le thème est appliqué par un petit script dans `<head>`, avant l'affichage.
- Après un échec d'envoi, deux alertes s'affichaient en même temps (toast et message dans la fenêtre de contact) : le toast d'erreur n'est plus affiché quand la fenêtre se rouvre. Les toasts sont maintenant annoncés par les lecteurs d'écran (ils ne l'étaient pas, étant présents dès le chargement de la page).
- Tab pouvait sortir des fenêtres contact, CV et vidéo vers la page derrière ; la fenêtre CV et la vidéo ne déplaçaient pas le focus à l'ouverture.
- Erreur JavaScript du carrousel CRM causée par l'apostrophe de « captures d'écran ».
- Fenêtre de choix du CV affichée en bas de page en mode sombre.
- Pied de page sorti de sa colonne à cause d'une balise en trop.
- Formulaire de contact, fenêtre CV, page CV et mentions légales : textes restés en français sur la version anglaise.
- Bouton « Envoyer » de la fenêtre de contact illisible en mode sombre.
- Fenêtre de choix du CV masquée par le bandeau de section et les icônes épinglées sur mobile en mode sombre.
- Survol illisible en mode sombre : choix de CV, croix de fermeture, icônes thème, langue et contact.
- Déploiement : `rsync --delete` effaçait la sauvegarde créée juste avant (dossier `backups/` du serveur) ainsi que les logs et sessions de `storage/`. Ces dossiers sont désormais exclus, comme `tests/`, `docs/`, `.claude/` et les fichiers `.env.*`.

### Conformité
- Mentions légales : déclaration de Google Analytics 4 (cookies `_ga`, finalité, transfert vers les États-Unis, moyens de refus). Reprise de la branche `claude/project-thread-v3ra6l` (commit 413f1ae). Le bandeau de consentement a été ajouté ensuite (PR #2).

### Sécurité
- Outils de vérification gratuits en place : Gitleaks (hooks de commit et de push, faux positif documenté dans `.gitleaks.toml`), Semgrep avant chaque PR (un faux positif justifié dans `tools/extract-blade-strings.cjs`), TruffleHog à la reprise du dépôt. Procédure dans `docs/governance/Guidelines.md`.
- Tailwind CSS passe de 4.1.14 à 4.3.5 (outil de build) : supprime la dépendance `tar` vulnérable (`npm audit` : 1 faille haute, aucune en production puisque `node_modules` n'est pas déployé). CSS généré équivalent.
- Dépendances PHP mises à jour (Laravel 12.34 → 12.74, Symfony, Guzzle, CommonMark…) : `composer audit` passe de 62 alertes, dont une critique, à zéro. `composer.json` fixe la plateforme à PHP 8.2.36, la version du serveur, pour que le verrouillage reste installable en production.
- En-têtes de sécurité HTTP sur toutes les réponses : `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options` et `frame-ancestors`, `Permissions-Policy`, et `Strict-Transport-Security` en HTTPS (middleware `SecurityHeaders`, et `.htaccess` pour les fichiers statiques).
- Formulaire de contact limité à 3 messages par visiteur toutes les 10 minutes. Au-delà, la fenêtre se rouvre avec le texte conservé et propose de l'envoyer depuis sa messagerie (FR/EN).
- Le déploiement installe désormais sur le serveur les dépendances PHP de `composer.lock` (`composer install --no-dev`) : les mises à jour de sécurité de Laravel étaient jusqu'ici ignorées en production.
- L'adresse de destination du formulaire n'est lue que depuis la configuration (`env()` renvoie `null` une fois la configuration mise en cache).
- Dépendances npm de compilation mises à jour (`npm audit fix`) : 14 alertes corrigées (Vite, PostCSS, Rollup, axios, concurrently, tar…), sans changement de version majeure.
- Le message de confirmation, qui reprend le nom saisi par le visiteur, est désormais échappé à l'affichage (il était inséré en HTML brut).

### Performance
- Photo de profil préchargée en priorité haute (elle n'était découverte qu'après le chargement du JavaScript).
- `font-size-adjust: from-font` : le texte ne change plus de taille apparente quand la police Schibsted Grotesk remplace la police système.
- Page d'accueil allégée de 8 Mo à environ 64 Ko : les images ne sont plus intégrées en base64 mais servies comme fichiers (WebP pour les captures).
- Vidéo de démo convertie de `.mov` (62 Mo) en `.mp4` (4,9 Mo), lisible dans tous les navigateurs et chargée seulement à l'ouverture.

### Supprimé
- Anciens CV de `public/cv-archive/`, encore accessibles en ligne mais liés nulle part (décision de Jérémy).
- Fichiers de brouillon et sources remplacées, inutilisés par le site (environ 130 Mo) : dossier `backups/`, vidéos `Demo Admiral.mov`, captures et photos d'origine, motifs `cherry-wood*.svg`, vue `welcome.blade.php`, `LARAVEL_README.md`, `.envsed`, doublon `tools/extract-blade-strings.js` et sa sortie générée. Dette D-006 close.
- `public/cv/README.md`, qui était consultable en ligne.

### Documentation
- `README.md` réécrit pour le dépôt public : présentation du site, cadre de travail avec l'IA (fichiers de gouvernance et journaux), stack, lancement en local, sécurité et droits.
- Dépôt public `JeremyEscassut/portfolio` créé depuis l'historique propre (ancien mot de passe purgé, adresse e-mail personnelle remplacée par l'adresse privée GitHub) ; l'ancien dépôt est renommé `portfolio-archive`, privé et archivé.
- `docs/reports/AUDIT_2026-11-27.md` : audit sécurité, propreté et SEO avant le passage du dépôt en public.
- `docs/PARCOURS_DE_LECTURE.md` : ordre de lecture du code, parcours de bout en bout, où modifier quoi, pièges connus.
- Commentaires ajoutés sur le code non évident (routes, langue, contact, scripts JS, structure de la page et de la feuille de style).
- `docs/reports/SOLUTIONS_LOG.md` : entrées 8 et 9.
- `tools/check-missing-translations.cjs` : script de vérification des traductions renommé pour fonctionner avec la configuration ES modules du projet.
- Gouvernance synchronisée avec l'état du 2026-11-27 : roadmap (priorités, phase 6, plan du jour), Guidelines (catégorie IA, système de design, règles i18n), ARCHITECTURE (front, médias, contact), dette technique (D-005 à D-009), journaux d'incidents (INC-2026-11-27-001 à 005) et de solutions (10, 11), instructions IA.
- `CLAUDE.md` : renvoie les assistants IA vers les fichiers de gouvernance.
- `tools/qa-contrast-audit.js` : audit des contrastes au survol et au focus (mode d'emploi en tête du fichier).

## [1.0-stable] - 2025-10-30
- Première version complète mise en ligne : page d'accueil, projets, CV, formulaire de contact, modes clair et sombre.

## [0.3-projects-added] - 2025-10-24
- Ajout de la section Projets.

## [0.2-mail] - 2025-10-20
- Formulaire de contact avec envoi par e-mail.

## [0.1-init] - 2025-10-17
- Initialisation du projet Laravel.
