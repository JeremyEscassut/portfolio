# Roadmap - Portfolio

## Horizon

- Derniere synchronisation : 2026-11-27 (etat reel du lot `feature/portfolio-ux-quickwins`).
- Version cible : v3.0 Refonte UX, performance et bilinguisme (apres v1.1 Stabilisation qualite et gouvernance). Numero choisi par Jeremy le 2026-11-27 : les branches de sauvegarde `v1.1` a `v2.3` existent deja.
- Depot de reference : GitHub (`origin`). GitLab abandonne le 2026-11-27.
- Historique des changements livres et en cours : `CHANGELOG.md`.

> Note de fonctionnement : la section Plan par phases est la source de verite des taches cochees ou non cochees. Les sections Priorites, Plan de priorisation, Definition de pret pour demain et Definition of done globale sont des vues dynamiques a re-evaluer a chaque changement de scope et a chaque nouvelle journee de travail.

## Priorites

1. Mettre en production la v3.0 (lot UX merge dans `main` le 2026-11-27, PR #3 et #4) : prerequis de la phase 7. [En cours]
2. Basculer le contact sur l'adresse pro `jeremyescassut@gmail.com` (Alwaysdata, `.env` de production, mentions legales). [A venir]
3. Google Analytics : mentions legales corrigees ; reste le consentement avant chargement (bandeau) ou une mesure sans cookie. [En cours]
4. Garantir un affichage fiable sur navigateurs/appareils principaux : il reste Safari, Firefox, Edge et appareils reels. [En cours]
5. Consolider la gouvernance et l'exploitation. [Continu]
6. Aligner le contenu et les CV sur le parcours verifie de Jeremy (phase 9). [En cours]

## Plan par phases

## Phase 1 - Stabilisation immediate

- [x] Realigner tests contact avec le comportement reel.
- [x] Corriger le message de succes du formulaire (espacement).
- [x] Ajouter test non-regression du honeypot (`hp` rempli => pas d'envoi mail).
- [x] Ajouter test de validation (`email` invalide, `message` trop long).
- [x] Ajouter test de route locale `fr/en` pour endpoint contact.

Criteres de sortie :

- `php artisan test --filter=ContactFormTest` passe.
- Flux contact nominal couvert par tests.

## Phase 2 - Fiabilisation parcours utilisateur

- [x] Ajouter tests Feature pour page CV :
    - statut 200,
    - lien PDF present,
    - lien download present,
    - iframe de preview presente.
- [x] Ajouter test d'accessibilite minimale (presence labels/contact controls).

Criteres de sortie :

- Tests CV automatises en vert.
- Verification manuelle locale validee.

## Phase 3 - Matrice navigateurs et appareils

- [ ] Definir matrice de compatibilite minimale :
    - Navigateurs desktop : Chrome, Firefox, Safari, Edge.
    - Mobile : iOS Safari, Chrome Android.
    - Tailles : 390x844, 768x1024, 1366x768, 1920x1080.
- [ ] Executer checklist manuelle sur parcours critiques :
    - navigation sections,
    - ouverture CV,
    - envoi formulaire contact,
    - rendu mode clair/sombre,
    - affichage des icones/reseaux.
- [ ] Archiver les resultats dans `docs/reports/`.
- [x] Verification Chrome (2026-11-27) : desktop 1440x900 et 1100x760, tablette 820x1000, mobile 390x844 ; navigation sections, CV, contact (succes, erreurs de validation, echec d'envoi simule), clair/sombre, FR/EN.

Criteres de sortie :

- 0 bug bloquant sur matrice cible.
- Bugs mineurs traces dans `TECHNICAL_DEBT.md`.

## Phase 4 - Gouvernance et hygiene continue

- [ ] Ajouter pipeline CI GitLab minimale : tests Laravel + build Vite.
- [ ] Ajouter la CI sur GitHub Actions (remplace la tache GitLab ci-dessus depuis l'abandon de GitLab) : tests Laravel + build Vite.
- [ ] Mettre en place une cadence de revue des incidents/solutions.
- [ ] Formaliser checklist pre-deploiement dans docs (sans runbook DRP), avec obligation de faire tourner les tests et le build avant tout push/merge de prod.
- [x] Formaliser et appliquer le modele bilingue FR/EN pour tous les textes a l'ecran et les ALT text.
- [x] Reparer le controle de synchronisation des traductions (`node tools/check-missing-translations.cjs`).
- [x] Traduire les messages de validation du formulaire (`resources/lang/fr/validation.php`).
- [x] Creer et tenir a jour `CHANGELOG.md`.
- [x] Ecrire le guide de lecture du code (`docs/PARCOURS_DE_LECTURE.md`) et commenter le code non evident.
- [ ] Ajouter `CHANGELOG.md` a la checklist pre-deploiement.
- [ ] Basculer le contact sur l'adresse pro `jeremyescassut@gmail.com` :
    - [ ] configurer la boite / l'envoi sur Alwaysdata,
    - [ ] mettre a jour `MAIL_CONTACT_ADDRESS` (reception du formulaire) dans le `.env` de production ; `MAIL_PUBLIC_CONTACT_ADDRESS` (adresse affichee aux visiteurs) vaut deja cette adresse par defaut,
    - [x] mettre a jour l'adresse des mentions legales (`mentions.*` dans `resources/lang/fr.json` et `en.json`) : `jeremyescassut@gmail.com` (2026-12-04), et retrait de l'adresse postale (LCEN art. 6-III-2, accord de Jeremy),
    - [ ] tester un envoi reel du formulaire apres bascule.

## Phase 5 - Evolutions produit et UX

- [x] Mettre a jour la description profil pour inclure la recherche de roles chef de projet / product owner et enrichir le volet formation (ANSSI, LinkedIn Learning, etc.).
- [x] Changer l'arriere-plan clair avec un degrade plus agreable.
- [x] Inverser le texte FR/EN du bouton de changement de langue.
- [x] Deplacer les boutons langue + theme au-dessus des boutons Contact et CV.
- [x] Augmenter l'espace entre les titres des sections et les boutons en mode desktop.
- [x] Changer le titre en : `Chef de projet IT | Developpeur Full Stack oriente Produit & UX`.
- [x] Ajouter React, PostgreSQL et MySQL dans les technologies recentes.
- [x] Ajouter un toggle de photo de profil original/IA avec transition visuelle, microcopy et comportement coherent sur le hero.
- [x] Assurer l'accessibilite du toggle photo de profil via clic et clavier.
- [x] Ajouter le volet de demonstration du projet CRM Admiral avec CTA de demo, carousel mono-slide, modal video et tests de non-regression.
- [x] Ajouter une section Projets pour l'experience CRM Admiral (ADM Assurances) sans lien Git, avec carousel de screenshots.
- [x] Ajouter une section Projets pour la PWA Budget (Lovable) avec lien public.
- [x] Ajouter l'experience "Chef de projet / Concepteur d'application metier - Stage" (fev. 2026 - avr. 2026, ADM Agen) en reformulant le contenu pour qu'il soit coherente avec le reste du portfolio.
- [x] Ajouter une section Etudes avec le Master en traduction et le titre de CDA, en separant clairement cette dimension des experiences professionnelles.
- [x] Reorganiser la section Experience pour y intégrer le parcours de traducteur, les experiences de chef de projets internationaux et l'experience de chef de projet / concepteur d'application metier.
- [x] Ajouter une section Recommandations avec une liste de recommandations et un point d'entree de telechargement PDF.
- [x] Appliquer une logique de storytelling plus coherente entre profil, etudes, experience, projets et recommandations.
- [x] Evaluer l'ajout d'un enregistrement ecran CRM Admiral en fonction du poids final deploye (Alwaysdata).
- [x] Ajouter un selecteur de CV au clic sur le bouton CV :
    - [x] version Chef de projet IT,
    - [x] version Developpeur Full Stack oriente Produit & UX,
    - [x] version Product Owner / Transformation digitale.
- [x] Remplacer le titre par `Product owner, chef de projet IT et developpeur UX/UI` et ajouter une phrase d'accroche (FR/EN).
- [x] Remplacer le degrade du fond clair par un fond uni (le halo qui suit la souris est conserve).

## Phase 6 - Refonte UX quick wins (lot du 2026-11-27)

Contexte : rendre le portfolio plus abouti pour des recruteurs PO / chef de projet IT / developpeur UX/UI oriente IA, sans changer l'identite (palette, photo hexagonale, halo).

Lisibilite et identite

- [x] Police Schibsted Grotesk (Bunny Fonts), texte plus fonce, lignes de 68 caracteres maximum.
- [x] Sections separees par un trait avec un titre visible ; colonne des dates reduite (Experience, Etudes).
- [x] Supprimer les textes au ton de brouillon (intros Projets et Recommandations).
- [x] Projets : ligne « Mon role », descriptions raccourcies, liens en boutons hexagonaux avec logo.
- [x] Recommandations : citation en premier, auteur et contexte en dessous.
- [x] Systeme de formes : hexagone = action, rectangle 6 px = surface, rectangle 4 px = etiquette.
- [x] Boutons secondaires en hexagone a contour et tags avec filet fin pour mieux ressortir en mode clair.
- [x] Audit des contrastes survol/focus en clair et en sombre (`tools/qa-contrast-audit.js`) et corrections (choix de CV, croix de fermeture, icones theme/langue/contact, GitLab).
- [x] Cadre photo : deux coupures egales et symetriques autour de l'angle inferieur droit.

Colonne de gauche et navigation

- [x] Garder un seul groupe d'icones (LinkedIn, GitLab, theme, langue, contact, CV) ; survol en hexagone vertical.
- [x] Mobile : icones a 48 px, Contact/CV epingles en haut apres defilement.
- [x] Desktop : six icones a 44 px, espacement augmente, adaptation aux ecrans de faible hauteur.
- [x] Mobile/tablette : bouton hexagonal de sections, liens en eventail (quart de cercle), section en cours surlignee.
- [x] Defilement anime vers la section choisie (desactive si « reduire les animations »).

Stack

- [x] Groupe « IA » (Claude Code, Codex, Lovable) avec logos officiels (LobeHub Icons, MIT).
- [x] Harmoniser les icones Jira, MySQL et PHP.

Contact

- [x] Toasts de resultat (10 s), fenetre rouverte en cas d'erreur de validation ou d'echec d'envoi, texte conserve.
- [x] Repli « Ouvrir dans ma messagerie » (adresse pro) et « Copier le message », avec message si aucune messagerie ne s'ouvre.
- [x] Echapper le message de confirmation (il contenait le nom saisi en HTML brut).

Performance et accessibilite

- [x] Images servies comme fichiers (page de 8 Mo a ~64 Ko), captures en WebP.
- [x] Video de demo en MP4 (62 Mo -> 4,9 Mo), chargee a l'ouverture.
- [x] Focus clavier visible partout ; animations reduites respectees.

Lot « web moderne » (2026-11-27, audit `rapports/audit-web-moderne.md`, valide par Jeremy)

- [x] Theme : suit le systeme par defaut (decision de Jeremy), bouton pour forcer l'autre theme, script anti-flash dans `<head>` (`resources/js/theme.js`).
- [x] Fenetres contact, CV et video en `<dialog>` natif avec `showModal()` (`resources/js/dialogs.js`).
- [x] Pas de toast d'erreur quand la fenetre de contact se rouvre ; toasts annonces, 20 s, pause au survol et au focus.
- [x] Carrousel Admiral en scroll snap, captures dans le HTML, position annoncee, points de 24 px (`resources/js/carousel.js`).
- [x] Prechargement de la photo de profil, `font-size-adjust` sur la police.
- [ ] Verifier sur un vrai iPhone (Safari) : fenetres, clic a cote pour fermer, glissement du carrousel.

Reste a faire

- [ ] Relecture par Jeremy des textes rediges (accroche, roles des projets, descriptions raccourcies).
- [ ] Ajouter un resultat concret et chiffre par projet (donnees reelles uniquement).
- [ ] Supprimer les fichiers devenus inutiles (voir `TECHNICAL_DEBT.md` D-006).
- [ ] Harmoniser la page Mentions legales avec le nouveau systeme de formes.
- [ ] Decouper le lot en commits atomiques (UX, bouton de sections, contact, docs, gouvernance) et ouvrir la merge request.
    - [x] Commits atomiques faits le 2026-11-27 (outillage, medias, icones, interface, documentation ; gouvernance sur `docs/governance-sync-2026-11-27`).
    - [x] Ouvrir les pull requests vers `main` (gouvernance d'abord, puis le lot UX) : PR #3 et #4.
- [x] Filet fin sur les libelles de la stack, comme les tags de projet.

## Phase 7 - Mise en production v3.0

Evaluation du 2026-11-27 : code pret (tests, build, audit de contraste au vert), mais mise en ligne conditionnee aux etapes ci-dessous.

- [ ] Smoke test Safari macOS et iPhone (seul Chrome a ete verifie) : accueil, bouton de sections, fenetres CV et contact, clair/sombre, FR/EN.
- [ ] Relecture rapide des textes rediges par Jeremy.
- [x] Lien LinkedIn mis a jour vers `https://www.linkedin.com/in/jeremyescassut` (icone et recommandation, 2026-11-27).
- [x] Remplacer les PDF des trois CV par les nouvelles versions de Jeremy (2026-11-27) : photo recompressee (environ 140 Ko par fichier), noms de fichiers sans date. Pas de version anglaise : l'interface EN precise que les CV sont en francais.
- [x] Nouvelle mise a jour des trois CV (versions de novembre 2026 avec l'experience Primever, 2026-12-02) : memes noms et chemins, photo recompressee (environ 165 Ko par fichier au lieu de 1,7 Mo).
- [x] Merger les pull requests vers `main` (PR #3 en squash, PR #4 en merge commit, 2026-11-27).
- [x] Rotation des secrets exposes sur l'ancien depot GitLab : cle Mailgun revoquee, mot de passe SMTP change, nouvel `APP_KEY` (2026-11-27).
- [x] Verifier que la racine web Alwaysdata pointe sur `public/` (confirme par Jeremy le 2026-11-27) (le deploiement rsync envoie tout le dossier du projet : `docs/`, `tests/`, `.claude/`, `CHANGELOG.md`...).
- [x] Deploiement depuis `main` a jour (2026-11-27, apres correction de l'acces SSH : cle chargee dans le trousseau, hote ajoute a `known_hosts`).
- [ ] Verification en production : envoi reel du formulaire, ouverture des CV, video de demo, mode sombre, version anglaise.
- [ ] Passer la rubrique « Non publie » de `CHANGELOG.md` en version 3.0 datee, et poser le tag `v3.0`.

## Phase 8 - Passage du depot en public

Source : `docs/reports/AUDIT_2026-11-27.md`.

- [x] Audit securite, proprete et SEO.
- [x] Nettoyage des fichiers inutiles (P-1 a P-3, D-006).
- [x] Securite : mise a jour des dependances, installation cote serveur, en-tetes HTTP, limite d'envoi du formulaire (S-3 a S-7, PR #13).
- [x] SEO : Open Graph, canonical, hreflang, sitemap, vraie 404, titres (PR #14 ; SEO-6 non retenu : titres de fenetre en `h1` voulus pour l'accessibilite).
- [x] `public/cv-archive/` supprime (P-4, decision de Jeremy). Licence (P-8) : pas de licence, droits reserves, precise dans le README.
- [x] README de presentation du depot (P-7).
- [x] Nouveau depot public `JeremyEscassut/portfolio` depuis l'historique propre, ancien renomme `portfolio-archive` et archive (S-1, S-2) ; lien « Voir le code » dans le paragraphe IA (2026-11-27).

## Phase 9 - Contenu aligne sur les CV de decembre 2026

Source : CV de Jeremy du 2026-12-04 (Product Owner, Business Analyst / AMOA), seule reference pour les faits publies. Aucune information confidentielle ajoutee.

- [x] Revue complete du contenu au regard des CV : « A propos » (11 ans, Apple), disponibilite, mobilite et langues, stage ADM (MVP livre en 3 mois, missions), e2f (Santa Clara puis Toulouse, Apple, Cupertino, TestFlight), etudes (C2RT, dates, Cetim, label EMT), role de Pierre Souille, projet CRM Admiral. FR et EN.
- [x] CV Product Owner remplace par la version du 2026-12-04 (meme nom de fichier ; 270 Ko, photo deja reduite).
- [ ] Remplacer les autres CV si Jeremy les refait dans la nouvelle mise en page.
- [x] CV Business Analyst / AMOA ajoute en 4e choix de la fenetre CV (verifie a 390x844), dans un commit a part pour pouvoir le retirer si Jeremy ne le retient pas.
- [ ] Validation par Jeremy de l'ajout du CV Business Analyst / AMOA et de l'ordre des CV.
- [x] Mentions legales : adresse postale retiree, adresse e-mail unifiee sur `jeremyescassut@gmail.com` (accord de Jeremy, 2026-12-04).
- [x] CV Business Analyst / AMOA remplace par la version web validee par Jeremy (2026-12-04) : sans telephone, « References disponibles sur demande ».
- [x] CV Chef de projet remplace par la version web « Chef de Projet IT » (2026-12-04), renomme `ESCASSUT_JEREMY_-_CV_Chef_de_Projet_IT.pdf` ; l'ancienne adresse du PDF n'existe plus.
- [ ] Versions web des CV Product Owner (en attente d'une correction) et Developpeur.
- [ ] Retirer l'adresse postale de l'historique du depot public (reecriture d'historique, a decider avec Jeremy : regle « Proteger main » a suspendre, forks et caches non couverts).
- [ ] Aligner la stack sur le Master Profile (niveaux reels : pratique en entreprise, utilise avec Copilot, vu en formation) ; ajout de TypeScript et Figma annule a la demande de Jeremy (« pas besoin de surcharger »). Proposition a valider.
- [x] Intitule e2f (« Traducteur » en premier) et dates du Master (2010-2012) tranches par le Master Profile.
- [x] Deuxieme passe sur le contenu a partir du Master Profile de Jeremy (2026-12-04) : role sur Admiral (developpement assiste par Copilot), revue de code externe, A 2 balles (gestion de budgets), Primever, ADM (securite, RGPD), e2f (Siri, stage de 18 mois, remplacement du chef de projet, parc informatique), etudes detaillees et bloc « Formation continue ».
- [ ] Erasmus a Bangor dans la section Etudes (dates et niveau a confirmer par Jeremy).
- [ ] Livret CDA et Breaking Cat : absents du Master Profile, roles a confirmer par Jeremy.

## Plan du jour - execution rapide (2026-11-27)

### Priorites du jour

- [x] Auditer la page d'accueil (desktop, mobile) et definir les quick wins UX.
- [x] Appliquer les quick wins : premiere impression, lisibilite, contenus, performance.
- [x] Integrer les retours de Jeremy : icones regroupees, Contact/CV epingles sur mobile, formes, cadre photo, stack IA.
- [x] Ajouter le bouton de sections mobile et le defilement anime.
- [x] Ajouter un lien « Haut de page » en tete de l'eventail des sections mobile.
- [x] Raccourcir l'affichage des toasts a 10 s (demande de Jeremy).
- [x] Ajouter l'experience Primever (septembre a novembre 2026) et un paragraphe « A propos » sur la pratique encadree de l'IA (contexte, cadrage, verification), en FR et en EN.
- [x] Fiabiliser le formulaire de contact (toasts, repli messagerie, bilinguisme).
- [x] Synchroniser les fichiers de gouvernance avec l'etat reel.
- [ ] Relire les textes rediges et decouper le lot en commits.

### Plan de travail aujourd'hui

- [x] Convertir images et video, supprimer le base64 inline.
- [x] Mettre en place la couche de design `--pf-*` en fin de `app.css`.
- [x] Corriger les bugs trouves en route (carrousel, fenetre CV en sombre, pied de page, bouton du formulaire en sombre, fenetre CV masquee sur mobile, survols illisibles en sombre).
- [x] Ajouter les tests de non-regression (carrousel, contact FR/EN, echec d'envoi, validation FR).
- [x] Creer `CHANGELOG.md` et `docs/PARCOURS_DE_LECTURE.md`.

### A remettre a demain si besoin

- [ ] Relecture des textes et ajout de resultats chiffres par projet.
- [x] Commits atomiques.
- [x] Pull requests vers `main` mergees (#3, #4).
- [ ] Mise en production (phase 7).
- [ ] Bascule de l'adresse de contact pro sur Alwaysdata.
- [x] Mentions legales : declaration de Google Analytics.
- [ ] Decision sur Google Analytics : bandeau de consentement ou mesure sans cookie.

## Definition de pret pour demain

- Le lot UX est relu par Jeremy et decoupe en commits par sujet.
- La prochaine priorite est identifiee : adresse pro ou conformite Analytics.
- La roadmap et `CHANGELOG.md` refletent l'etat reel du travail.
- Les limites non traitees sont documentees (`TECHNICAL_DEBT.md`).

## Definition of done globale

- Comportements critiques valides par tests et checks manuels.
- Documentation de gouvernance a jour.
- `CHANGELOG.md` mis a jour pour chaque changement notable.
- Roadmap synchronisee avec l'etat reel du projet a chaque lot et a chaque journee de travail.
- Les sections dynamiques de priorisation ont ete re-evaluees selon l'avancement reel.
- Aucune exposition de secret dans le repository.
