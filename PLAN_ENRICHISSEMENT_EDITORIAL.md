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
| 02 | P007–P011 | Profils entreprises | 5 | **VALIDÉ** |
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

## C. PLAN DÉTAILLÉ — LOT 2 (P007–P011) — ACCORD REÇU, RÉALISÉ LE 17/12/2026 (validation en attente)

Sources consultées (détail dans `RECHERCHES_SOURCES_OFFICIELLES.md`, section R5–R9) :
**Service-Public F23667 + F37365** (assurance micro / assurance de l'entreprise, vérifiés 07/07/2026) ·
**INSEE IP2092 « Créations d'entreprises en 2025 »** (janvier 2026) + **INPI chiffres clés 2025** (février 2026) ·
**economie.gouv.fr — définition ETI** (loi de modernisation de l'économie, août 2008).

### C.1 — P007 `/entreprises/` — Hub profils (574 mots, FAQ 5)

**Lacunes** : aucun seuil sourcé pour situer un profil ; pas de contexte sur la diversité des situations.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Bien situer son profil : TPE, PME, ETI, grande entreprise »** — définitions avec seuils officiels : PME <250 salariés et (CA ≤50 M€ ou bilan ≤43 M€) ; ETI250–4 999 salariés (ou <250 avec CA >50 M€ et bilan >43 M€) ; grandes entreprises ≥500 salariés — source economie.gouv.fr | Après `copy--1` (« Le statut est un repère »), avant `list--2` | Le visiteur situe son profil avant de choisir son entrée |
| 2 | FAQ +1 : **« Quelle différence entre TPE, PME et ETI ? »** (seuils + renvoi) | FAQ existante | Objection « mon entreprise est-elle concernée ? » |

### C.2 — P008 `/entreprises/creation-entreprise/` — Création (946 mots, FAQ 6)

**Lacunes** : pas de rappel du guichet unique INPI ; pas d'ordre de souscription au démarrage.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Le guichet unique INPI : le point de départ de toutes les formalités »** — depuis le 1er janvier 2023 toutes les formalités en ligne (formalites.entreprises.gouv.fr, opérateur INPI) ; pour une micro-entreprise, dépôt au plus tôt 1 mois avant / au plus tard 15 jours après le début d'activité ; le récépissé « en attente d'immatriculation » sert déjà pour les démarches, dont les assurances ; **1,7 million de créations d'entreprises enregistrées en 2025** (INPI) — l'INSEE recense **1 165 800 créations** la même année (+5 %) | Après `copy--1`, avant `steps--2` | Ancre le parcours dans la réalité administrative sourcée |
| 2 | Section **« Dans quel ordre souscrire au démarrage ? »** — distinguer : (a) **avant l'activité** : décennale avant le premier chantier (BTP), RC pro avant d'exercer une activité réglementée, véhicule assuré avant utilisation ; (b) **dès le démarrage** : local loué, matériel ; (c) **au fil de l'eau** : revue à chaque évolution — sans aucun délai inventé | Entre `list--5` et `criteria--6` | Décision chronologique concrète, avant « Avant de choisir » |
| 3 | FAQ +1 : **« Faut-il assurer son entreprise dès la première commande ? »** — réponse : ça dépend de l'activité (réglementée = oui avant ; sinon, local/véhicule dès le début) — renvoi Service-Public F23667 | FAQ existante | Reprend l'ordre de souscription en format court |

### C.3 — P009 `/entreprises/micro-entrepreneurs/` — Micro (788 mots, FAQ 5)

**Lacunes** : obligations pas toutes listées ; aucun recours en cas de refus ; pas de microassurance.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Ce que la loi impose (et ne impose pas) »** — obligations selon l'activité : RCP pour les activités réglementées, décennale pour le BTP, RC médicale pour la santé, assurance de chaque véhicule utilisé, local loué, mutuelle des salariés financée **au moins à 50 %** par l'employeur ; même sans obligation, Service-Public recommande de se protéger (multirisque professionnelle adaptable) | Entre `list--2` et `table--3` | Grille claire obligatoire / recommandé — source F23667 |
| 2 | Encadré **« Un assureur refuse ? Le Bureau central de tarification »** — après **2 refus d'assureurs**, saisine possible du BCT pour les assurances listées (responsabilité civile des véhicules, décennale, catastrophes naturelles, RC médicale, RC des activités réglementées) : le BCT **fixe la prime** que l'assureur doit appliquer | Avant la FAQ, après `criteria--6` | Réassurance majeure, information rare et officielle |
| 3 | FAQ +1 : **« Un assureur peut-il refuser de m’assurer ? »** → oui pour les risques libres ; pour les obligations (liste ci-dessus), recours BCT après 2 refus | FAQ existante | Objection « je serai refusé » traitée |

### C.4 — P010 `/entreprises/tpe-pme/` — TPE/PME (758 mots, FAQ 5)

**Lacunes** : pas de droit de résiliation concret ; pas de contexte sur la révision des contrats.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Réviser ses contrats : deux droits concrets »** — (1) **résiliation à tout moment après un an d’engagement**, sans frais ni justification, pour les entreprises de **moins de 10 salariés** dont le chiffre d’affaires ou le total de bilan n’excède pas **2 M€** (Service-Public Entreprendre F37365) ; (2) réexamen à chaque changement structurel (recrutement, déménagement, nouveau site, nouvelle activité) | Après `steps--4` (« Organiser une revue des contrats »), avant `copy--5` | Le droit vient couronner la démarche de revue |
| 2 | FAQ +1 : **« Puis-je résilier mon assurance professionnelle en cours d’année ? »** — après un an d’engagement, sans frais, pour les <10 salariés et <2 M€ ; sinon, dates d’échéance du contrat | FAQ existante | Objection « m’engager trop longtemps » traitée |
| 3 | Vérifier que la FAQ mutuelle cite bien le **50 %** minimum employeur (F37365) — compléter si absent | FAQ existante | Obligation sociale sourcée |

### C.5 — P011 `/entreprises/eti-grandes-entreprises/` — ETI & grandes entreprises (730 mots, FAQ 5)

**Lacunes** : profil non défini (aucun seuil) ; pas de distinction obligations transversales / choix structurants.

| # | Contenu | Emplacement | Objectif |
|---|---------|-------------|----------|
| 1 | Section **« Situer le profil : de l’ETI à la grande entreprise »** — définition officielle : ETI = **250 à 4 999 salariés** avec CA ≤1,5 Md€ ou bilan ≤2 Md€ (ou <250 salariés mais CA >50 M€ et bilan >43 M€) ; catégorie née de la **loi de modernisation de l’économie d’août 2008** ; **5 400 ETI en France**, ~**3 millions de salariés**, **30 % des investissements** et **34 % des exportations** des entreprises | Après `copy--1`, avant `list--2` | Ancrage chiffré officiel (economie.gouv.fr) |
| 2 | Section **« Ce qui est déjà imposé, ce qui se choisit »** — imposé : RC pro des activités réglementées, décennale (constructeurs), assurance des véhicules, mutuelle salariés **≥50 %** (renvoi F37365) ; choisi et structurant : consolidation des garanties entre filiales, protection des biens multi-sites, responsabilité des dirigeants, cybersécurité — **sans inventer de couverture ni de montant** | Entre `table--3` et `steps--4` | Grille de décision pour un dossier complexe |
| 3 | FAQ +1 : **« Faut-il un seul assureur pour tout le groupe ? »** — ni oui ni non : vue consolidée et arbitrages d’un côté, spécialisation par risque de l’autre ; à arbitrer entité par entité | FAQ existante | Objection « un seul contrat suffit-il ? » traitée sans promesse |

---

### Synthèse lot 2 : ~14 enrichissements sur 5 pages — AUCUNE modification avant accord

> **Densité éditoriale exigée (demande utilisateur du 17/12/2026)** : chaque page du lot sera
> approfondie au-delà de la simple section — paragraphes de fond, encadrés pratiques (modèles,
> checklists, chronologies), tableaux de décision, réponses de FAQ substantielles. Cible : pages
> de **1 200 à 1 800 mots** (moyenne actuelle du lot : 759). Sans remplissage : chaque bloc doit
> apporter une connaissance, une méthode ou un réflexe nouveau, sourcé ou pratique.

---

## D. Formats éditoriaux prévus (design actuel conservé)

- `rich-section--copy` : paragraphes approfondis ; `--list` : listes structurées ; `--steps` : étapes ;
  `--criteria` : comparatifs/critères ; `--table` : tableaux ; FAQ = `details/summary` existants.
- Encadrés : composant `validation-note` ou `editorial-lead` selon la page (jamais de nouveau CSS).
- **H2 informatifs** (pas de « Fonctionnement » vague) ; titres ≤ naturels, pas de sur-optimisation.
- CTA :3 par page maximum (structure actuelle respectée) ; libellés variés ; **jamais Comparateur Pro présenté comme assureur**.

## D. Lot 3 — Plan éditorial : Santé & protection sociale (P012–P021)

**Statut : PLAN ACCORDÉ, RÉALISÉ ET VALIDÉ LE 17/12/2026 (PR #22).** (Lots 1 et 2 accordés et fusionnés. Lot 3 = plan ci-dessous, aucune modification avant accord.)

**Périmètre : 10 pages** (7 255 mots au total, cible 1 200–1 800 mots/page → ~13 000–15 000 mots, +80 %). Plus gros lot de la mission (10 = maximum autorisé).

**P012** `/assurances/sante-prevoyance/` — 808 mots, 6 FAQ.
**P013** `/assurances/sante-prevoyance/sante-independants/` — 762 mots, 6 FAQ.
**P014** `/assurances/sante-prevoyance/prevoyance-independants/` — 826 mots, 6 FAQ.
**P015** `/assurances/sante-prevoyance/prevoyance-dirigeant/` — 775 mots, 6 FAQ.
**P016** `/assurances/sante-prevoyance/prevoyance-collective/` — 674 mots, 6 FAQ.
**P017** `/assurances/sante-prevoyance/mutuelle-collective/` — 698 mots, 6 FAQ.
**P018** `/assurances/sante-prevoyance/protection-sociale-collective/` — 714 mots, 6 FAQ.
**P019** `/assurances/sante-prevoyance/loi-madelin/` — 958 mots, 6 FAQ (page de référence, garde-fous stricts).
**P020** `/assurances/protection-sociale/` — 496 mots, 6 FAQ.
**P021** `/assurances/epargne-retraite/` — 544 mots, 6 FAQ.

### R10–R15 (nouvelles sources, consultées 17/12/2026)

**R10 — Ameli : Complémentaire santé solidaire** (pages 31/03/2026 et 13/03/2026) :
- Conditions de ressources selon la composition du foyer → simulateur officiel `mesdroitssociaux.gouv.fr` (**ne pas figer les plafonds en texte** : ils évoluent, renvoi au simulateur).
- Gratuit ou participation ≤ 1 €/jour (8–30 €/mois max) selon ressources ; valable 1 an, renouvelable ; attribution automatique pour les allocataires RSA.
- **Bénéficiaires CSS : dispense d'adhésion au contrat collectif obligatoire de l'employeur** ; résiliation possible d'une mutuelle individuelle.

**R11 — Service-Public : PUMA (F739, vérifié 26/02/2024)** :
- **Aucune condition d'activité minimum** pour être remboursé de ses frais de santé (code sécu. L160-1 à L160-7) ; l'activité professionnelle suffit.

**R12 — Service-Public Entreprendre : F33754 mutuelle employeur (vérifié 20/01/2026)** :
- Obligation pour tout employeur du privé (hors employeur à domicile) d'offrir une couverture santé collective **à tous les salariés**, quelle que soit l'ancienneté.
- 3 conditions : **part employeur ≥ 50 %**, **panier de soins minimum** (tiers payant, service d'assistance, prévention), **contrat responsable**.
- Dispenses : CDD/intérim < 3 mois → santé payante ; temps partiel ≤ 15 h/sem. ; contrat individuel déjà en cours à la mise en place ; bénéficiaire CSS ; **depuis avril 2024 : ayant-droit d'un autre contrat collectif (option ou obligation) → renonciation possible**.

**R13 — Ameli : IJ des indépendants** (22/02/2023 artisans-commerçants ; 01/06/2026 profession libérale) :
- **12 mois d'affiliation continue** dans l'activité ; carence de 3 jours (IJ dues à compter du 4e jour) ; arrêt prescrit et activité arrêtée.
- Calcul : **1/730e du revenu d'activité annuel moyen (Raam)**, moyenne des 3 années civiles précédentes, plafonnée à 3 × PASS ; IJ pro libérale **max 197,51 € brut au 01/01/2026** ; CSG 6,2 % + CRDS 0,5 %.
- **AT/MP non couverts automatiquement** pour les indépendants → assurance individuelle volontaire (guide Ameli 12/2025 : 5 étapes dont adhésion AT/MP).
- IJ versées ~tous les 14 jours ; relevés IJ valident les droits retraite (les conserver).

**R14 — Service-Public : IJ salarié et régime fiscal** (F3053 ; F3152 vérifié 06/06/2024) :
- IJ salarié : carence 3 jours ; **maintien de salaire par l'employeur** = ancienneté ≥ 1 an, certificat sous 48 h, versement dès le 8e jour (1er jour si AT/MP) ; durées légales par ancienneté : 60 jours (1-5 ans) → 180 jours (31 ans et +), fractionnées 90 %/66,66 %.
- Fiscalité : IJ maladie et complément employeur imposables ; **IJ AT/MP exonérées à 50 %** ; indemnités d'assurance facultative exonérées ; complément prévoyance obligatoire imposable.

**R15 — Service-Public : PER et épargne salariale** (F36526 ; A12510) :
- **PER individuel** (loi Pacte) : ouvert à tous sans condition ; versements déductibles du revenu imposable dans un plafond annuel (principe : 10 % des bénéfices BIC/BA/BNC dans la limite légale — renvoi à la fiche, **ne pas figer les montants**) ; sortie en capital et/ou rente ; déblocage anticipé uniquement dans des cas limités (accident de la vie…) ; succession : abattement 152 500 €.
- **Épargne salariale** : PEE — indisponible 5 ans sauf cas de déblocage (mariage, naissance, résidence principale, surendettement…) ; Perco — bloqué jusqu'à la retraite, sortie en rente (ou capital si l'accord le prévoit).
- **« Mes contrats épargne retraite »** sur le compte info-retraite : liste des contrats PER/Perco/Perp détenus.

### Apports par page (cibles denses, sourcées)

| Page | Sections ajoutées (1 200–1 800 mots visés) | Ancre |
|---|---|---|
| **P012** hub | *« Ce que l'assurance maladie couvre et ce qui reste à charge »* (R11 + R10 : PUMA, CSS gratuit ou ≤ 1 €/jour, simulateur) ; *« Santé, prévoyance, fiscalité : les trois plans de lecture »* (existant approfondi) | Après `criteria`, avant `list--2` |
| **P013** santé indépendants | *« Être remboursé comme un salarié : ce que dit la loi »* (R11) ; *« Arrêt maladie : conditions et délai de carence »* (R13 : 12 mois, 4e jour, 1/730e Raam, CSG/CRDS) ; *« AT/MP : le risque non couvert »* (R13 volontaire) | Après `criteria`, avant `list--2` |
| **P014** prévoyance indépendants | *« Calculer ses IJ avant d'en avoir besoin »* (R13 complet : Raam, plafond 3 × PASS, 197,51 € au 01/01/2026, simulateur) ; *« Indépendant vs salarié : deux protections »* (R13 vs R14) ; *« Au-delà de l'arrêt : invalidité et décès »* | Après `criteria`, avant `list--2` |
| **P015** prévoyance dirigeant | *« TNS ou assimilé-salarié : deux protections différentes »* (R13 vs R14 : ancienneté, maintien, carence) ; *« Prévoyance personnelle du dirigeant et de l'entreprise »* ; *« Fiscalité des indemnités »* (R14) | Après `criteria`, avant `criteria2` |
| **P016** prévoyance collective | *« Ce que la loi impose déjà : le maintien de salaire »* (R14 complet : ≥ 1 an, 48 h, 8e jour, barème 60→180 jours) ; *« Lire un régime collectif : IJ, invalidité, décès »* ; *« Obligatoire, conventionnel, facultatif »* | Après `criteria`, avant `list--2` |
| **P017** mutuelle collective | *« Le cadre légal de la mutuelle d'entreprise »* (R12 complet : tous salariés, ≥ 50 %, panier de soins, contrat responsable) ; *« Dispenses d'adhésion : qui, quand, comment »* (R12, dont avril 2024) ; *« CSS : la dispense par les ressources »* (R10) | Après `criteria`, avant `list--2` |
| **P018** protection sociale collective | *« Trois volets, trois logiques : santé, prévoyance, retraite »* (R12 + R14 + Agirc-Arrco) ; *« Droits des salariés : dispenses, cumuls, fiscalité »* (R10, R14) | Après `criteria`, avant `list--2` |
| **P019** loi Madelin | *« Déduction, plafonds, restitution : lire le dispositif »* (**renvoi aux 3 liens déjà présents** — aucun nouveau lien, aucun plafond, aucune amende, aucun délai) ; *« Madelin retraite et PER : deux produits, deux régimes »* (R15 sans montants figés) ; obligatoire/facultatif | Après `criteria`, avant `list--2` |
| **P020** protection sociale | *« Les quatre piliers : maladie, prévoyance, retraite, famille »* (R11 + R13 + R14) ; *« Salarié, indépendant, dirigeant : qui couvre quoi »* (comparatif sourcé) | Après `criteria`, avant `list--2` |
| **P021** épargne retraite | *« PER individuel : principe, fiscalité, sortie »* (R15) ; *« PEE et Perco : l'épargne d'entreprise »* (R15 : 5 ans, déblocages, bloqué retraite) ; *« Retrouver ses contrats : info-retraite »* (R15) | Après `criteria`, avant `list--2` |

Chaque page : **+1 FAQ** (6 → 7) avec réponse sourcée, **JSON-LD synchronisé**.

### Gardes-fous lot 3

- **Madelin (P019)** : liens officiels **uniquement les 3 déjà dans la page** (LEGIARTI000047288764, BOFiP pgp/4627-PGP, impots.gouv.fr) ; **L114-2 : aucun plafond, aucune amende, aucun délai** ; aucune simulation chiffrée ; aucune promesse fiscale.
- **Aucun montant inventé** : chaque chiffre vient de R10–R15 avec sa date (197,51 € = 01/01/2026 ; barème maintien = Service-Public ; plafonds CSS/PER → renvoi aux fiches officielles, pas de chiffre figé).
- Distinguer **obligatoire** (mutuelle ≥ 50 %, maintien de salaire légal) / **contractuel** (convention collective) / **facultatif** (prévoyance individuelle, AT/MP volontaire).
- **Interdits** : Comparateur Pro jamais assureur ; pas de faux témoignage/partenaire ; pas de délai d'alan ; pas de tarif moyen sans source ; texte non répété entre les 10 pages.
- H1 ≤ 65 c. ; title ≤ 75 ; meta ≤ 165 ; FAQ ≤ 7 ; ancres uniques (`rich-section--x data-reveal="true"`) ; style/composants conservés ; lots 1–2 intacts.
- Contrôles avant rapport : liens (0 mort), rendu (200 + captures), JSON-LD, CTA intacts.

## E. Contrôles exigés avant rapport de lot

Cohérence éditoriale · fiabilité des sources (trace dans `RECHERCHES_SOURCES_OFFICIELLES.md`) ·
absence de répétition inter-pages · titres · liens (test 0 mort) · rendu (curl 200 + vérification visuelle) ·
CTA intacts · **aucun chiffre/délai/tarif inventé**.


## G. Lot 5 — Plan éditorial : RC & cyber (P027–P031)

**Statut : PLAN ACCORDÉ, RÉALISÉ ET VALIDÉ LE 18/12/2026 (PR #25).**

**Périmètre : 5 pages** (4 241 mots, cible 1 200–1 800 → ~7 000 mots, +65 %).
*Correction de périmètre : le tableau indiquait « P028–P032 », mais le `SUIVI` classe P032 `/assurances/multirisque-pro/` au **lot 06** — SUIVI fait foi, tableau corrigé.*

**P027** `/assurances/rc-pro/` — 1 001 mots, 6 FAQ (page hub).
**P028** `/assurances/rc-pro/rc-exploitation/` — 826 mots, 6 FAQ.
**P029** `/assurances/rc-pro/rc-dirigeants/` — 761 mots, 6 FAQ.
**P030** `/assurances/rc-pro/rc-medicale/` — 794 mots, 6 FAQ.
**P031** `/assurances/cyber/` — 859 mots, 6 FAQ.

### R19–R22 (nouvelles sources, consultées 17/12/2026)

**R19 — Cybermalveillance.gouv.fr** (fiches rançongiciel du 23/11/2026 et piratage du 05/11/2026) :
- Conduite à tenir : alerte du service/prestataire, parcours d’assistance 17cyber.gouv.fr, **registre des événements et actions**, conservation des preuves, **plainte avant la réinstallation** des appareils.
- **Loi n° 2023-22 du 24 janvier 2023, article 5** : dans le cadre d’une assurance cyber, **déposer plainte dans les 72 heures** à compter de la connaissance de l’attaque est une condition pour être indemnisé.
- **CNIL** : notification dans les **72 heures** (article 33 RGPD) si des données personnelles ont été consultées, modifiées ou détruites ; information individuelle des personnes si le risque est élevé (article 34).
- **Ne pas payer la rançon** ; déclaration du sinistre à l’assureur ; 3018 / Info Escroqueries pour l’accompagnement.

**R20 — Légifrance : article L113-2 du code des assurances** (LEGIARTI000035731302, version en vigueur depuis le 01/04/2018) :
- Obligations de l’assuré : payer la prime ; répondre exactement aux questions de déclaration du risque ; déclarer les **circonstances nouvelles** qui aggravent ou créent des risques — par lettre recommandée, dans les **15 jours** de la connaissance ; **avis du sinistre dès connaissance et au plus tard selon le contrat, sans pouvoir être inférieur à cinq jours ouvrés** (2 jours ouvrés en cas de vol).
- **Déchéance pour déclaration tardive** : seulement si une clause le prévoit, si elle est en caractères très apparents, si l’assureur **prouve le préjudice** causé par le retard, et si le retard n’est pas dû au cas fortuit ou à la force majeure.
- L114-1 : les actions se prescrivent par **deux ans** à compter de l’événement (L114-2 : la réclamation écrite interrompt — déjà tracé en R2 du lot 1).

**R21 — Service-Public : « Déclarer le sinistre à son assureur »** (fiche + modèle de lettre, R33756) : la déclaration se fait de préférence par écrit, avec descriptif précis, photographies, factures et coordonnées du tiers le cas échéant.

**R22 — Légifrance : article L1142-2 du code de la santé publique** (section LEGISCTA000006185260) :
- **Obligation d’assurance** : professionnels de santé libéraux, établissements, services et organismes de soins, producteurs de produits de santé → assurance de leur responsabilité civile ou administrative pour les dommages subis par des tiers (atteintes à la personne) dans le cadre de l’activité.
- Les contrats peuvent prévoir des **plafonds de garantie, dont les minima sont fixés par décret en Conseil d’État** (ne pas citer de montant : le décret fait foi).
- **Base réclamation** (art. L251-2 du code des assurances) : l’assureur en cours au moment de la **première réclamation** prend le sinistre, quelle que soit la date des faits ; la garantie subséquente de l’ancien contrat court pendant au moins cinq ans après résiliation ; un fait est « connu » quand l’assureur est informé du dommage et d’un fait engageant sa responsabilité.
- **Sanctions** : manquement à l’obligation d’assurance → sanctions disciplinaires par l’instance compétente (L1142-25).

### Apports par page

| Page | Sections ajoutées (cible 1 200–1 800) | Source |
|---|---|---|
| **P027** hub RC pro | *« Déclarer un sinistre : le calendrier légal »* (R20 : avis ≥ 5 j ouvrés, 2 j vol, circonstances nouvelles 15 j LR, 3 conditions de déchéance, prescription 2 ans) ; *« RC pro : distinguer les garanties avant de comparer »* (RC exploitation / dirigeants / médicale, obligation selon métier via annuaire INPI R8) | R20, R21 |
| **P028** rc-exploitation | *« L’activité change : déclarer les circonstances nouvelles »* (R20 : 15 jours, LR, aggravation/création de risque) ; *« Après le sinistre : le dossier à constituer »* (R21 : descriptif, photos, factures, tiers, écrit) — angle terrain, distinct de P027 | R20, R21 |
| **P029** rc-dirigeants | *« RC exploitation ≠ RC dirigeants : séparer les rôles »* (faute de gestion vs dommages d’exploitation, personnes couvertes selon le contrat) ; *« Ce que l’entreprise couvre, ce que le dirigeant doit vérifier »* (préposés, mandat, garantie personnelle) | cadre R4 (lot 1) + lecture contrat |
| **P030** rc-medicale | *« L’obligation d’assurance du professionnel de santé »* (R22 : L1142-2, libéraux et établissements, sanctions disciplinaires) ; *« Base réclamation et garantie subséquente »* (R22 : L251-2, 1er assureur au moment de la réclamation, 5 ans, fait connu) ; plafonds = « minima fixés par décret », **aucun montant cité** | R22 |
| **P031** cyber | *« Trois horloges après une attaque »* (R19 : plainte 72 h loi 2023-22 art. 5 pour l’indemnisation, CNIL 72 h art. 33 RGPD, déclaration assureur ≥ 5 j L113-2 — formulations distinctes de la FAQ CNIL existante) ; *« Après l’attaque : la conduite à tenir »* (R19 : ne pas payer, 17cyber, registre, preuves avant réinstallation, déclaration sinistre) | R19, R20 |

Chaque page : **+1 FAQ** (6 → 7), JSON-LD synchronisé.

### Gardes-fous lot 5

- **Délais** uniquement ceux des textes cités avec leur référence : 5 jours ouvrés / 2 jours (vol) / 15 jours (circonstances) / 72 heures (CNIL, plainte cyber) / 2 ans (prescription) — jamais de délai inventé ni de « délai d’alan ».
- **Aucun montant de plafond RC médicale** (le décret fait foi) ; minima RC pro intermédiaires = R4 du lot 1 déjà présent — ne pas dupliuer le texte du lot 1.
- **Cyber** : ne pas recopier la FAQ existante « notification CNIL 72 heures » ; la section traite les **trois** obligations distinctement et autrement.
- Distinction obligatoire (RC santé, déclaration) / contractuel (délais du contrat ≥ minima légaux) / facultatif (garanties optionnelles) ; Comparateur Pro jamais assureur ; pas de faux promesse d’indemnisation.
- H1 ≤ 65 c. ; title ≤ 75 ; meta ≤ 165 ; FAQ ≤ 7 ; anres uniques ; style/composants conservés ; lots 1–4 intacts.

## F. Lot 4 — Plan éditorial : Épargne & retraite (P022–P026)

**Statut : PLAN ACCORDÉ, RÉALISÉ ET VALIDÉ LE 17/12/2026 (PR #23).**

**Périmètre : 5 pages** (4 150 mots, cible 1 200–1 800 mots/page → ~7 000 mots, +70 %).
*Correction de périmètre : le tableau des recherches indiquait « P022–P027 », mais le `SUIVI` classe P027 `/assurances/rc-pro/` au **lot 05** — le SUIVI fait foi, le tableau est corrigé.*

**P022** `/assurances/epargne-retraite/retraite-dirigeant/` — 772 mots, 6 FAQ.
**P023** `/assurances/epargne-retraite/per-individuel/` — 842 mots, 6 FAQ.
**P024** `/assurances/epargne-retraite/retraite-collective/` — 963 mots, 6 FAQ.
**P025** `/assurances/epargne-retraite/epargne-salariale/` — 861 mots, 6 FAQ.
**P026** `/assurances/epargne-retraite/gestion-patrimoine-dirigeants/` — 712 mots, 6 FAQ.

### R16–R18 (nouvelles sources, consultées 17/12/2026)

**R16 — Service-Public Entreprendre : épargne salariale** (A18150 du 25/03/2025 ; F2141 et F2140 au 01/01/2026 ; F31532 au 01/01/2026 ; A16971 du 16/06/2024) :
- **Participation** : obligatoire dans les entreprises ayant employé ≥ 50 salariés sans interruption pendant les 5 dernières années ; formule légale `RSP = [½(B − 5 % C)] × [S/V]` ; **plafond individuel 36 045 € pour 2026** (75 % du PASS) ; exonération d’IR si placée dans un plan sous 15 jours ; indisponibilité 5 ans (PEE/PEI) ou jusqu’à la retraite (Perco) ; cas de déblocage anticipé.
- **Intéressement** : facultatif (accord ou décision unilatérale) ; plafond global 20 % de la masse salariale ; **36 045 € par salarié en 2026** ; le salarié dispose de 15 jours pour demander un paiement immédiat ; versement au plus tard le dernier jour du 5ᵉ mois après clôture ; placement automatique dans le PEE en cas de silence.
- **Prime de partage de la valeur** : jusqu’à **3 000 €/an** (6 000 € si accord d’intéressement/de participation en place) ; dérogation pour les < 50 salariés et salariés < 3 SMIC jusqu’au 31/12/2026 ; expérimentation 11–49 salariés (bénéfice net ≥ 1 % du CA sur 3 exercices) depuis le 01/01/2025.
- **Forfait social** : taux standard **20 %**, taux réduits 8 % / 10 % / 16 % (16 % pour les versements alimentant un Perco) ; seuils 11 / 50 / 250 salariés appréciés sur 5 années consécutives ; exonération des contributions employeur finançant l’intéressement et la participation.

**R17 — Service-Public : retraite et carrière pluri-régimes** (F35063, vérifié 01/09/2023 ; info-retraite) :
- Pour le taux plein avant l’âge du taux plein automatique, c’est la **durée d’assurance totale, tous régimes confondus**, qui est prise en compte (salariés, indépendants, agents publics…).
- **Relevé de carrière** et simulations disponibles sur le compte **info-retraite** (Mon compte retraite) ; nombre de trimestres exigé selon la date de naissance.
- Les professions libérales relèvent de la **CNAVPL** (et caisses de régimes professionnels) — une carrière de dirigeant peut donc croiser Cnav, SSI et CNAVPL : l’estimation doit agréger les trois.

**R18 — impots.gouv.fr / BOFiP : cession et départ à la retraite du dirigeant** (questions du 26/10/2026 et 03/09/2026 ; BOI-BIC-PVMV-40-20-20-30 du 11/05/2022) :
- **Abattement fixe 500 000 €** (art. 150-0 D ter du CGI) sur le gain net d’une cession de titres de société IS au départ à la retraite du dirigeant, sous conditions cumulatives : PME européenne (< 250 salariés et < 50 M€ de CA ou < 43 M€ de bilan), 5 ans d’activité continue, **5 ans de fonctions de direction**, **≥ 25 % des droits**, titres détenus ≥ 1 an, **cessation des fonctions dans les 2 ans avant ou après la cession**, formulaire **2074 DIR**. Prolongé jusqu’au **31/12/2031** (loi de finances pour 2025) ; **600 000 €** pour les cessions échelonnées sur 3 ans (à compter du 01/01/2025). Prélèvements sociaux dus sur le gain avant abattement.
- **PFU** : 12,8 % d’IR + 18,6 % de prélèvements sociaux pour les cessions depuis le 01/01/2025 (17,2 % avant), sauf option globale pour le barème progressif ; l’abattement fixe se cumule avec le PFU, pas avec l’abattement proportionnel.
- **Art. 151 septies A** : exonération des plus-values professionnelles de cession d’une entreprise individuelle IR au départ à la retraite : 5 ans d’activité, cessation de fonctions + droits à la retraite dans les 2 ans, cédant < 50 % du cessionnaire.
- **Exonération selon le prix** : totale jusqu’à 500 000 €, partielle de 500 000 € à 1 000 000 € (PME conformes).

### Apports par page

| Page | Sections ajoutées (cible 1 200–1 800 mots) | Source |
|---|---|---|
| **P022** retraite dirigeant | *« Lire sa carrière tous régimes confondus »* (R17 : taux plein = durée totale, Cnav/SSI/CNAVPL, relevé info-retraite) ; *« Céder au départ à la retraite : ce que le texte prévoit »* (R18 : abattement fixe, conditions, 2074 DIR — chiffres datés) | R17, R18 |
| **P023** PER individuel | *« Transférer plutôt que cumuler »* (R15 : transfert épargne salariale → PER, assurance-vie → PER, sans perte des droits acquis selon les cas) ; *« Déduction : lire le plafond en vigueur, pas une valeur recopiée »* (R15, angle procédure — formulation distincte de P021) | R15 |
| **P024** retraite collective | *« Trois régimes, trois obligations »* (Agirc-Arrco obligatoire salarié ; PEREC ; PER collectif facultatif) ; *« Alimenter le plan : participation, intéressement, abondement »* (R16 : exonérations, indisponibilité, forfait social 16 % Perco) | R16 |
| **P025** épargne salariale | *« Participation : pour qui, comment, jusqu’à quel plafond »* (R16 : ≥ 50 salariés/5 ans, formule légale, 36 045 € en 2026, placement sous 15 jours) ; *« Intéressement et prime de partage de la valeur »* (R16 : accord/DUE, 20 % masse salariale, 15 jours, 3 000/6 000 €, seuil 1 % CA) ; *« Le forfait social en clair »* (F31532 : 20 %, 8/10/16 %, seuils 11/50/250 sur 5 ans) | R16 |
| **P026** gestion patrimoine dirigeants | *« Céder pour partir : l’abattement fixe et ses conditions »* (R18 : 500 000 €/600 000 €, 5 ans direction, 25 %, 2 ans, prolongation 2031, prélèvements avant abattement) ; *« Cessation d’activité : les exonérations du texte »* (R18 : 151 septies A, seuils 500 k/1 M€, PFU 12,8 + 18,6 %) | R18 |

Chaque page : **+1 FAQ** (6 → 7) sourcée, JSON-LD synchronisé.

### Gardes-fous lot 4

- Tous les montants sont **datés et attribués** (36 045 € = 2026 ; 18,6 % = cessions ≥ 01/01/2025 ; 500 000 € = art. 150-0 D ter) ; **jamais de valeur sans sa date** ; pas de « plafond » présenté comme permanent.
- **Pas de conseil patrimonial personnalisé** ni de simulation de rendement ; P026 décrit les **dispositifs du texte**, jamais une stratégie « optimisée ».
- Aucun tarif, prime moyenne ou promesse de rendement sans source ; Comparateur Pro jamais assureur ; pas de délai d’alan.
- Répétitions à éviter **avec P021/P019 (lot 3)** : sortie/déblocage du PER et lecture fiscale déjà traités — P023 s’axe sur le **transfert** et la **procédure de déduction**.
- H1 ≤ 65 c. ; title ≤ 75 ; meta ≤ 165 ; FAQ ≤ 7 ; ancres uniques ; style/composants conservés ; lots 1–3 intacts.

## H. Lot 6 — Plan éditorial : Multirisque pro & locaux (P032–P040)

**Statut : PLAN RÉDIGÉ — en attente d'accord.** (Aucune modification HTML avant accord.)

**Périmètre : 9 pages** (8 659 mots, cible 1 200–1 800 → ~13 000 mots, +50 %). FAQ 6 → 7 par page (HTML + JSON-LD).

| Page | Path | Mots | Sections ajoutées (2/page) | Source |
|---|---|---|---|---|
| **P032** | `/assurances/multirisque-pro/` | 914 | *« Locataire, propriétaire : qui doit assurer »* + *« Ce qu'une multirisque regroupe — et ne remplace pas »* | R26, R28 |
| **P033** | `.../locaux-professionnels/` | 1 096 | *« Le bail écrit la répartition »* + *« Garanties de plein droit : ce qu'on ne peut pas retirer »* | R26, R28 |
| **P034** | `.../locaux-professionnels/bureaux/` | 840 | *« Vol en bureaux : ce que le contrat exige »* + *« Vétusté et indemnité : le plafond de la valeur »* | R27 (L121-1) |
| **P035** | `.../locaux-professionnels/entrepot/` | 835 | *« Le stock : capital déclaré et sous-assurance »* (L121-1) + *« Protections exigées : le contrat conditionne la couverture »* | R27 |
| **P036** | `.../locaux-professionnels/local-commercial/` | 868 | *« Le risque locatif : la présomption de l'article 1733 »* + *« Après le sinistre : les nouveaux délais d'indemnisation »* | R26, R27 (L121-18) |
| **P037** | `.../locaux-professionnels/pno-professionnel/` | 874 | *« PNO ≠ multirisque : deux cibles »* + *« Locataire, copropriétaire, occupant : qui répond quoi »* | R26, R27 |
| **P038** | `.../locaux-professionnels/usine-locaux-industriels/` | 819 | *« Déclarer l'activité exactement : L113-8 vs L113-9 »* + *« Cat nat & techno : ce qui entre, ce qui sort »* | R27, R28 |
| **P039** | `/assurances/multirisque-pro/materiel-marchandises/` | 664 | *« Vol : la garantie tient à ses conditions »* + *« Valeur assurée et moment du sinistre »* | R27 (L121-1, L113-9) |
| **P040** | `/assurances/multirisque-pro/perte-exploitation/` | 749 | *« La PE suit toujours un dommage matériel »* + *« Délais de l'indemnisation : ce que dit la loi »* | R28, R27 (L121-18) |

### Gardes-fous lot 6
- **Aucun montant de franchise/chiffre sans source primaire** : pas de « 1 140 € » ni seuil IRSI issus de sites secondaires — renvoyer aux conditions particulières et au code.
- **L121-18** toujours cité avec sa réserve : loi 2026-403 du 26/05/2026, application après publication du décret d'application (contrats conclus/reconduits postérieurs).
- **L113-8 vs L113-9** strictement distingués : intention → nullité + primes acquises ; bonne foi → maintien/surprime ou résiliation 10 j LR, ou réduction proportionnelle après sinistre.
- **1733 CC** : présomption de responsabilité du locataire pour l'incendie, sauf preuve de cas fortuit, force majeure, vice de construction ou feu venu d'une maison voisine.
- **F38603** : cat nat/techno de plein droit, arrêté interministériel requis, exclusions constructions annexes, > 500 logements pour la cat techno.
- Ne pas dupliquer le L113-2 du lot 5 (renvoi bref) ; ne pas réécrire les clauses générales existantes ; Comparateur Pro jamais assureur ; distingué obligatoire (local locataire, véhicules) / contractuel (bail, protections) / facultatif (PE, bris de glace) ; H1 ≤ 65, title ≤ 75, meta ≤ 165, FAQ 7, ancres uniques.

## I. Lot 7 — Plan éditorial : Construction & protection juridique (P041–P045)

**Périmètre : 5 pages** (4 101 mots, cible 1 200–1 800 → ~7 500 mots, +85 %). FAQ 6 → 7 par page (HTML + JSON-LD).

| Page | Path | Mots | Sections ajoutées (2/page) | Source |
|---|---|---|---|---|
| **P041** | `/assurances/construction/` | 990 | *« Trois garanties, trois durées : le calendrier légal »* + *« Qui doit s'assurer, qui doit souscrire »* | R29, R30 |
| **P042** | `.../construction/decennale/` | 756 | *« L'attestation : ce que le texte impose d'y lire »* + *« Activités déclarées et ouverture de chantier : les deux limites »* | R30 |
| **P043** | `.../construction/dommages-ouvrage/` | 773 | *« Les délais de l'assureur, texte en main »* + *« Ce que la DO ne remplace pas »* | R30, R29 |
| **P044** | `.../construction/tous-risques-chantier/` | 763 | *« Une assurance de choses, pas de responsabilité »* + *« TRC, DO, décennale : trois moments, trois contrats »* | R32, R30 |
| **P045** | `/assurances/protection-juridique/` | 819 | *« Le sinistre n'est pas l'accident : c'est le refus »* + *« Libre choix de l'avocat : ce que la loi garantit »* | R31 |

### Détail des apports
- **P041** : les trois garanties légales et leur point de départ (réception, avec ou sans réserves), durées 1/2/10 ans, la RAR comme mode de mise en œuvre, la cause étrangère exonératoire, l'exclusion des sous-traitants du champ (F2958) ; puis le partage des obligations : L241-1 (chaque constructeur, à l'ouverture de tout chantier, clause de maintien), L242-1 (maître d'ouvrage, avant ouverture), L243-1-1 (ouvrages exclus et existants sauf incorporés), L243-2 (attestations jointes aux devis et factures, arrêté), L243-3 (sanction).
- **P042** : contenu et portée de l'attestation (modèle d'arrêté, validité, activités, montants, identité), son annexion aux actes de transfert de propriété ou de jouissance dans les 10 ans (L243-2 al. 3) ; puis les deux limites opérationnelles : seules les activités déclarées sont couvertes et la garantie s'attache aux travaux dont l'ouverture de chantier tombe dans la période de validité du contrat (L241-1).
- **P043** : déroulé des délais L242-1 — 60 jours pour le principe, 90 jours pour l'offre (provisionnelle possible), 15 jours pour le règlement après acceptation, prolongation motivée de 135 jours maximum subordonnée à l'accord exprès de l'assuré, majoration au double du taux de l'intérêt légal en cas de dépassement ou d'offre manifestement insuffisante ; prise d'effet après le délai de parfait achèvement, avec les deux cas de garantie anticipée. Puis ce que la DO ne fait pas : elle préfinance sans recherche de responsabilité, elle n'exonère pas le constructeur, les désordres doivent aussi être notifiés à l'assureur DO (F2958).
- **P044** : la TRC comme assurance de dommages indemnitaire — réparation sans recherche préalable de responsabilité, couverture des travaux dès l'ouverture et des matériaux dès leur arrivée, période limitée au chantier jusqu'à la réception, obligation d'informer l'assureur en cas de prolongation, exclusions à vérifier (intempéries, explosion). Puis la ligne de partage avec la DO et la décennale.
- **P045** : la définition légale du sinistre (le refus opposé à une réclamation), les consultations et actes antérieurs à la déclaration (pas de déchéance, mais pas de prise en charge sauf urgence), le contrat distinct ou chapitre distinct avec prime identifiée ; puis le libre choix de l'avocat (contrat qui le stipule, interdiction pour l'assureur de proposer un nom sans demande écrite, avocat obligatoire quand la partie adverse est défendue, honoraires fixés entre l'avocat et son client).

### Gardes-fous lot 7
- **Aucun tarif ni taux** : pas de prime, pas de pourcentage du montant des travaux, pas de franchise TRC — les fourchettes trouvées sur des sites de courtage sont secondaires et restent hors du site.
- **TRC jamais présentée comme obligatoire** : facultative, éventuellement exigée par le marché ou le financeur — le texte ne l'impose pas.
- **Décennale ≠ DO** : la première est l'assurance du constructeur (L241-1), la seconde celle du maître d'ouvrage (L242-1) — jamais interchangeables, jamais « l'assurance qui couvre pendant 10 ans » pour la DO.
- **Délais DO** cités dans l'ordre du texte (60 / 90 / 15 j, supplément 135 j max) avec la mention de la majoration légale ; **pas de délai de carence** ni de délai d'instruction inventé pour la protection juridique.
- **Sous-traitants** : exclus du champ de la garantie décennale (F2958) — formulation prudente, sans affirmer qu'ils n'ont aucune responsabilité.
- **Sanction L243-3** citée avec son exception (personne physique construisant pour elle-même ou sa famille).
- Ne pas dupliquer le L113-2 du lot 5 ni le L121-1 du lot 6 ; H1 ≤ 65, title ≤ 75, meta ≤ 165, FAQ 7, ancres uniques, variantes de formulation dès qu'un même texte légal est cité sur deux pages.

## J. Lot 8 — Plan éditorial : Véhicules professionnels & activité (P046–P050)

**Périmètre : 5 pages** (3 680 mots, cible 1 200–1 800 → ~7 000 mots, +90 %). FAQ 6 → 7 par page (HTML + JSON-LD).

| Page | Path | Mots | Sections ajoutées (2/page) | Source |
|---|---|---|---|---|
| **P046** | `/assurances/vehicules-pro/` | 907 | *« L'obligation porte sur le véhicule, pas sur le chauffeur »* + *« Usage privé, usage professionnel : ce que la déclaration change »* | R34, R33 |
| **P047** | `.../vehicules-pro/auto-utilitaire/` | 685 | *« Le contenu du véhicule : une garantie à part »* + *« Garde, conduite, prêt de volant : qui le contrat couvre »* | R33, R34 |
| **P048** | `.../vehicules-pro/flotte-automobile/` | 722 | *« Aucun régime légal de la flotte : véhicule par véhicule »* + *« Entrées et sorties de parc : la discipline des attestations »* | R34, R33 |
| **P049** | `.../vehicules-pro/marchandises-transportees/` | 709 | *« Le voiturier est garant de la marchandise »* + *« Trois jours, un an : les délais qui décident d'un recours »* | R35 |
| **P050** | `/assurances/activite-professionnelle/` | 657 | *« Trois familles d'obligations selon ce que vous utilisez »* + *« Ce qui reste facultatif, et comment le documenter »* | R33 |

### Détail des apports
- **P046** : obligation de couvrir la responsabilité civile de tout véhicule terrestre à moteur pour circuler, définition légale (remorque même non attelée, fauteuil roulant automoteur exclu), couverture de la responsabilité de toute personne ayant la garde ou la conduite même non autorisée, exceptions des professionnels de la réparation, de la vente et du contrôle, couverture des passagers, exclusion des auteurs de vol, subrogation, statut de tiers des proches et des élèves conducteurs, sanction de 3 750 € pour circulation sans assurance ; puis la déclaration d'usage : chaque véhicule utilisé dans le cadre professionnel doit être assuré, l'assurance couvre les déplacements professionnels, la formule de base peut être complétée par vol, incendie ou bris de glace.
- **P047** : la responsabilité civile automobile couvre les tiers, pas les biens transportés ; le contenu du véhicule et le matériel embarqué relèvent d'une garantie distincte, à identifier dans les conditions ; puis la question des conducteurs : le contrat couvre la conduite même non autorisée dans les limites du texte, les professionnels de l'automobile exceptés, et les conducteurs déclarés doivent correspondre à l'usage réel.
- **P048** : la flotte n'a pas de régime légal propre — l'obligation s'apprécie véhicule par véhicule ; un contrat de flotte est une organisation contractuelle (échéance commune, gestion centralisée, tarification sur l'expérience du parc), sans seuil fixé par la loi ; puis la tenue du parc : entrées et sorties à déclarer, attestations par véhicule, cohérence entre immatriculations, usages et conducteurs.
- **P049** : le voiturier est garant de la perte hors force majeure et des avaries hors vice propre ou force majeure, toute clause contraire étant nulle ; puis les délais : protestation motivée dans les trois jours de la réception (acte extrajudiciaire ou lettre recommandée), demande d'expertise valant protestation, prescription d'un an des actions pour avaries, pertes ou retards, et faute inexcusable seule équipollente au dol.
- **P050** : les trois familles d'obligations — véhicules utilisés professionnellement, locaux loués (incendie, explosion, dégâts d'eau, cat nat ; vol et effraction en option), salariés (mutuelle avec participation d'au moins 50 %) — et le cas des activités réglementées (RCP, décennale), avec l'annuaire INPI comme point de départ ; puis ce qui reste facultatif (santé, micro-assurance pour les TPE de moins de 10 salariés sous conditions de chiffre d'affaires) et l'intérêt de documenter ses choix.

### Gardes-fous lot 8
- **Aucun montant de prime, de franchise ni de plafond de transport** : les plafonds du contrat type (33 €/kg, 1 000 €/colis, 20 €/kg, 3 200 €/t) relevés sur des sources secondaires ne sont **pas** reprise — seule la logique de calcul au poids brut et le renvoi au contrat type sont mentionnés.
- **Flotte jamais présentée comme obligatoire** : aucun seuil légal, l'obligation reste véhicule par véhicule.
- **Assurance au tiers ≠ garantie du véhicule** : la RC obligatoire ne couvre ni les dommages du véhicule assuré, ni son contenu — distinction martelée sur P046, P047 et P048 avec des formulations différentes.
- **Conduite non autorisée** : reprise du texte avec ses deux limites (professionnels de la réparation, vente, contrôle ; exclusion des auteurs de vol) — pas de généralisation.
- **Transport** : ne pas confondre responsabilité du voiturier (L133-1) et assurance des marchandises ; ne pas affirmer qu'un contrat d'assurance est obligatoire pour le transporteur.
- Ne pas dupliquer le L121-1 du lot 6, le L113-2 du lot 5 ni le L211-1 déjà cité ailleurs ; H1 ≤ 65, title ≤ 75, meta ≤ 165, FAQ 7, ancres uniques, variantes de formulation dès qu'un texte est cité sur deux pages.

## K. Lot 9 — Plan éditorial : Besoins (P051–P055)

**Périmètre : 5 pages** (3 355 mots, cible 1 200–1 800 → ~7 000 mots, +108 %). FAQ 6 → 7 par page.

| Page | Path | Mots | Sections ajoutées (2/page) | Source |
|---|---|---|---|---|
| **P051** | `/besoins/` | 551 | *« Trois moments où un contrat se repose en question »* + *« Ce que la loi ne permet pas de faire »* | R36 |
| **P052** | `.../besoins/changer-assurance-professionnelle/` | 748 | *« Résilier à l'échéance : le droit commun du contrat professionnel »* + *« Loi Hamon : ce qu'elle ne couvre pas »* | R36 |
| **P053** | `.../besoins/assurance-apres-resiliation/` | 705 | *« Un refus n'est pas une impasse : le bureau central de tarification »* + *« Déclarer l'historique sans se tromper »* | R37, R36 |
| **P054** | `.../besoins/renouvellement-assurance-professionnelle/` | 679 | *« L'avis d'échéance et le préavis de deux mois »* + *« Ce qui se révise au renouvellement, et sur quelles pièces »* | R36 |
| **P055** | `.../besoins/assurance-multi-etablissements/` | 672 | *« Un contrat, plusieurs sites : ce que la déclaration doit couvrir »* + *« Ajouter ou fermer un site en cours d'année »* | R33, R27 |

### Détail des apports
- **P051** : les trois moments qui justifient de rouvrir un dossier (échéance annuelle, changement d'activité ou de site, sinistre et refus) ; puis les limites : la résiliation infra-annuelle de la loi Hamon ne vise que les personnes physiques hors activité professionnelle, l'avis d'échéance protecteur de l'article L113-15-1 également — un contrat professionnel se résilie à l'échéance, avec le préavis prévu.
- **P052** : L113-12 dans sa version issue de la loi 2026-403 — durée et résiliation fixées par la police, droit de résilier à l'expiration d'un an avec notification au moins deux mois avant l'échéance, délai compté à partir du cachet de la poste, symétrie pour l'assureur sur les contrats professionnels ; puis ce que la loi Hamon ne couvre pas (L113-15-2 et R113-11 : auto, habitation, affinitaires, santé des particuliers).
- **P053** : le BCT — refus de souscription mentionnant désormais la saisine, rôle limité à la fixation de la prime et éventuellement de la franchise, décision dans les trois mois (L212-1, L243-4, L252-1 modifiés par la loi 2026-403 art. 34), saisine dans les quinze jours du refus, refus implicite au-delà de quinze jours ou quarante-cinq jours en construction, deux refus exigés en responsabilité civile médicale (L252-1) ; puis la déclaration de l'historique : antécédents, sinistralité, relevé d'informations, sans omettre ni embellir (L113-8 et L113-9 en renvoi).
- **P054** : le mécanisme de l'échéance — contrat à tacite reconduction, préavis de deux mois, point de départ au cachet de la poste, information annuelle et ses effets protecteurs pour les particuliers (L113-15-1) ; puis les pièces qui font bouger une prime : inventaire des biens, chiffre d'affaires, sinistralité, évolution des sites et des véhicules.
- **P055** : la déclaration de plusieurs établissements — chaque site, activité et valeur à décrire, cohérence avec le bail et les obligations locatives (F23667) ; puis la vie du contrat : ajout d'un site en cours d'année, fermeture, regroupement, et conséquence d'une omission au regard des articles L113-8 et L113-9.

### Gardes-fous lot 9
- **Loi Hamon jamais étendue aux contrats professionnels** ; l'article L113-15-2 ne vise que les personnes physiques hors activité professionnelle, dans les branches fixées par R113-11.
- **L113-15-2-1 (résiliation des PME, loi 2026-403) : à vérifier sur Légifrance avant citation.** En l'absence de confirmation du texte et de son décret, la page s'en tient à L113-12 et signale la réforme sans en tirer de conséquence pratique.
- **BCT** : rôle strictement limité (fixer la prime, éventuellement la franchise), jamais présenté comme un assureur ni comme un droit à l'indemnisation ; délais de saisine cités avec leur point de départ.
- **Aucun montant** de prime, de franchise ou de majoration ; aucune promesse de « meilleure offre » au renouvellement.
- Ne pas dupliquer le L113-2 du lot 5 ni le L121-18 du lot 6 ; H1 ≤ 65, title ≤ 75, meta ≤ 165, FAQ 7, ancres uniques, variantes de formulation dès qu'un même texte est cité sur deux pages.

---

## L. Lot 10 — Plan éditorial : Conseils & informations (P056–P062)

**Périmètre : 7 pages** (5 185 mots, cible 1 200–1 800 par page → ~9 500 mots, +83 %). FAQ : 6 → 7 sur six pages, **8 → 9 sur P061**.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P056** | `/conseils/` | 576 | *« Trois codes qui décident d'un contrat professionnel »* + *« Les délais qui reviennent dans toutes les démarches »* | R38, R36, R42, R37 |
| **P057** | `/conseils/assurances-obligatoires/` | 802 | *« Les quatre assurances que la loi impose, et à qui »* + *« Quand un client exige plus que la loi »* | R22, R27, R29, R34, R43, R41 |
| **P058** | `/conseils/prix-assurance-pro/` | 859 | *« Ce que contient une cotisation, au-delà du risque »* + *« Comparer à garanties égales : ce que le conseil écrit permet de vérifier »* | R40, R41, R1 |
| **P059** | `/conseils/rc-pro-ou-multirisque/` | 788 | *« Deux responsabilités, deux régimes »* + *« Contrat d'indemnité, garantie de responsabilité : deux façons d'être remboursé »* | R43, R1 |
| **P060** | `/conseils/prevention-risques/` | 841 | *« Neuf principes, et ce qu'ils changent dans un dossier d'assurance »* + *« Le document unique et la coactivité : deux documents différents »* | R38, R39 |
| **P061** | `/conseils/faq/` | 586 | *« D'où viennent les réponses de cette FAQ »* + *« Ce que la prescription change à une réponse »* | R42, R2, R41 |
| **P062** | `/conseils/glossaire/` | 733 | *« Quatre mots qui décident d'une indemnisation »* + *« Les délais et le vocabulaire qui va avec »* | R43, R42 |

### Détail des apports
- **P056 (hub conseils)** : les trois codes qui structurent un dossier professionnel — code des assurances (L112-2, L113-12), code du travail (L4121-2, R4121-1, R4512-2), code de la route et code des transports (L211-1, L324-2) — pour montrer qu'une question d'assurance se tranche rarement dans un seul texte ; puis un tableau de **cinq délais nommés avec leur point de départ** : quinze jours pour déclarer une circonstance nouvelle (L113-2 3°), deux mois avant l'échéance pour résilier (L113-12), quinze jours pour saisir le BCT après un refus (R250-2), deux ans pour agir contre l'assureur (L114-1), trente jours pour le remboursement du solde après résiliation (L113-15-2).
- **P057 (assurances obligatoires)** : le tableau des obligations légales et de leur débiteur — responsabilité civile automobile (L211-1, sanction L324-2 du code de la route), garantie décennale du constructeur (L241-1), dommages-ouvrage pesant sur le maître d'ouvrage (L242-1), responsabilité civile des professionnels de santé (L1142-2 du code de la santé publique) — avec la mention explicite que la liste dépend de l'activité exercée ; puis ce qui n'est pas légal mais **devient obligatoire par contrat** : clause d'un marché ou d'un bail, attestation nominative exigée par le client, force obligatoire de l'article 1103 du code civil et responsabilité contractuelle de l'article 1231-1, avec le rappel du devoir de conseil écrit (L521-4) pour ne pas confondre « exigé » et « suffisant ».
- **P058 (prix)** : la décomposition d'une cotisation — risque, frais, **taxe sur les conventions d'assurance** (art. 991 et 1001 CGI, taux par catégorie : 9 % par défaut, 12 % pour l'incendie de biens professionnels et les pertes d'exploitation, 18 %, 15 % et 33 % selon les véhicules, 13,4 % en protection juridique) — sans jamais présenter un taux de taxe comme un prix ; puis la comparaison à garanties égales appuyée sur la fiche d'information (L112-2) et le **conseil écrit motivé** de l'article L521-4, avec la réserve des grands risques (L521-5).
- **P059 (RC ou multirisque)** : la distinction des deux régimes de responsabilité — contractuelle (1231-1, prescription de cinq ans de l'article 2224) et extracontractuelle (1240) — et ce qu'elle change dans la façon de présenter un sinistre ; puis la distinction de nature entre un **contrat d'indemnité** (L121-1 : l'indemnité ne peut dépasser la valeur de la chose au moment du sinistre, franchise et quote-part possible) et une **garantie de responsabilité** qui répond d'un dommage causé à un tiers.
- **P060 (prévention)** : les neuf principes généraux de l'article L4121-2 comme grille de lecture d'un dossier (éviter, évaluer, combattre à la source, protéger collectivement avant l'individuel, instruire) ; puis la différence entre le **document unique** (R4121-1 : inventaire par unité de travail, mis à jour au moins chaque année dans les entreprises d'au moins onze salariés — R4121-2 —, conservé au moins quarante ans dans ses versions successives — L4121-3-1) et le **plan de prévention** de coactivité (R4512-2 : inspection commune, écrit obligatoire à partir de 400 heures sur douze mois ou pour les travaux dangereux listés, contenu minimal de R4512-7).
- **P061 (FAQ)** : une section de méthode qui dit d'où viennent les réponses (textes officiels, date de vérification, ce que le site ne tranche pas) et une section sur la **prescription** : deux ans en assurance (L114-1), exception de cinq ans pour la sécheresse-réhydratation reconnue catastrophe naturelle, point de départ reporté en cas de sinistre ignoré ou de recours d'un tiers, interruption par la désignation d'un expert ou une lettre recommandée (L114-2), interdiction de modifier ce délai par contrat (L114-3).
- **P062 (glossaire)** : quatre entrées développées — **franchise** et **quote-part** (L121-1), **déchéance** (L113-8), **subrogation** (L121-12 : à concurrence de l'indemnité, décharge possible si l'assuré empêche le recours, immunité des proches et préposés sauf malveillance) — puis le vocabulaire des délais : prescription biennale, interruption, suspension, délai de carence, et la distinction avec la prescription de droit commun de cinq ans de l'article 2224 du code civil.

### Garde-fous lot 10
- **Aucun prix, aucune prime, aucune franchise en euros.** Les seuls pourcentages cités sont les **taux de la taxe sur les conventions d'assurance** (art. 1001 CGI), présentés comme des taux de taxe et jamais comme le prix d'une couverture ; la réserve est écrite : le classement du risque est fait par l'assureur, le taux applicable n'est pas choisi par l'assuré.
- **R4121-2, pas R4121-1-1** : la numérotation de la mise à jour du document unique issue du décret n° 2022-395 est R4121-2 ; les « quarante ans » portent sur la **conservation des versions**, pas sur une durée de validité du document.
- **Document unique ≠ plan de prévention** : le premier relève de l'évaluation des risques de l'employeur, le second de la coactivité entre entreprises ; ne jamais les présenter comme interchangeables.
- **L4121-1 et L4121-2 visent l'employeur** : ne pas les étendre tels quels à l'entrepreneur sans salarié ; la page distingue l'obligation légale de la démarche volontaire.
- **L521-5** : le devoir de conseil écrit n'est pas opposable dans les mêmes termes aux grands risques de l'article L111-6 ; la réserve figure sur P058.
- **Deux prescriptions distinctes** : deux ans pour les actions dérivant du contrat d'assurance (L114-1), cinq ans pour la responsabilité de droit commun (art. 2224 du code civil) ; jamais de fusion des deux délais.
- **Subrogation** : elle appartient à l'assureur qui a payé, à concurrence de l'indemnité ; elle ne crée aucun droit nouveau pour la victime et ne se confond pas avec le recours du tiers.
- **P061** : la nouvelle question ne reprend pas mot pour mot la clause de marque « Comparateur Pro n'est pas un assureur » déjà présente en FAQ ; H1, title et meta inchangés ; FAQ 8 → 9 avec JSON-LD synchronisé.
- Liens internes : uniquement vers des pages existantes du site ; contrôle des 0 lien mort sur les 111 pages après insertion ; bigrammes de douze mots contrôlés hors navigation et pied de page.

---

## M. Lot 11 — Plan éditorial : informations légales, confiance et transparence (P063–P071)

**Périmètre : 9 pages** (5 574 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les neuf pages. Un lot de pages juridiques, donc un lot où la règle est simple : **on cite le texte, on ne remplit pas les trous**.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P063** | `/informations/` | 512 | *« La carte des obligations d'information du site »* + *« Ce que ces pages ne peuvent pas encore affirmer »* | R44, R45, R46, R47 |
| **P064** | `.../qui-sommes-nous/` | 684 | *« Le rôle exact d'un service d'orientation »* + *« Ce que nous ne faisons pas »* | R41, R1 |
| **P065** | `.../fonctionnement/` | 567 | *« Les cinq étapes d'une demande, et ce que chacune engage »* + *« Qui fait quoi : éditeur, distributeur, assureur »* | R41, R1, R44 |
| **P066** | `.../partenaires-transparence/` | 642 | *« Impartialité, rémunération et liens financiers : ce qui doit être dit »* + *« Ce que la transparence ne change pas »* | R41, R1 |
| **P067** | `.../reclamations/` | 656 | *« Quatre voies de recours, quatre délais »* + *« Ce qu'une réclamation utile doit contenir »* | R48, R2, R37, R42 |
| **P068** | `.../mentions-legales/` | 621 | *« Ce que la loi exige de publier »* + *« Ce qui reste à renseigner, et pourquoi nous ne l'inventons pas »* | R44 |
| **P069** | `.../confidentialite/` | 639 | *« Sept droits, un délai d'un mois »* + *« Ce que la CNIL attend d'une information lisible »* | R45, R46 |
| **P070** | `.../cookies/` | 616 | *« Deux régimes : exemption et consentement »* + *« Ce qu'un bandeau doit permettre »* | R46 |
| **P071** | `.../accessibilite/` | 637 | *« Qui est obligé, et à partir de quel seuil »* + *« Ce que contient une déclaration d'accessibilité »* | R47 |

### Détail des apports
- **P063 (hub informations)** : la carte des obligations d'information — identification de l'éditeur (LCEN art. 1-1), information sur les données (RGPD art. 13 et 14, délai d'un mois de l'article 12), choix des traceurs (art. 82 de la loi Informatique et Libertés), accessibilité (art. 47 de la loi 2005-102), information précontractuelle en assurance (L112-2) — avec, pour chaque obligation, la page du site qui la traite ; puis ce que ces pages ne peuvent pas affirmer : identité, hébergeur, durées de conservation et auditeurs relèvent de l'éditeur et ne s'inventent pas.
- **P064 (qui sommes-nous)** : la qualification exacte du service — éditeur d'un site d'information et de mise en relation, jamais assureur — appuyée sur les obligations des distributeurs (L521-1 : agir de manière honnête, impartiale et professionnelle, au mieux des intérêts du souscripteur ; L521-4 : conseil écrit et motivé) ; puis les trois choses que le service ne fait pas : il ne fixe pas la prime, n'accepte pas le risque, ne tranche pas un litige (renvois L112-2, R2).
- **P065 (fonctionnement)** : les cinq étapes d'une demande (description de l'activité, identification du besoin, mise en relation, proposition de l'assureur, souscription) avec, pour chacune, ce qu'elle engage et ce qu'elle n'engage pas — la proposition n'engage ni l'assuré ni l'assureur, seule la police ou la note de couverture constate l'engagement (L112-2) ; puis la répartition des rôles entre l'éditeur, le distributeur et l'assureur, avec les obligations propres à chacun.
- **P066 (partenaires et transparence)** : ce que la réglementation impose de dire — identité, immatriculation, procédures de réclamation et de médiation, existence de liens financiers, impartialité de l'article L521-1 — et comment le lecteur peut le vérifier ; puis ce que la transparence ne change pas : les offres, conditions et décisions d'acceptation relèvent des assureurs.
- **P067 (réclamations)** : tableau des quatre voies — réclamation à l'assureur ou à l'intermédiaire (réponse, puis silence de deux mois), médiation (saisine dans l'année, gratuite, avis non contraignant), bureau central de tarification (quinze jours, silence valant refus), action en justice (deux ans en assurance, cinq ans en responsabilité de droit commun), avec la réclamation CNIL pour les données ; puis la composition d'une réclamation utile : faits datés, pièces, demande précise, coordonnées, preuve d'envoi.
- **P068 (mentions légales)** : le tableau des mentions exigées par l'article 1-1 de la LCEN (éditeur personne physique ou morale, directeur de publication, hébergeur) avec la sanction de l'article 1-2 ; puis la procédure de renseignement — quelles pièces l'éditeur doit fournir, dans quel ordre, et pourquoi la page reste marquée « à valider » tant que ces pièces ne sont pas confirmées.
- **P069 (confidentialité)** : les droits et leurs articles (15 à 21), le délai d'un mois de l'article 12 prolongeable de deux mois avec information motivée, la gratuité, la réclamation CNIL de l'article 77 et le recours juridictionnel de l'article 78 ; puis les critères de lisibilité de la CNIL — information concise, transparente, compréhensible, aisément accessible — et ce que cela interdit (renvoyer vers des conditions générales sans indiquer finalité, base légale et durée).
- **P070 (cookies)** : les deux régimes — exemption pour les traceurs strictement nécessaires et pour la mesure d'audience sous quatre conditions cumulatives, consentement pour le reste — et la mécanique du consentement (acte positif, refus aussi simple, retrait à tout moment, preuve conservée, choix mémorisé six mois en bonne pratique, treize et vingt-cinq mois pour la mesure d'audience) ; puis le tableau de ce qu'un bandeau doit permettre, et ce qu'il ne peut pas faire (case précochée, refus relégué au second niveau, poursuite de navigation valant accord).
- **P071 (accessibilité)** : le champ de l'article 47 de la loi 2005-102 (personnes publiques, mission d'intérêt général, entreprises au-delà de 250 M€ de chiffre d'affaires), les trois états d'une déclaration et son cycle de mise à jour (modification substantielle, trois ans, dix-huit mois), les sanctions de l'Arcom ; puis ce que contient une déclaration d'accessibilité et ce que le site peut honnêtement déclarer aujourd'hui — sans revendiquer une conformité RGAA qui n'a pas été auditée.

### Garde-fous lot 11
- **Aucune donnée d'entreprise inventée** : ni raison sociale, ni siège, ni numéro d'immatriculation, ni hébergeur, ni DPO, ni durée de conservation, ni nom de partenaire. Les pages concernées conservent leur marquage « à valider » et expliquent ce qui manque.
- **Aucune revendication de conformité** : pas de « RGAA conforme », pas de « site accessible à 100 % », pas de label supposé. La page accessibilité décrit la procédure de signalement et l'état réel.
- **LCEN article 1-1, pas 6-III** : la numérotation issue de la loi SREN du 21 mai 2024 est utilisée, avec la sanction de l'article 1-2.
- **RGPD** : le délai d'un mois et sa prolongation de deux mois sont cités avec leur condition d'information motivée ; le droit de réclamation est rattaché à l'article 77, distinct du recours juridictionnel de l'article 78.
- **Cookies** : la conservation du choix six mois est présentée comme une **bonne pratique** de la CNIL, pas comme une obligation ; les treize et vingt-cinq mois concernent la mesure d'audience exemptée.
- **Accessibilité** : le seuil de 250 M€ vise les entreprises privées ; le régime de l'acte européen d'accessibilité est signalé séparément, avec réserve sur son périmètre.
- **Voies de recours** : quatre voies distinctes, jamais confondues, et aucun délai propre au service promis ; la médiation est présentée comme non contraignante.
- **Clause de marque** : ne pas recopier mot pour mot la phrase « Comparateur Pro n'est pas un assureur » déjà présente en pied de page et en FAQ ; variantes obligatoires.
- H1, title et meta inchangés ; FAQ 6 → 7 par page avec JSON-LD synchronisé ; liens internes contrôlés (0 mort sur les 111 pages) ; bigrammes de douze mots contrôlés hors navigation et pied de page.

---

## N. Lot 12 — Plan éditorial : assistance (P072–P076)

**Périmètre : 5 pages** (2 561 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les cinq pages. Un lot où le risque principal est la promesse : un site d'assistance ne doit ni annoncer un délai qu'aucun texte ne lui impose, ni se présenter comme l'interlocuteur d'un sinistre.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P072** | `/assistance/` | 396 | *« Trois moments où l'on a besoin d'aide, et qui répond »* + *« Ce que l'assistance ne peut pas faire »* | R49, R50, R51, R52 |
| **P073** | `.../qui-contacter-sinistre/` | 539 | *« Le délai de déclaration, et son point de départ »* + *« Qui fait quoi après la déclaration »* | R49, R42, R2 |
| **P074** | `.../suivi-demande/` | 538 | *« Ce qui a un délai légal, et ce qui n'en a pas »* + *« Les cinq références à conserver »* | R51, R45, R37 |
| **P075** | `.../attestations-contrats/` | 512 | *« Ce que doit contenir une attestation d'assurance »* + *« Attestation périodique ou nominative : quand l'une ne suffit plus »* | R50 |
| **P076** | `.../nous-contacter/` | 576 | *« À qui écrire selon le sujet »* + *« Une demande écrite qui obtient une réponse »* | R52, R45, R44, R2 |

### Détail des apports
- **P072 (hub assistance)** : les trois moments où un professionnel cherche de l'aide — un sinistre (déclaration à l'assureur, cinq jours ouvrés au minimum, deux jours en cas de vol), une attestation à produire (devis, facture, chantier, marché public), le suivi d'une demande (aucun délai légal pour une demande commerciale) — avec, pour chacun, l'interlocuteur compétent et le texte qui le désigne ; puis les quatre choses que l'assistance ne peut pas faire : modifier un contrat, déclarer un sinistre à la place de l'assuré, décider d'une indemnisation, se substituer à la médiation.
- **P073 (qui contacter)** : le mécanisme de l'article L113-2, 4° — avis à l'assureur dès la connaissance du sinistre et au plus tard dans le délai du contrat, minimum de cinq jours ouvrés, deux jours ouvrés en cas de vol, vingt-quatre heures en cas de mortalité du bétail, prolongation possible d'un commun accord, déchéance pour retard soumise à la preuve d'un préjudice et écartée en cas de force majeure ; puis la chaîne des intervenants après la déclaration — gestionnaire, expert, assureur — et les deux garde-fous : prescription de deux ans (L114-1) et médiation après réclamation écrite.
- **P074 (suivi)** : un tableau qui sépare ce qui est encadré par un texte et ce qui ne l'est pas — droits sur les données (un mois, deux mois de prolongation motivée), réclamation assurance (silence de deux mois), saisine du BCT (quinze jours), action en justice (deux ans) — face à une demande commerciale, pour laquelle aucun délai n'est imposé et aucune promesse n'est donc faite ; puis les cinq références à conserver pour suivre un dossier sans dépendre de la mémoire : date d'envoi, référence du dossier, nom de l'interlocuteur, liste des pièces, preuve de transmission.
- **P075 (attestations)** : le contenu obligatoire d'une attestation d'assurance décennale, d'après l'article L243-2 et l'arrêté du 5 janvier 2016 — titre et mentions centrales, identité et identifiant de l'assuré, assureur et numéro de contrat, période de validité, date d'établissement, puis le périmètre (activités, dates d'ouverture de chantier, étendue géographique, coût des opérations, techniques, franchise absolue et contrat collectif le cas échéant) ; puis la différence entre attestation périodique et attestation nominative de chantier, les cas où la première ne suffit plus, l'exigence aux devis et factures, la justification en marché public (L241-1) et la mention en cas de vente dans les dix ans (L243-2).
- **P076 (nous contacter)** : un tableau des destinataires par sujet — contrat et sinistre à l'assureur, conseil et proposition à l'intermédiaire, contenu du site à l'éditeur, données au responsable de traitement, litige persistant à la médiation — appuyé sur l'article L112-2 (modalités de réclamation et de médiation dans les documents) et sur l'article 1-1 de la LCEN pour l'identification de l'éditeur ; puis les éléments d'une demande écrite qui obtient une réponse, avec les délais réellement opposables (un mois pour les données) et aucun délai inventé pour le reste.

### Garde-fous lot 12
- **Aucune promesse de délai propre au service** : la seule durée citée comme opposable est celle du RGPD (un mois, plus deux) ; les autres délais appartiennent à l'assureur, au BCT ou au juge.
- **Le site n'est jamais présenté comme destinataire d'un sinistre** : la déclaration se fait auprès de l'assureur, dans les formes du contrat ; l'assistance oriente, elle ne déclare pas.
- **L113-2, 4°** : cinq jours ouvrés est un **minimum contractuel**, pas un délai légal unique ; deux jours ouvrés en vol, vingt-quatre heures en mortalité du bétail ; le point de départ est la **connaissance** du sinistre.
- **Déchéance** : uniquement si une clause la prévoit, si l'assureur prouve un préjudice, et jamais en cas de cas fortuit ou de force majeure.
- **Attestation décennale** : aucune reproduction de modèle, aucun plafond ni montant inventé ; le rôle de l'arrêté du 5 janvier 2016 est expliqué, avec la formule finale qui limite la portée de l'attestation aux clauses du contrat.
- **Une demande de devis ne vaut pas preuve d'assurance** — cohérent avec la FAQ existante, sans la contredire.
- Ne pas recopier la clause de marque ni les formulations du lot 10 sur L114-1 ; variantes obligatoires.
- H1, title et meta inchangés ; FAQ 6 → 7 avec JSON-LD synchronisé ; liens internes et bigrammes de douze mots contrôlés comme aux lots précédents.

---

## O. Lot 13 — Plan éditorial : assurances par métier, premier groupe (P077–P084)

**Périmètre : 8 pages** (6 458 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les huit pages. Un lot où le risque principal est la **généralisation** : les pages partagent presque toutes la même trame (« décrire l'activité telle qu'elle est exercée », « les particularités à préciser », « points à faire confirmer »), et deux d'entre elles dépassent déjà 1 200 mots. Il faut donc, page par page, remplacer la formule commune par une question technique précise, propre au métier.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P077** | `/metiers/` | 639 | *« Pourquoi l'assureur ne raisonne pas par métier »* + *« Trois informations à préparer avant toute demande »* | R53, R56 |
| **P078** | `/metiers/artisanat/` | 889 | *« Qualification professionnelle et assurance : deux questions distinctes »* + *« Ce que l'activité déclarée ne dit pas de votre risque »* | R56, R53 |
| **P079** | `.../artisanat/coiffure-esthetique/` | 535 | *« Coiffure et techniques esthétiques : deux régimes, deux risques »* + *« Ce qu'un contrat de RC professionnelle doit couvrir dans un salon »* | R54, R56 |
| **P080** | `/metiers/btp/` | 1 339 | *« Les trois garanties légales et leur point de départ commun »* + *« Activité déclarée : le point de rupture le plus fréquent »* | R55, R53 |
| **P081** | `.../btp/plombier/` | 822 | *« Plomberie : l'activité, la technique et le désordre »* + *« Les trois délais auxquels un plombier est exposé »* | R53, R55 |
| **P082** | `.../btp/electricien/` | 768 | *« Électricité : équipements dissociables et garantie biennale »* + *« Les activités que l'on exerce sans les avoir déclarées »* | R55, R53 |
| **P083** | `.../btp/macon/` | 708 | *« Gros œuvre, solidité et éléments indissociables »* + *« Reprise en sous-œuvre : ce que change la technique non courante »* | R55, R53 |
| **P084** | `.../btp/peintre/` | 758 | *« Finitions et ravalement : le désordre signalé dans l'année »* + *« Pourquoi le parfait achèvement concerne aussi les lots de finition »* | R55, R53 |

### Détail des apports
- **P077 (hub métiers)** : ce que l'assureur regarde réellement — une **activité technique** issue des nomenclatures professionnelles, pas un code APE ni un intitulé de métier (A243-1) : deux entreprises « du bâtiment » peuvent relever de contrats sans rapport ; puis les trois informations à préparer avant toute demande — les activités réellement exercées, la part de sous-traitance, la qualification de l'entreprise (loi du 23 mai 1946 pour la coiffure comme exemple d'un métier réglementé) — avec, pour chacune, la raison pour laquelle elle change la réponse de l'assureur.
- **P078 (artisanat)** : la distinction entre **accès au métier** et **accès à l'assurance** : la qualification professionnelle conditionne l'exercice (contrôle effectif et permanent d'une personne qualifiée pour la coiffure, article 3 de la loi du 23 mai 1946) mais ne remplace aucune garantie ; puis ce que l'activité déclarée ne dit pas — les produits appliqués, le travail au domicile du client, les prestations accessoires (vente, formation, sous-location de fauteuil) — et pourquoi ces silences se paient au moment du sinistre.
- **P079 (coiffure-esthétique)** : deux régimes qui ne se recouvrent pas — d'un côté la **coiffure**, encadrée par la loi du 23 mai 1946 (contrôle effectif et permanent par une personne qualifiée, y compris à domicile), de l'autre les **techniques de tatouage, maquillage permanent et perçage**, soumises à déclaration auprès de l'agence régionale de santé (R1311-2), à des conditions d'hygiène et à une certification renouvelable (arrêté du 5 mars 2024) ; puis ce qu'un contrat de RC professionnelle doit couvrir dans un salon : dommages corporels pendant la prestation, réactions aux produits, dommages aux biens des clients, exercice à domicile ou en événementiel — en rappelant que la déclaration ARS **n'exige aucune attestation d'assurance** et que les tatoueurs ne relèvent pas de l'obligation de l'article L1142-2.
- **P080 (BTP)** : le tableau des **trois garanties** et de leur point de départ — parfait achèvement un an (1792-6), bon fonctionnement deux ans minimum pour les éléments dissociables (1792-3), décennale dix ans (1792) — avec la réception comme acte unique qui fait courir les trois, et la mécanique du parfait achèvement (réserves ou notification écrite, mise en demeure, exécution aux frais et risques de l'entrepreneur, exclusion de l'usure normale) ; puis l'activité déclarée comme point de rupture : la garantie porte sur les activités inscrites aux conditions particulières, selon les nomenclatures professionnelles.
- **P081 (plombier)** : la chaîne activité → technique → désordre — une installation sanitaire, un réseau de chauffage et une étanchéité sont trois activités distinctes, et un désordre se qualifie par l'ouvrage touché ; puis les trois délais auxquels le métier est exposé : parfait achèvement (un an), garantie biennale des équipements dissociables (deux ans), décennale (dix ans), avec ce qui distingue un élément d'équipement d'un ouvrage.
- **P082 (électricien)** : pourquoi l'électricien est le métier où la **garantie biennale** compte le plus — les appareillages, la domotique et les systèmes de ventilation sont des éléments d'équipement dissociables (1792-3), tandis que ce qui fait corps avec le gros œuvre relève de la présomption de l'article 1792-2 ; puis les activités fréquemment exercées sans être déclarées : photovoltaïque, bornes de recharge, courant faible, dépannage pour un tiers.
- **P083 (maçon)** : gros œuvre, solidité et éléments indissociables — ce que recouvre la présomption de l'article 1792-2 ; puis la reprise en sous-œuvre et les travaux de structure comme exemples de **technique non courante** au sens des clauses types (A243-1), qui suppose un accord préalable de l'assureur, avec la bonne pratique : demander l'avis avant le devis, pas après le chantier.
- **P084 (peintre)** : les lots de finition ne sont pas hors sujet — le parfait achèvement couvre **tous** les désordres signalés pendant un an, y compris ceux d'un lot peinture (cloquage, décollement, défaut de préparation) ; puis la mécanique du signalement (réserves au procès-verbal ou notification écrite), la question du ravalement comme activité à déclarer, et la différence entre un défaut d'exécution, l'usure normale et un support défectueux.

### Garde-fous lot 13
- **Aucun montant, plafond, franchise ni prime inventé** ; aucune obligation d'assurance déduite d'une qualification professionnelle.
- **Trois garanties jamais confondues** : parfait achèvement (un an, 1792-6), bon fonctionnement (deux ans minimum, 1792-3), décennale (dix ans, 1792) — point de départ unique, la réception.
- **A243-1** : présenté comme le siège des clauses types et de la limitation au **secteur d'activité déclaré** ; aucune clause type recopiée, aucun numéro d'arrêt de jurisprudence cité.
- **Techniques courantes / non courantes** : expliquées par leur mécanisme (référentiel reconnu, accord préalable de l'assureur), sans liste exhaustive ni jugement sur ce qui serait « interdit ».
- **Tatouage, maquillage permanent, perçage** : la déclaration ARS est décrite comme une obligation d'hygiène et de formation, **jamais comme une obligation d'assurance** ; il est dit explicitement que le dossier ne demande pas d'attestation et que les tatoueurs ne figurent pas parmi les professionnels visés par L1142-2.
- **Coiffure** : l'article 3 de la loi du 23 mai 1946 est résumé par son principe (contrôle effectif et permanent d'une personne qualifiée) ; pas de liste de diplômes détaillée, pas de seuil de population mis en avant comme règle générale.
- **Sous-traitance** : évoquée comme un fait d'exploitation à déclarer, sans reproduire les développements du lot 06 sur la multirisque ni ceux du lot 08 sur les obligations légales de la loi de 1975.
- Ne pas recopier la clause de marque ni les formulations des lots 07 et 10 sur L241-1, L113-8 et L114-1 ; variantes obligatoires.
- H1, title et meta inchangés ; FAQ 6 → 7 avec JSON-LD synchronisé ; liens internes et bigrammes de douze mots contrôlés comme aux lots précédents.

---

## P. Lot 14 — Plan éditorial : commerces, franchises et garages (P085–P090)

**Périmètre : 6 pages** (5 661 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les six pages. Deux pages sont déjà proches du plafond (commerces 1 205, franchises 1 089) : l'apport doit y être court et dense plutôt que long. Le fil du lot est la **responsabilité de celui qui vend ou qui garde** : produits défectueux d'un côté, véhicule confié de l'autre.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P085** | `/metiers/commerces/` | 1 205 | *« Cinq risques propres à un commerce »* + *« Vendre, c'est aussi répondre du produit »* | R58, R57 |
| **P086** | `.../commerces/boulangerie/` | 732 | *« Hygiène et chaîne du froid : ce que le four ne règle pas »* + *« Ce qu'un rappel de produit déclenche »* | R57, R58 |
| **P087** | `.../commerces/commerce-alimentaire/` | 752 | *« Trois températures, un plan de maîtrise »* + *« Le vendeur face à un produit défectueux : les trois mois qui comptent »* | R57, R58 |
| **P088** | `/metiers/commerce-de-gros/` | 882 | *« Détail, entreposage, transport : trois régimes »* + *« La responsabilité remonte la chaîne »* | R57, R58 |
| **P089** | `/metiers/franchises/` | 1 089 | *« Le DIP : ce que la loi impose avant de signer »* + *« Ce que le DIP ne dit pas de votre assurance »* | R59 |
| **P090** | `/metiers/garages-automobile/` | 1 001 | *« Véhicules confiés : la garde engage »* + *« Trois couvertures distinctes dans un garage »* | R60 |

### Détail des apports
- **P085 (hub commerces)** : un tableau des cinq risques propres au commerce — atteinte aux personnes dans le local, atteinte aux biens confiés ou voisins, produit vendu, perte d'exploitation après sinistre, cyber et données clients — avec, pour chacun, ce qui relève de la responsabilité et ce qui relève du choix de couverture ; puis la responsabilité du vendeur (1245-6 : désignation du fournisseur dans les trois mois ; 1245-14 : clauses limitatives réputées non écrites sauf entre professionnels).
- **P086 (boulangerie)** : l'hygiène alimentaire comme obligation d'exploitation — règlement 852/2004, article 5 et procédures HACCP, arrêté du 21 décembre 2009 pour les températures ; puis ce qu'un rappel de produit déclenche : traçabilité, identification du fournisseur, délais de trois ans et dix ans du régime des produits défectueux, et la différence entre une erreur de fabrication et un défaut du produit reçu.
- **P087 (commerce alimentaire)** : trois repères de température et un plan de maîtrise sanitaire — pourquoi la règle est une obligation de résultat sur les moyens documentés, et ce qu'un contrôle demande ; puis le vendeur face à un produit défectueux : les trois mois pour désigner son fournisseur, l'articulation entre prescription de trois ans et extinction de dix ans, et l'effet d'une clause limitative dans les conditions de vente.
- **P088 (commerce de gros)** : ce que le régime distingue — commerce de détail, entreposage et transport (champ de l'arrêté du 21 décembre 2009), agrément spécifique pour certaines denrées d'origine animale (règlement 853/2004) — et pourquoi un grossiste n'est pas « un détaillant en plus grand » ; puis la remontée de responsabilité dans la chaîne : producteur, importateur, fournisseur professionnel, et le recours du vendeur qui a désigné son fournisseur.
- **P089 (franchises)** : le document d'information précontractuelle — contenu de l'article R330-1, délai de vingt jours avant signature ou avant tout versement, sanction pénale du manquement, et portée réelle de la nullité (elle suppose un consentement vicié, sinon réparation d'une perte de chance) ; puis ce que le DIP ne dit pas : l'assurance du franchiseur n'est pas celle du franchisé, le contrat type du réseau n'impose pas un assureur, et un réseau multi-sites multiplie les lieux à déclarer.
- **P090 (garages)** : la garde du véhicule confié — contrat d'entreprise et dépôt accessoire, obligation de conservation et de restitution en l'état (1915, 1927, 1932), force majeure limitée par la mise en demeure (1929), et la charge de la preuve qui pèse sur le professionnel en cas de détérioration ou de vol ; puis trois couvertures distinctes : véhicules confiés, responsabilité d'exploitation, véhicule de prêt — avec les documents à conserver (ordre de réparation, état des lieux photographique, clés).

### Garde-fous lot 14
- **Aucun montant ni taux inventé** : ni amende, ni indemnisation, ni franchise, ni plafond. Les températures ne sont citées qu'à titre d'exemples de règles opposables.
- **Produits défectueux** : prescription de **trois ans** (1245-16) et extinction de **dix ans** (1245-15) toujours distinguées ; le vendeur n'est pas présenté comme responsable de plein droit, mais comme responsable subsidiaire qui se libère en désignant son fournisseur **dans les trois mois**.
- **Hygiène** : présentée comme une obligation d'exploitation, jamais comme une condition d'assurance ; le règlement 853/2004 et son agrément ne sont pas étendus au commerce de détail au-delà de ce que le texte prévoit.
- **Franchise** : délai de **vingt jours** cité tel quel ; aucune affirmation de nullité automatique ; le DIP n'est jamais présenté comme un document d'assurance.
- **Garage** : la garde crée une responsabilité, elle ne crée pas une obligation d'assurance ; aucune jurisprudence citée par numéro d'arrêt ; le vol n'est pas présenté comme automatiquement couvert.
- Ne pas recopier les développements du lot 06 sur la multirisque professionnelle, du lot 09 sur la résiliation, ni la clause de marque ; variantes obligatoires.
- H1, title et meta inchangés ; FAQ 6 → 7 avec JSON-LD synchronisé ; liens internes et bigrammes de douze mots contrôlés comme aux lots précédents.

---

## Q. Lot 15 — Plan éditorial : hébergement, restauration, formation, associations (P091–P095)

**Périmètre : 5 pages** (4 038 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les cinq pages. Deux pages de ce lot sont parmi les plus courtes du site (hôtel 572, restaurant 552) : l'effort porte sur elles. Le fil du lot est la **responsabilité de celui qui accueille** — un voyageur, un convive, un stagiaire, un adhérent.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P091** | `/metiers/hotellerie-restauration/` | 953 | *« Trois activités, trois régimes de responsabilité »* + *« Ce que l'accueil ajoute au risque »* | R61, R62 |
| **P092** | `.../hotellerie-restauration/hotel/` | 572 | *« Le dépôt hôtelier : une responsabilité qui ne se décline pas »* + *« Ce qu'un contrat d'hôtel doit couvrir »* | R62 |
| **P093** | `.../hotellerie-restauration/restaurant/` | 552 | *« Une personne formée, tout le personnel instruit »* + *« Ce que l'hygiène ne dit pas du risque »* | R61, R47 |
| **P094** | `/metiers/formation/` | 1 010 | *« La certification qualité, et ce qu'elle conditionne »* + *« Trois responsabilités propres à un organisme de formation »* | R64 |
| **P095** | `/metiers/associations/` | 951 | *« Sport : ce qui est obligatoire, et ce qui ne l'est pas »* + *« Les quatre questions que se pose un dirigeant bénévole »* | R63 |

### Détail des apports
- **P091 (hub hôtellerie-restauration)** : un tableau des trois activités et de leurs régimes — hébergement (dépôt nécessaire de l'article 1952), restauration (hygiène, formation obligatoire d'au moins une personne), événementiel (accueil de public, sécurité) — avec, pour chacune, la responsabilité qui pèse et le texte qui la fonde ; puis ce que l'accueil ajoute au risque : biens confiés, personnes présentes, alcool, nuisibles, fermeture après sinistre.
- **P092 (hôtel)** : le dépôt hôtelier tel qu'il est écrit — dépôt nécessaire (1952), responsabilité **illimitée** en cas de remise en mains propres ou de refus sans motif légitime, plafond légal de cent fois le prix de la location journalière dans les autres cas (1953), cinquante fois pour les objets laissés dans un véhicule stationné sur un lieu dont l'hôtelier a la jouissance privative, force majeure et animaux exclus (1954) ; puis ce qu'un contrat d'hôtel doit couvrir : biens des clients, objets de valeur et coffre, véhicules sur le parking privatif, perte d'exploitation.
- **P093 (restaurant)** : la formation en hygiène alimentaire — obligation d'au moins une personne formée dans l'effectif (L233-4, décret du 24 juin 2011), quatorze heures selon l'arrêté du 12 février 2024, dispenses (trois ans d'expérience ou diplôme de la liste de l'arrêté du 18 novembre 2024) — et la différence entre cette personne formée et **tout le personnel** qui doit recevoir des instructions proportionnées (règlement 852/2004) ; puis ce que l'hygiène ne dit pas : intoxication alimentaire, produit défectueux, chute d'un client, atteinte aux biens.
- **P094 (formation)** : la certification qualité — prestataires financés par un opérateur de compétences, l'État, les régions, la Caisse des dépôts ou France Travail (L6316-1), sept critères du R6316-1, certification de trois ans susceptible de suspension ; puis les trois responsabilités propres au métier : pédagogique (contenu promis), accueil des stagiaires (locaux, sécurité, personnes vulnérables), sous-traitance des formateurs — avec les documents qui les documentent.
- **P095 (associations)** : ce qui est obligatoire et ce qui ne l'est pas — les associations **sportives** doivent souscrire des garanties couvrant leur responsabilité civile, celle de leurs préposés salariés ou bénévoles et celle des pratiquants (L321-1), sous peine de sanction pénale (L321-2), et l'exploitant d'un établissement d'activités physiques et sportives doit être couvert (L321-7) ; une association culturelle ou sociale n'a pas d'obligation générale équivalente ; puis les quatre questions du dirigeant bénévole : qui est couvert, à quel titre, pour quelles activités, et avec quelles preuves en cas de dommage.

### Garde-fous lot 15
- **Aucun montant** : ni amende, ni franchise, ni indemnisation. Les plafonds du dépôt hôtelier sont cités comme **multiplicateurs du prix de la chambre fixés par la loi** (cent fois, cinquante fois), jamais comme sommes.
- **Dépôt hôtelier** : la responsabilité illimitée vise les objets **remis en mains propres** ou **refusés sans motif légitime** ; le plafond légal ne s'applique qu'aux autres cas, et tombe en cas de faute de l'hébergeur. Les panneaux « l'hôtel décline toute responsabilité » sont signalés comme sans effet.
- **Formation hygiène** : quatorze heures présentées comme la durée de la formation nationale, pas comme un délai de mise en conformité ; les **dispenses** sont explicites ; aucune obligation d'assurance n'en est déduite.
- **Certification qualité** : liée au **financement** des prestations (L6316-1), jamais présentée comme obligatoire pour toute formation ni comme un label d'assurance.
- **Associations** : l'obligation du code du sport est réservée aux associations **sportives** et aux établissements d'activités physiques et sportives ; aucune obligation générale d'assurance n'est inventée pour les autres, mais la responsabilité personnelle des dirigeants est rappelée sans dramatisation.
- Ne pas recopier les développements du lot 14 sur l'hygiène alimentaire (P086, P087) ni ceux du lot 06 sur la multirisque ; formulations distinctes obligatoires pour les températures et le plan de maîtrise sanitaire.
- H1, title et meta inchangés ; FAQ 6 → 7 avec JSON-LD synchronisé ; liens internes et bigrammes de douze mots contrôlés comme aux lots précédents.

---

## R. Lot 16 — Plan éditorial : services-conseil et e-commerce (P096–P100)

**Périmètre : 5 pages** (3 704 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les cinq pages. Trois pages sont très courtes (consultant 603, freelance informatique 572, agence de communication 560) : c'est le lot où le travail de rédaction est le plus dense. Le fil du lot : des activités **immatérielles**, où la responsabilité se prouve par écrit — lettre de mission, contrat de sous-traitance, mentions du site.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P096** | `/metiers/services-conseil/` | 993 | *« Trois manières d'engager sa responsabilité quand on vend du conseil »* + *« Accéder à un système n'est pas traiter des données »* | R68, R67 |
| **P097** | `.../services-conseil/consultant/` | 603 | *« La lettre de mission, ou la responsabilité mise par écrit »* + *« Ce que le client doit vous dire »* | R68 |
| **P098** | `.../services-conseil/freelance-informatique/` | 572 | *« Données d'un client : le contrat qui doit précéder l'accès »* + *« Ce qu'un incident révèle du contrat »* | R67 |
| **P099** | `.../services-conseil/agence-communication/` | 560 | *« Influence commerciale : le contrat écrit et la solidarité »* + *« Ce que la loi impose de mentionner, et à qui »* | R66, R68 |
| **P100** | `/metiers/e-commerce/` | 976 | *« Ce qu'une boutique doit afficher avant la commande »* + *« Les quatorze jours, et leurs cinq exceptions utiles »* | R65 |

### Détail des apports
- **P096 (hub services-conseil)** : un tableau des trois façons d'engager sa responsabilité en vendant du conseil — information précontractuelle (1112-1), exécution de la mission (1231-1), traitement de données pour le compte du client (RGPD 28) — avec, pour chacune, la pièce qui la documente ; puis la distinction entre accéder à un système et traiter des données personnelles, qui change le contrat à signer et le risque assumé.
- **P097 (consultant)** : la lettre de mission comme instrument de preuve — périmètre, livrables, délais, limites, dépendances, honoraires — et l'article 1112-1, qui oblige aussi le client à informer sur ce qui est déterminant ; puis ce que le client doit dire : contraintes internes, données disponibles, décisions déjà prises, interlocuteurs habilités.
- **P098 (freelance informatique)** : l'article 28 du RGPD comme obligation de contrat avant l'accès — instructions documentées, confidentialité, sécurité, assistance, suppression ou restitution, audit, autorisation des sous-traitants ultérieurs — puis les mesures de l'article 32 et ce qu'un incident révèle du contrat : un défaut de chiffrement ou d'habilitation se lit dans la clause, pas dans la bonne volonté.
- **P099 (agence de communication)** : la loi du 9 juin 2023 — contrat écrit sous peine de nullité, mentions obligatoires (dont la résidence fiscale et la soumission au droit français), responsabilité solidaire de l'annonceur, de son mandataire et de l'influenceur pour les dommages causés aux tiers, mention de l'intention commerciale, interdictions de l'article 4 ; puis ce que la loi n'impose pas : une assurance, sauf pour les influenceurs établis hors Union européenne, EEE et Suisse.
- **P100 (e-commerce)** : ce qu'une boutique affiche avant la commande (L221-5) et ce qu'elle confirme après (L221-13), puis le mécanisme des quatorze jours de l'article L221-18, la prolongation de douze mois en cas d'information manquante (L221-20) et les exceptions de l'article L221-28 réellement utilisables par un marchand — services pleinement exécutés, produits personnalisés, biens descellés pour raisons d'hygiène, logiciels descellés, contenus numériques.

### Garde-fous lot 16
- **Aucun montant** : ni amende, ni seuil de rémunération de la loi influenceur, ni franchise.
- **Rétractation** : quatorze jours réservés aux **consommateurs** ; la page e-commerce précise qu'une vente entre professionnels n'y ouvre pas droit, et n'invente aucune autre durée.
- **Influence commerciale** : la **seule** obligation d'assurance du texte est celle de l'article 9, réservée aux influenceurs établis **hors UE, EEE et Suisse** ; la solidarité de l'article 8 n'est jamais présentée comme une couverture.
- **RGPD** : le délai de **72 heures** de notification incombe au **responsable de traitement** (article 33) ; le prestataire n'en est pas le débiteur. Aucun audit ni certification n'est promis.
- **Conseil** : aucune obligation de résultat généralisée ; la responsabilité se lit dans le périmètre écrit de la mission.
- Ne pas recopier les développements du lot 10 sur 1103, 1231-1 et 1147 devenu 1231-1, ni la clause de marque ; formulations distinctes obligatoires.
- H1, title et meta inchangés ; FAQ 6 → 7 avec JSON-LD synchronisé ; liens internes et bigrammes de douze mots contrôlés comme aux lots précédents.

---

## S. Lot 17 — Plan éditorial : santé libérale, professions du chiffre, immobilier (P101–P105)

**Périmètre : 5 pages** (4 200 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les cinq pages. Particularité de ce lot : **quatre régimes d'assurance obligatoire distincts** se croisent (santé, expertise comptable, immobilier, copropriété). Le risque principal est la contamination : appliquer à une profession une obligation qui ne vise qu'une autre.

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P101** | `/metiers/sante-professions-liberales/` | 1 062 | *« Trois obligations d'assurance qui ne se recouvrent pas »* + *« Ce que l'obligation ne dit pas du contrat »* | R69, R70, R71 |
| **P102** | `.../sante-professions-liberales/professionnels-sante/` | 725 | *« L1142-2 : ce qui est obligatoire, et pour quoi »* + *« Base réclamation : quel assureur paie ? »* | R69 |
| **P103** | `.../sante-professions-liberales/droit-chiffre/` | 679 | *« L'ensemble de vos travaux et activités »* + *« Quatre exigences du décret qui changent le contrat »* | R70 |
| **P104** | `/metiers/immobilier/` | 1 044 | *« La carte professionnelle et ses quatre conditions »* + *« Assurance ou garantie financière : deux métiers différents »* | R71 |
| **P105** | `.../immobilier/syndics-gestionnaires/` | 690 | *« Trois assurances dans une copropriété »* + *« Syndic bénévole, syndic professionnel : ce qui diffère »* | R72, R71 |

### Détail des apports
- **P101 (hub santé et professions libérales)** : un tableau des trois régimes qui se croisent — professionnels de santé (L1142-2 du code de la santé publique), professions du chiffre (article 17 de l'ordonnance de 1945), professions immobilières (loi Hoguet) — avec, pour chacun, la **nature de l'obligation**, la **sanction du défaut** et la **pièce qui la prouve** ; puis ce que l'obligation ne dit pas : les plafonds renvoyés au décret, la base réclamation, la garantie subséquente, et le fait qu'une obligation d'assurance ne fixe pas le contenu du contrat.
- **P102 (professionnels de santé)** : le périmètre de L1142-2 — dommages résultant d'atteintes à la personne, dans l'ensemble de l'activité, salariés couverts y compris lorsqu'ils disposent d'une indépendance, plafonds renvoyés à un décret, sanction disciplinaire — puis le mécanisme de la **base réclamation** (L251-1 et L251-2 du code des assurances) : c'est l'assureur en cours à la première réclamation qui paie, et la garantie subséquente couvre les réclamations postérieures à la résiliation, avec le rôle de l'ONIAM en dernier recours.
- **P103 (professions du chiffre)** : le champ « l'ensemble de leurs travaux et activités » introduit par la loi du 14 février 2022, qui déborde les seules missions comptables, le contrat souscrit par le Conseil national de l'Ordre comme filet collectif, et l'inopposabilité des franchises aux tiers ; puis quatre exigences du décret du 30 mars 2012 et du cadre professionnel — plancher de garantie, devoir de conseil sur toutes les missions, secret professionnel, et absence de garantie financière exigée.
- **P104 (immobilier)** : la loi Hoguet et les quatre conditions de la carte professionnelle (aptitude, garantie financière, assurance de responsabilité civile professionnelle, absence d'incapacité), la déclaration de chaque établissement, l'article 4 pour les personnes habilitées ; puis la distinction entre **assurance** et **garantie financière**, illustrée par les clauses types de l'arrêté du 1er septembre 1972, qui excluent notamment la non-restitution des fonds — précisément ce que couvre la garantie financière.
- **P105 (syndics et gestionnaires)** : les trois assurances d'une copropriété — celle du **syndicat** (article 9-1, votée en assemblée générale, souscription d'office par le syndic en cas de refus, saisine du bureau central de tarification si les assureurs refusent), celle du **syndic professionnel** (loi Hoguet), celle des **membres du conseil syndical** (article 21-4) — puis la comparaison entre syndic professionnel et syndic bénévole (article 17-2), pour lequel aucune de ces obligations n'est exigée.

### Garde-fous lot 17
- **Aucun montant** : ni plafond de garantie, ni plancher de garantie financière, ni franchise, ni amende. Là où un plancher existe, il est dit « fixé par décret » sans chiffre.
- **Aucune contamination entre régimes** : L1142-2 ne vise pas les experts-comptables ; l'article 17 de l'ordonnance de 1945 ne vise pas les agents immobiliers ; la loi Hoguet ne vise pas les professions de santé ; la garantie financière est propre aux activités immobilières et **n'est pas exigée** des professions du chiffre.
- **Base réclamation** : expliquée comme une règle d'imputation dans le temps, jamais comme une garantie illimitée ; la garantie subséquente est présentée comme une durée fixée par le contrat, avec son point de départ.
- **ONIAM et BCT** : l'ONIAM est un fonds d'indemnisation, le BCT un organisme de tarification ; aucun des deux n'est un assureur ni une couverture.
- **Syndic bénévole** : aucune obligation d'assurance personnelle n'est affirmée ; le rappel de la responsabilité du mandataire (article 1992 du code civil) suffit.
- Ne pas recopier les développements du lot 09 sur la résiliation, du lot 15 sur L321-1, ni la clause de marque ; formulations distinctes obligatoires.
- H1, title et meta inchangés ; FAQ 6 → 7 avec JSON-LD synchronisé ; liens internes et bigrammes de douze mots contrôlés comme aux lots précédents.

---

## T. Lot 18 — Plan éditorial : industrie, agriculture, transport, propreté, sécurité (P106–P111)

**Périmètre : 6 pages** (5 452 mots, cible 1 200–1 800 par page). FAQ : 6 → 7 sur les six pages. Dernier lot de la campagne. Particularité : **six régimes très différents**, dont trois où l’assurance est un **accès au métier** (transport, taxi-VTC, sécurité privée), deux où elle est **contractuelle** (propreté, industrie) et un où elle est **subventionnée et articulée à la solidarité nationale** (agriculture).

| Page | Path | Mots | Sections ajoutées | Sources |
|---|---|---|---|---|
| **P106** | `/metiers/industrie/` | 910 | *« Ce que la garantie financière ICPE couvre, et ce qu’elle ne couvre pas »* + *« Trois obligations qui ne se remplacent pas »* | R73 |
| **P107** | `/metiers/agriculture/` | 993 | *« Les trois étages de la couverture climatique »* + *« L’assurance récolte ne protège pas l’exploitation »* | R74 |
| **P108** | `/metiers/transport-logistique/` | 978 | *« Le voiturier est garant : ce que dit L133-1 »* + *« Licence, capacité financière, attestation : trois documents, trois fonctions »* | R75 |
| **P109** | `.../transport-logistique/taxi-vtc/` | 612 | *« Deux assurances qui se cumulent »* + *« Taxi et VTC : deux titres d’exercice »* | R76 |
| **P110** | `/metiers/nettoyage/` | 996 | *« Ce que la loi n’impose pas, et ce qu’elle impose quand même »* + *« Sous-traitance et déclaration : deux endroits où la garantie se perd »* | R78 |
| **P111** | `/metiers/securite/` | 963 | *« L’assurance, avant l’entrée en fonction »* + *« Autorisation, carte, mentions : la chaîne des contrôles »* | R77 |

### Détail des apports
- **P106 (industrie)** : la garantie financière des installations classées est un **provisionnement pour le site** — surveillance, maintien en sécurité, interventions, réhabilitation — et l’article L516-1 dit expressément qu’elle **ne couvre pas les indemnisations dues aux tiers**. Le périmètre est une **liste fermée** (R516-1), les formes admises sont limitativement énumérées (R516-2), la durée minimale est de trois ans avec renouvellement anticipé, et le montant est fixé par l’arrêté d’autorisation. La seconde section sépare prévention, garantie de remise en état et responsabilité envers les tiers, et explique pourquoi un arrêt d’exploitation est un risque distinct, traité par une garantie pertes d’exploitation et non par la garantie financière.
- **P107 (agriculture)** : les trois étages de la réforme de 2022 — aléas courants à la charge de l’exploitant, aléas significatifs couverts par l’assurance multirisque climatique subventionnée, aléas exceptionnels relevant de l’indemnisation de solidarité nationale — avec la condition des **dix-sept aléas** (un monorisque grêle n’est pas éligible), les seuils de déclenchement et le rôle de l’assureur comme guichet de l’ISN. La seconde section rappelle que l’assurance récolte ne couvre **ni les bâtiments, ni le matériel, ni le cheptel, ni la responsabilité envers les tiers**, et que le régime des calamités ne porte plus que sur les pertes de fonds.
- **P108 (transport)** : la présomption de responsabilité du voiturier (L133-1 du code de commerce), ses deux exonérations — force majeure et vice propre —, la nullité des clauses contraires, la protestation motivée du destinataire et la prescription annuelle ; puis les trois documents à ne pas confondre : licence d’exploitation, preuve de capacité financière, attestation d’assurance. L’assurance du véhicule couvre les tiers de la circulation, pas la marchandise confiée ni le retard.
- **P109 (taxi-VTC)** : l’article L3120-4 du code des transports impose un contrat couvrant la responsabilité civile **professionnelle**, distinct de l’assurance automobile obligatoire ; le justificatif doit mentionner expressément le **transport de personnes à titre onéreux**, et l’attestation de RC professionnelle fait partie du dossier d’inscription au registre. La seconde section oppose les deux titres d’exercice : autorisation de stationnement avec maraude pour le taxi, inscription au registre avec **réservation préalable** pour le VTC, et la responsabilité de plein droit de l’intermédiaire qui organise ou vend la prestation.
- **P110 (propreté)** : aucune disposition propre au secteur n’impose la RC professionnelle, mais les donneurs d’ordre l’exigent, et trois obligations légales pèsent sur l’activité : sécurité et santé des travailleurs (L4121-1 du code du travail), évaluation des risques, protections collectives pour le travail en hauteur (R4323-58), sans compter les fiches de données de sécurité des produits. La seconde section traite la sous-traitance (loi du 31 décembre 1975 : acceptation du sous-traitant et cautionnement) et la déclaration du risque, en distinguant **L113-8** (fausse déclaration intentionnelle, nullité) de **L113-9** (omission non intentionnelle, règle proportionnelle).
- **P111 (sécurité privée)** : l’assurance est une condition **antérieure** à l’entrée en fonction (L612-5 du code de la sécurité intérieure), vérifiée par le CNAPS au dépôt et au renouvellement ; la seconde section déroule la chaîne des contrôles — autorisation par établissement (L612-9), carte professionnelle de chaque agent (L612-20), mentions obligatoires sur les documents (L612-15), interdiction de s’arroger une prérogative de puissance publique (L612-14), et encadrement de la sous-traitance (L612-5-1).

### Garde-fous lot 18
- **Aucun montant** : ni seuil de capacité financière, ni plafond d’indemnisation, ni amende, ni franchise. Les pourcentages du dispositif récolte (20 %, 50 %, 30 %, 70 %, 90 %) sont ceux de la source officielle et sont présentés comme des paramètres du régime, pas comme une offre.
- **Pas de confusion de mécanismes** : garantie financière ICPE ≠ assurance de responsabilité ; assurance récolte ≠ assurance de l’exploitation ; assurance du véhicule ≠ responsabilité du transporteur ; RC professionnelle VTC ≠ RC automobile ; autorisation CNAPS ≠ attestation d’assurance ; L113-8 ≠ L113-9.
- **Propreté** : ne pas affirmer une obligation légale d’assurance qui n’existe pas ; dire que l’exigence est contractuelle et que l’absence d’attestation ferme l’accès aux marchés.
- **Sécurité privée** : l’assurance de l’entreprise couvre ses préposés ; l’agent n’a pas à souscrire un contrat personnel, mais doit détenir sa carte.
- Ne pas recopier les développements des lots 02 (RC pro), 07 (construction), 14 (commerces) ni la clause de marque ; formulations distinctes obligatoires.
- H1, title et meta inchangés ; FAQ 6 → 7 avec JSON-LD synchronisé ; liens internes, bigrammes de douze mots et équilibre des balises contrôlés comme aux lots précédents.
