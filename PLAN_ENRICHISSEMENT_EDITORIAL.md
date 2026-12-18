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
| 02 | P007–P011 | Profils entreprises | 5 | **RÉALISÉ — EN ATTENTE DE VALIDATION** |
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

## E. Contrôles exigés avant rapport de lot

Cohérence éditoriale · fiabilité des sources (trace dans `RECHERCHES_SOURCES_OFFICIELLES.md`) ·
absence de répétition inter-pages · titres · liens (test 0 mort) · rendu (curl 200 + vérification visuelle) ·
CTA intacts · **aucun chiffre/délai/tarif inventé**.
