# PLAN_ENRICHISSEMENT_EDITORIAL — Mission enrichissement éditorial approfondi (111 pages)

Principe : **recherche avant rédaction** ; chaque page devient une ressource d'information
(cadre légal, fonctionnement, garanties, exemples, critères, réassurance) — jamais de remplissage.
Lots de 5 à 10 pages, validation obligatoire entre chaque lot.
**Aucune modification HTML avant accord sur le plan du lot concerné.**

---

## A. Cartographie des 18 lots (inchangée — P001 → P111)

| Lot | Pages | Thème | Pages | Statut plan |
|-----|-------|-------|-------|-------------|
| 01 | P001–P006 | Accueil, hub assurances & contact | 6 | **RÉALISÉ — EN ATTENTE DE VALIDATION** |
| 02 | P007–P011 | Profils entreprises | 5 | à venir |
| 03 | P012–P021 | Santé & protection sociale | 10 | à venir |
| 04 | P022–P027 | Épargne & retraite | 6 | à venir |
| 05 | P028–P032 | Cyber & sinistres | 5 | à venir |
| 06 | P033–P041 | Multirisque, locaux, flotte | 9 | à venir |
| 07 | P042–P045 | BTP & décennale | 4→5 | à venir |
| 08 | P046–P050 | Activité pro & véhicules | 5 | à venir |
| 09 | P051–P055 | Besoins professionnels | 5 | à venir |
| 10 | P056–P062 | Conseils & guides | 7 | à venir |
| 11 | P063–P071 | Informations & légal | 9 | à venir |
| 12 | P072–P076 | Assistance & accompagnement | 5 | à venir |
| 13 | P077–P084 | Métiers — Artisans & BTP | 8 | à venir |
| 14 | P085–P090 | Métiers — Commerce | 6 | à venir |
| 15 | P091–P095 | Métiers — Hôtellerie, formation, assos | 5 | à venir |
| 16 | P096–P100 | Métiers — Conseil & digital | 5 | à venir |
| 17 | P101–P105 | Métiers — Santé & immobilier | 5 | à venir |
| 18 | P106–P111 | Métiers — Industrie, transport, services | 6 | à venir |

Recherche spécifique exigée pour **chaque page** : deux pages RC pro (consultant vs artisan)
ne doivent jamais recevoir le même contenu.

---

## B. PLAN DÉTAILLÉ — LOT 1 (P001–P006) — ACCORD REÇU, RÉALISÉ LE 17/12/2026 (validation en attente)

Sources consultées (détail dans `RECHERCHES_SOURCES_OFFICIELLES.md`) :
**L112-2 Code des assurances** (Légifrance) · **Médiation de l'Assurance** (INC) ·
**France Assureurs dommages biens pro 2025** · **ORIAS/ACPR** (L512-1, L512-6, L513-3, A512-4).

### B.1 — P001 `/` — Accueil (396 mots — page la plus courte du site)

**Lacunes identifiées** : aucun contexte marché sourcé ; pas d'explication « pourquoi comparer » ;
pas de repères sur le cadre précontractuel ; page « incidents » sans ancrage chiffré daté.

| # | Contenu à ajouter | Emplacement précis | Objectif |
|---|-------------------|---------------------|----------|
| 1 | Section **« Pourquoi comparer son assurance professionnelle aujourd'hui ? »** — contexte sourcé France Assureurs (9,5 Md€ dommages biens pro 2025, +2,2 %, S/P 47 %, répartition 31/27/43) + rappel que la fiche d'information prix/garanties est **obligatoire** (L112-2) et donc comparable | Nouvelle section `rich-section--copy` **après `home-needs`** (« Que cherchez-vous à protéger ? »), avant `home-editorial` « Les incidents… » | Donne le « pourquoi » avant les cas concrets ; ancre le sérieux du site |
| 2 | Encadré pédagogique **« Trois réflexes avant de souscrire »** : (a) distinguer obligatoire/facultatif (renvoi assurances obligatoires), (b) comparer à garanties égales — même plafond, même franchise, mêmes exclusions, (c) vérifier l'immatriculation ORIAS de l'intermédiaire (L512-1, registre public gratuit) | **Dans `home-orientation`** (« Une demande utile commence… »), après le paragraphe existant | Réassurance + conversion éclairée, avant les CTA |
| 3 | Reformulation H2 « Les questions posées avant de souscrire » → **« Les questions à poser avant de choisir votre assurance professionnelle »** | In situ (H2 existant) | Titre informatif (exigence §9) |
| 4 | FAQ : **remplacer** 2 questions génériques par : « Comment savoir si mon assurance est obligatoire ? » (renvoi sources officielles) et « Puis-je comparer deux propositions ? » (L112-2 : fiche prix/garanties, à garanties égales) | Section FAQ existante | Connaissance utile, pas de FAQ surchargée |

### B.2 — P002 `/assurances/` — Hub assurances (539 mots… 1026 mesurés)

**Lacunes** : « Lire une proposition avec méthode » non sourcé ; pas de grille obligatoire/facultatif ;
pas de vérification de l'intermédiaire.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Approfondir **« Lire une proposition avec méthode »** : les4 étapes légales — fiche d'information prix/garanties (obligatoire), notice avec **exclusions et obligations de l'assuré**, indication de la **loi applicable + voies de réclamation + médiation**, fiche « fonctionnement dans le temps » pour les garanties de responsabilité (L112-2) | Section `criteria` existante (H2 « Lire une proposition avec méthode ») — enrichir le contenu interne | Connaissance réelle : le visiteur apprend ce que la loi lui donne le droit de recevoir |
| 2 | Nouvelle section **« Obligatoire, contractuel ou facultatif : la grille de lecture »** —3 colonnes sourcées : obligations légales selon l'activité (décennale L241-1, véhicules, RC pro des activités réglementées — renvoi Service-Public F23667/F23668), exigences contractuelles (marchés, baux, clients), protections facultatives (analyse de risque) | Après `rich-section--list` (liste des assurances), avant `table` | Place la grille de lecture avant le comparatif — logique de parcours |
| 3 | Nouvelle section **« Vérifier l'intermédiaire qui vous accompagne »** : registre ORIAS public et gratuit (L512-1), catégories (COA/AGA/MA/MIA), RC pro obligatoire des intermédiaires (L512-6, minima A.512-4 : 1,5 M€/sinistre et 2 M€/an), association professionnelle agréée (L513-3), numéro à figurer sur les documents | Avant la FAQ, après `criteria` | Réassurance forte + distingue Comparateur Pro **sans** lui attribuer de statut non vérifié |
| 4 | FAQ : +2 questions — « Que dois-je recevoir avant de signer ? » (L112-2) ; « Comment vérifier qu'un courtier est régulier ? » (ORIAS) | FAQ existante | Réponses aux objections réelles |

### B.3 — P003 `/contact/` — Contact (444 mots)

**Lacunes** : pas de « que préparer » concret ; pas de cadre réclamation → médiation.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Préparer votre demande : les4 informations qui évitent un aller-retour »** — référence du contrat ou de la demande, dates utiles, nature du problème, documents disponibles (attestation, proposition, courrier) | Après `steps` (« Avant d'envoyer une demande »), avant `links` | Efficacité perçue + qualité des demandes |
| 2 | Encadré **« Une question sur un contrat ? Votre réclamation écrite d'abord »** — rappel du cadre : réclamation écrite (L112-2 indique les modalités au contrat), puis médiation si réponse insatisfaisante ou **2 mois sans réponse**, saisine **dans l'année** (INC) — renvoi page rappel | Avant la FAQ | Le visiteur apprend le chemin officiel sans quitter le parcours |
| 3 | FAQ : +1 question « Et si ma demande concerne un litige avec mon assureur ? » (renvoi médiation) | FAQ existante | — |

### B.4 — P004 `/contact/devis/` — Devis (513 mots)

**Lacunes** : pas de « ce que la loi vous garantit de recevoir » ; pas de grille de comparaison.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Ce que vous avez le droit de recevoir avant de signer »** — fiche d'information prix/garanties obligatoire, notice (garanties + **exclusions** + obligations), loi applicable et médiation indiquées (L112-2) | Après `steps` (« Que préparer… »), avant `list` | Réassurance légale : le devis n'est pas une boîte noire |
| 2 | Encadré **« La proposition ne vous engage pas »** — citation fidèle du principe L112-2 : proposition n'engage ni l'assuré ni l'assureur ; seule la police/note de couverture constate l'engagement | Dans la section `list` existante ou juste après | Lève la peur de s'engager en demandant un devis → conversion |
| 3 | Section **« Comparer deux propositions en5 critères »** : garanties (périmètre), exclusions, franchise, plafonds, délais/carence + rappel « à garanties égales seulement » | Avant la FAQ | Critères de décision concrets |
| 4 | FAQ : +1 « Pourquoi les prix varient-ils d'un dossier à l'autre ? » — facteurs réels (activité, CA, effectif, sinistralité, garanties demandées) **sans aucun tarif inventé** | FAQ existante | Objection prix traitée honnêtement |

### B.5 — P005 `/contact/diagnostic-assurances/` — Diagnostic (519 mots)

**Lacunes** : « Exemples de questions » sans lien aux obligations réelles.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Ce que le diagnostic examine »** — grille en3 axes : (a) obligations de votre activité (renvoi sources : F23667/F23668, décennale), (b) écart contrat ↔ activité réelle (activités non déclarées = risque en cas de sinistre), (c) biens et responsabilités (local, matériel, équipes, tiers) | Après `copy` d'ouverture, avant `steps` | Montre la valeur du diagnostic avant les étapes |
| 2 | Dans « Exemples de questions » : **3 questions typées** ajoutées avec leur pourquoi (ex. « Avez-vous une activité secondaire ? » — car non-déclaration = déclaration inexacte du risque) | Section `list` existante | Pédagogie |
| 3 | FAQ : +1 « Le diagnostic m'engage-t-il à souscrire ? » (non — expliquer le rôle d'orientation) | FAQ | Objection conversion |

### B.6 — P006 `/contact/rappel/` — Demande de rappel (456 mots)

**Lacunes** : pas de voies de recours complètes ; pas de cadre « que se passe-t-il ».

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Après votre demande de rappel : comment se déroule l'échange »** — orientation vers le bon interlocuteur selon le sujet, éléments à avoir sous la main, **aucun délai promis** (formulation prudente) | Après `list` (« Préparer votre demande »), avant FAQ | Réassurance sans promesse |
| 2 | Section complète **« Vos voies de recours si un désaccord persiste : la médiation »** — réclamation écrite préalable → réponse insatisfaisante ou 2 mois de silence → saisine du Médiateur **dans l'année**, **gratuite**, recevabilité sous 3 semaines, solution sous 90 jours, avis non contraignant (droit au juge conservé), prescription suspendue (art. 2238 CC, plancher 6 mois), adresse TSA 50110 75441 Paris Cedex 09, médiateur interne possible (coordonnées dans les CG) | **Avant la FAQ**, après la nouvelle section 1 | Grande valeur informationnelle + confiance dans le site |
| 3 | FAQ : +1 « Puis-je saisir la médiation sans avocat ? » (oui — procédure écrite gratuite, représentation possible à ses frais) | FAQ existante | — |

---

## C. Formats éditoriaux prévus (design actuel conservé)

- `rich-section--copy` : paragraphes approfondis ; `--list` : listes structurées ; `--steps` : étapes ;
  `--criteria` : comparatifs/critères ; `--table` : tableaux ; FAQ = `details/summary` existants.
- Encadrés : composant `validation-note` ou `editorial-lead` selon la page (jamais de nouveau CSS).
- **H2 informatifs** (pas de « Fonctionnement » vague) ; titres ≤ naturels, pas de sur-optimisation.
- CTA :3 par page maximum (structure actuelle respectée) ; libellés variés ; **jamais Comparateur Pro présenté comme assureur**.

## D. Contrôles exigés avant rapport de lot

Cohérence éditoriale · fiabilité des sources (trace dans `RECHERCHES_SOURCES_OFFICIELLES.md`) ·
absence de répétition inter-pages · titres · liens (test 0 mort) · rendu (curl 200 + vérification visuelle) ·
CTA intacts · **aucun chiffre/délai/tarif inventé**.
