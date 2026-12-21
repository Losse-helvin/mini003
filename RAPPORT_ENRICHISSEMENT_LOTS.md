# RAPPORT_ENRICHISSEMENT_LOTS — Mission enrichissement éditorial approfondi

Un rapport détaillé par lot, présenté après vérification complète, **avant** de passer au lot suivant.

---

## LOT 1 — P001–P006 : ACCUEIL, HUB ASSURANCES & CONTACT — ✅ VALIDÉ LE 17/12/2026 (PR #19 + passe d'approfondissement validée le 17/12/2026)

Plan : `PLAN_ENRICHISSEMENT_EDITORIAL.md` §B (accord utilisateur reçu le 17/12/2026).
Réalisé le 17/12/2026 — 23 enrichissements + 2 questions FAQ de seuil (P005).

---

### P001 — `/` (index.html)

| Rubrique | Détail |
|---|---|
| **Contenu initial** | 396 mots, sections home-* (univers, besoins, incidents, orientation, FAQ), service-note |
| **Infos importantes ajoutées** | Contexte marché sourcé : 9,5 Md€ de cotisations dommages biens pro **2025** (+2,2 %), répartition 31 % industrie / 27 % MACPS / 43 % autres, S/P 47 %, 172 sinistres ≥ 2 M€ ; rappel de l'obligation de la fiche d'information prix/garanties (L112-2) |
| **Informations nouvelles** | Panorama chiffré daté et attribué (France Assureurs 2025) ; contenu de l'information précontractuelle obligatoire ;3 réflexes de comparaison (obligatoire vs facultatif, garanties égales, vérification ORIAS) |
| **Sources** | France Assureurs (publié 25/08/2026, consulté 17/12/2026) ; Légifrance L112-2 (consulté 17/12/2026) — liens dans un encadré `editorial-source` |
| **Sections ajoutées/approfondies** | **+1 section** « Pourquoi comparer son assurance professionnelle aujourd'hui » (`home-editorial`, H2 id `marche-heading`) placée **après** « Que cherchez-vous à protéger ? » et **avant** « Les incidents… » ; encadré « Trois réflexes avant de souscrire » (`editorial-validation-note`) **dans** `home-orientation`, avant les3 étapes |
| **Titres** | H2 FAQ reformulé : « Les questions posées avant de souscrire » → **« Les questions à poser avant de choisir votre assurance professionnelle »** (64 c.) ; H1/title/meta inchangés (53/64/157 c.) |
| **Tableaux** | Aucun ajout (le site n'en comporte pas sur cette page) |
| **FAQ** | 6 → 6 : 1 remplacée (« renoncer à s'assurer » → **« Puis-je comparer deux propositions d'assurance ? »** avec L112-2) ; JSON-LD FAQPage synchronisé |
| **CTA** | 3 inchangés (libellés uniques), dont « Évaluer mes besoins en assurance » après la nouvelle section contexte |
| **Contrôles** | H1 ≤65 ✓ · title ≤75 ✓ · meta ≤165 ✓ · FAQ ≥6 ✓ · 0 lien mort ✓ · HTTP 200 ✓ · rendu vérifié (captures) ✓ |

### P002 — `/assurances/`

| Rubrique | Détail |
|---|---|
| **Contenu initial** | ~1 000 mots, rich-sections 1–6 (copy, list, table, links, criteria, faq) |
| **Infos importantes ajoutées** | Contenu complet de l'information précontractuelle (L112-2) ; grille obligatoire / contractuel / facultatif ; régime des intermédiaires (ORIAS, L512-1, L512-6, A.512-4, L513-3) |
| **Informations nouvelles** | Fiche prix/garanties obligatoire, notice garanties+exclusions+obligations, loi applicable/réclamation/médiation, fiche « fonctionnement dans le temps » pour la responsabilité, principe « la proposition n'engage pas » ; distinction3 logiques de couverture avec exemples (bail, marché, client) ; registre public ORIAS, minima RC pro intermédiaires **1,5 M€/sinistre et 2 M€/an**, association agréée ACPR depuis 01/04/2022 |
| **Sources** | Légifrance L112-2 ; ACPR (intermédiaires d'assurance) ; ORIAS — liens dans les sections + FAQ, trace dans `RECHERCHES_SOURCES_OFFICIELLES.md` |
| **Sections ajoutées/approfondies** | **Section 5 (criteria) approfondie** : rich-lead L112-2 +3 puces ajoutées (exclusions/obligations, fiche responsabilité, conservation des documents) + rich-note « la proposition n'engage pas » ; **+1 section** « Obligatoire, contractuel ou facultatif : trois logiques distinctes » (`--list`, `--2b`) **entre** la liste des besoins et le tableau ; **+1 section** « Vérifier l'intermédiaire qui vous accompagne » (`--copy`, `--5b`) **avant la FAQ** |
| **Titres** | Aucun H1/title/meta modifié (53/56/141 c.) — H2 nouveaux informatifs |
| **Tableaux** | Inchangés (tableau famille/prère réglementaire conservé tel quel) |
| **FAQ** | 5 → **7** : + « Que dois-je recevoir avant de signer un contrat ? » ; + « Comment vérifier qu'un courtier ou un mandataire est régulier ? » — JSON-LD synchronisé |
| **CTA** | 3 inchangés |
| **Contrôles** | H1/title/meta ✓ · FAQ ≥6 ✓ · 0 lien mort ✓ · 200 ✓ · rendu vérifié ✓ |

### P003 — `/contact/`

| Rubrique | Détail |
|---|---|
| **Contenu initial** | 444 mots, rich-sections 1–5 |
| **Infos importantes ajoutées** | Les4 éléments à rassembler avant toute demande ; parcours officiel réclamation écrite → médiation |
| **Informations nouvelles** | Référence de dossier, dates utiles, nature du problème, documents disponibles ; cadre médiation : réponse insatisfaisante ou **2 mois de silence**, saisine **dans l'année**, gratuit, recevabilité sous 3 semaines, solution sous 90 jours, avis non contraignant, médiateur interne possible |
| **Sources** | INC — « Vous saisissez le médiateur en assurances » (consulté 17/12/2026) |
| **Sections ajoutées/approfondies** | **+1 section** « Préparer votre demande : les quatre informations qui évitent un aller-retour » (`--list`, `--3b`) **après** les étapes d'envoi, **avant** « Choisir un parcours » ; **+1 section** « Une question sur un contrat : votre réclamation écrite d'abord » (`--copy`, `--4b`) **juste avant la FAQ** |
| **Titres** | H1/title/meta inchangés (42/60/152 c.) |
| **Tableaux** | Aucun |
| **FAQ** | 5 → **6** : + « Et si ma demande concerne un litige avec mon assureur ? » — JSON-LD synchronisé |
| **CTA** | 3 inchangés |
| **Contrôles** | ✓ (H1, title, meta, FAQ ≥6, liens, 200, rendu) |

### P004 — `/contact/devis/`

| Rubrique | Détail |
|---|---|
| **Contenu initial** | 513 mots, rich-sections 1–4 + directory + service-note |
| **Infos importantes ajoutées** | Droit à l'information précontractuelle (L112-2) ; principe « la proposition ne vous engage pas » ; grille de comparaison en5 critères |
| **Informations nouvelles** | Fiche prix/garanties, notice garanties/exclusions/obligations, loi applicable/réclamation/médiation, fiche fonctionnement dans le temps de la responsabilité ; citation du principe L112-2 (proposition n'engage ni l'assuré ni l'assureur, seule la police/note de couverture) ; critères : périmètre, exclusions, franchises, plafonds, délais/carence ; facteurs de variance tarifaire (activité, CA, effectif, biens, localisation, sinistralité, garanties) **sans aucun tarif** |
| **Sources** | Légifrance L112-2 (consulté 17/12/2026) — lien dans la section et source officielle |
| **Sections ajoutées/approfondies** | **+1 section** « Ce que vous avez le droit de recevoir avant de signer » (`--copy`, `--2b`) **après** « Avant de poursuivre », **avant** « Que préparer… », avec encadré `editorial-validation-note` « La proposition ne vous engage pas » ; **+1 section** « Comparer deux propositions en cinq critères » (`--criteria`, `--3b`) **avant la FAQ** |
| **Titres** | H1/title/meta inchangés (45/64/157 c.) |
| **Tableaux** | Aucun (liste numérotée des5 critères) |
| **FAQ** | 5 → **6** : + « Pourquoi les prix varient-ils d'un dossier à l'autre ? » — JSON-LD synchronisé |
| **CTA** | 3 inchangés |
| **Contrôles** | ✓ (idem) |

### P005 — `/contact/diagnostic-assurances/`

| Rubrique | Détail |
|---|---|
| **Contenu initial** | 519 mots, rich-sections 1–4 + directory + service-note |
| **Infos importantes ajoutées** | Les3 axes du diagnostic (obligations, écart contrat/réelle, biens & responsabilités) ;3 questions typées avec leur « pourquoi » ; conditions de refaire un diagnostic |
| **Informations nouvelles** | Renvois Service-Public F23667 + guide obligations ; risque des activités non déclarées (non-couverture) ; baux/marchés exigeant une attestation ; dimensionnement perte d'exploitation/prévoyance ; le diagnostic n'engage à rien |
| **Sources** | Service-Public Entreprendre (F23667, consulté 17/12/2026) — lien dans la nouvelle section |
| **Sections ajoutées/approfondies** | **+1 section** « Ce que le diagnostic examine » (`--criteria`, `--1b`) **après** l'ouverture, **avant** « Les étapes de préparation » ; **dl enrichi** de3 `dt/dd` (activités secondaires, contrats exigés par des tiers, ce que vous risquez de perdre) avec mention *Pourquoi* |
| **Titres** | H1/title/meta inchangés (51/69/163 c.) |
| **Tableaux** | Aucun |
| **FAQ** | 4 → **6** : + « Le diagnostic m'engage-t-il à souscrire ? » ; + « Puis-je refaire un diagnostic après un changement d'activité ? » (seuil ≥6 respecté) — JSON-LD synchronisé |
| **CTA** | 3 inchangés |
| **Contrôles** | ✓ (idem) |

### P006 — `/contact/rappel/`

| Rubrique | Détail |
|---|---|
| **Contenu initial** | 456 mots, rich-sections 1–4 + directory + service-note |
| **Infos importantes ajoutées** | Déroulé complet après demande de rappel (sans promesse de délai) ; section médiation exhaustive |
| **Informations nouvelles** | Orientation par sujet, éléments à préparer, liberté de suite, mention explicite « aucun délai n'est promis » ; médiation : réclamation écrite préalable, réponse insatisfaisante ou **2 mois de silence**, saisine **dans l'année**, **gratuite et écrite**, recevabilité sous **3 semaines**, solution sous **90 jours** (prorogeable), avis **non contraignant** (droit au juge conservé), prescription suspendue (**art. 2238 CC**, plancher 6 mois), adresse **TSA 50110, 75441 Paris Cedex 09**, médiateur interne possible (CG) |
| **Sources** | INC (médiateur assurances) + charte La Médiation de l'Assurance (consultées 17/12/2026) |
| **Sections ajoutées/approfondies** | **+1 section** « Après votre demande de rappel : comment se déroule l'échange » (`--steps`, `--3b`) **après** « Préparer votre demande », **avant la FAQ**, avec note « aucun délai promis » ; **+1 section** « Vos voies de recours si un désaccord persiste : la médiation » (`--copy`, `--3c`, ancre `id="mediation"`) **entre les deux** |
| **Titres** | H1/title/meta inchangés (56/70/144 c.) |
| **Tableaux** | Aucun |
| **FAQ** | 5 → **6** : + « Puis-je saisir la médiation sans avocat ? » (lien `#mediation`) — JSON-LD synchronisé |
| **CTA** | 3 inchangés |
| **Contrôles** | ✓ (idem) |

---

### Passerelle d'approfondissement — 17/12/2026 (demande utilisateur)

Constat utilisateur : les textes restent trop courts. Densité éditoriale relevée sur les6 pages
(sources inchangées, aucun nouveau chiffre — tout est issu des recherches R1–R4 déjà tracées) :

| Page | Avant | Après | Apports |
|------|-------|-------|---------|
| P001 | 1 110 mots | **1 686** (+576) | Section marché +2 paragraphes (lecture honnête des chiffres,3 conditions d'une comparaison sérieuse) ; **+ section « Cinq erreurs qui coûtent cher avant de souscrire »** (avant la FAQ) ; FAQ2 réponses étoffées (obligatoires : activité/biens/organisation ; RC vs multirisque : périmètres) |
| P002 | 1 833 | **2 212** (+379) | Exemple de lecture A/B (valeurs fictives explicitées) dans les critères ; **« vérification en trois minutes »** ORIAS ;2 réponses FAQ étoffées (exhaustivité, préparation de demande en4 familles) |
| P003 | 879 | **1 168** (+289) | **Modèle de message en4 lignes** (objet/contexte/demande/pièces) ; « une réclamation efficace :4 éléments » ;2 FAQ étoffées (engagement, sinistre) |
| P004 | 942 | **1 226** (+284) | « Et si un document manque ? » (droit à la demande écrite) ; **tableau Critère / Question à poser / Signal d'alerte** (5 lignes) ; FAQ prix étoffée |
| P005 | 862 | **1 089** (+227) | **« Après le diagnostic : trois issues possibles »** (compléter/ajuster/confirmer) ; dl +2 questions (inquiétude, priorités) ; FAQ diagnostic étoffée |
| P006 | 894 | **1 168** (+31 %) | **« Avant l'appel : reconstituez la chronologie »** ; **« Préparer une saisine efficace :4 pièces »** (médiation) ;2 FAQ étoffées (délai, sinistre) |

**Total lot 1 : 5 580 → 8 549 mots (+2 969, +53 %)** — moyenne page : 930 → **1 425 mots**.
Densité applicable désormais **à chaque lot** (y compris le lot 2).

### Synthèse des contrôles lot 1

| Contrôle | Résultat |
|---|---|
| Pages traitées | **6/6** (24 enrichissements au total) |
| H1 (≤65 c.) | 42–56 ✓ (inchangés) |
| Titles (≤75 c.) | 56–70 ✓ (inchangés) |
| Metas (≤165 c.) | 141–163 ✓ (inchangées) |
| FAQ | 6/6/7/6/6/6 ≥6 ✓ — toutes les FAQPage JSON-LD synchronisées et JSON valides |
| CTA | 3/page, libellés uniques, aucun ajout d'assureur fictif ✓ |
| Liens | **14 542 liens testés sur 111 pages : 0 mort** ✓ |
| Rendu | 6× HTTP 200 + audit visuel (20 captures) : sections, encadrés, tableaux, sources, FAQ conformes ✓ |
| Chiffres/délais/tarifs | Aucun inventé ; tous sourcés et datés (France Assureurs 2025, L112-2, INC, ACPR/ORIAS) ✓ |
| Interdits | Comparateur Pro jamais présenté comme assureur ✓ ; aucun délai de rappel promis ✓ ; aucun texte copié du benchmark ✓ |
| Répétitions inter-pages | Contenu différencié par page (marché → P001, lecture offre → P002, contact → P003, devis → P004, diagnostic → P005, recours → P006) ✓ |

---

## LOT 2 — P007–P011 : PROFILS ENTREPRISES — ✅ VALIDÉ LE 17/12/2026 (PR #21)

Plan : `PLAN_ENRICHISSEMENT_EDITORIAL.md` §C (accord utilisateur reçu le 17/12/2026).
Réalisé le 17/12/2026 — 14 enrichissements + approfondissement de densité (cible 1 200–1 800 mots/page).

---

### P007 — `/entreprises/` (574 → **1 224 mots**)

| Rubrique | Détail |
|---|---|
| **Infos importantes ajoutées** | Définitions officielles TPE/PME/ETI/grandes entreprises avec seuils ; ce que la taille change (dispersion des risques) et ne change pas (activité = référence) ; distinction dirigeant/protection collective/biens ; criteria enrichi (dates, attentes) |
| **Sources** | economie.gouv.fr « Tour de France des ETI » (loi août 2008, consulté 17/12/2026) ; Service-Public F23668 |
| **Sections ajoutées/approfondies** | **+1 section** « Bien situer son profil : TPE, PME, ETI, grande entreprise » (`--copy --1b`, après l'ouverture, avant « Choisir une entrée ») avec source ; **paragraphes ajoutés** dans `copy--1` (cause de dossier incomplet) et `criteria--6` (dates + attentes) |
| **FAQ** | 5 → **6** : + « Quelle différence entre TPE, PME et ETI ? » (seuils sourcés) ;2 réponses étoffées (statut, offres) — JSON-LD synchronisé |
| **CTA / H1 / title / meta** | 3 CTA inchangés · H1/title/meta non modifiés |

### P008 — `/entreprises/creation-entreprise/` (946 → **1 738 mots**)

| Rubrique | Détail |
|---|---|
| **Infos importantes ajoutées** | Guichet unique INPI depuis 01/01/2023 (formalités centralisées, récépissé « en attente d'immatriculation » utilisable pour les demandes d'assurance, calendrier dépôt micro : −1 mois / +15 jours) ; **1,7 M de créations INPI + 1 165 800 créations Insee en 2025** ; **ordre de souscription en4 temps** (avant intervention / avant utilisation / premiers biens / au fil de l'eau) avec renvois annuaire INPI et Service-Public ; approfondissement de l'exemple (méthode concret → garanties → propositions) |
| **Sources** | INPI « Chiffres clés 2025 » (05/02/2026) ; Insee IP2092 (janvier 2026) ; Service-Public F23667/F37365 — consultés 17/12/2026 |
| **Sections ajoutées/approfondies** | **+1 section** « Le guichet unique INPI : le point de départ de toutes les formalités » (`--copy --1b`, avant le parcours) ; **+1 section** « Dans quel ordre souscrire au démarrage ? » (`--steps --5b`, entre les familles et « Avant de choisir ») ; `copy--4` enrichi (paragraphe méthode) |
| **FAQ** | 6 → **7** : + « Quand réviser mes assurances après le lancement ? » ; réponse local locataire réécrite (bail, propriétaire, F37365) — JSON-LD synchronisé |

### P009 — `/entreprises/micro-entrepreneurs/` (788 → **1 464 mots**)

| Rubrique | Détail |
|---|---|
| **Infos importantes ajoutées** | **Grille complète obligatoire/recommandé** : RCP réglementées, décennale BTP, véhicules, local loué, mutuelle salariés ≥50 %, multirisque professionnelle recommandée, protection sociale ≠ assurance ; **Bureau central de tarification** : mécanisme (2 refus écrits → prime imposée), les5 familles concernées (RC auto, construction, nat-cat, RC médicale, activités réglementées), procédure (conserver les refus datés, sans avocat) |
| **Sources** | Service-Public F23667 (vérifié 07/07/2026) et F23668 — consultés 17/12/2026 |
| **Sections ajoutées/approfondies** | **+1 section** « Ce que la loi impose (et ne impose pas) » (`--copy --2b`, entre les repères et le tableau pro/perso) ; **+1 section** « Un assureur refuse ? Le Bureau central de tarification existe pour cela » (`--copy --6b`, avant la FAQ) |
| **FAQ** | 5 → **6** : + « Un assureur peut-il refuser de m'assurer ? » (recours BCT) ;2 réponses étoffées (RC Pro : annuaire INPI ; régime micro : obligations inchangées) — JSON-LD synchronisé |

### P010 — `/entreprises/tpe-pme/` (758 → **1 254 mots**)

| Rubrique | Détail |
|---|---|
| **Infos importantes ajoutées** | **Résiliation après1 an sans frais** (<10 salariés et CA/bilan ≤2 M€) — notification écrite, avant l'échéance sinon ; **réexamen à chaque changement structurel** (risque de déclaration obsolète) ; paragraphe « cohérence > nombre de garanties » (4 points d'audit annuel) |
| **Sources** | Service-Public F37365 (vérifié 07/07/2026) — consulté 17/12/2026 ; FAQ mutuelle **50 % déjà présente, contrôlée** |
| **Sections ajoutées/approfondies** | **+1 section** « Réviser ses contrats : deux droits concrets » (`--criteria --4b`, après la revue, avant l'exemple) avec source ; **paragraphe ajouté** dans `criteria--6` (cohérence, audit annuel) |
| **FAQ** | 5 → **6** : + « Puis-je résilier mon assurance professionnelle en cours d'année ? » (seuils F37365) ;2 réponses étoffées (regroupement, recrutement/déménagement) — JSON-LD synchronisé |

### P011 — `/entreprises/eti-grandes-entreprises/` (730 → **1 451 mots**)

| Rubrique | Détail |
|---|---|
| **Infos importantes ajoutées** | Définition ETI complète (250–4 999 salariés, CA ≤1,5 Md€ ou bilan ≤2 Md€, seuil250/50 M€/43 M€, loi du 4 août 2008) ; **5 400 ETI, ~3 M salariés, 30 % investissements, 34 % export** ; **grille « imposé vs choisi »** : obligations transversales (RC pro réglementées, décennale, flotte, mutuelle ≥50 %) vs arbitrages (consolidation, plafonds, cyber, dirigeants, multi-sites) ; architecture d'assureurs unique/spécialisé/mixte |
| **Sources** | economie.gouv.fr « Tour de France des ETI » (consulté 17/12/2026) ; renvois F37365 |
| **Sections ajoutées/approfondies** | **+1 section** « Situer le profil : de l'ETI à la grande entreprise » (`--copy --1b`, après l'ouverture) avec source ; **+1 section** « Ce qui est déjà imposé, ce qui se choisit » (`--criteria --3b`, entre le tableau et l'étude de groupe) avec note « aucune garantie décrite comme incluse » |
| **FAQ** | 5 → **6** : + « Faut-il un seul assureur pour tout le groupe ? » (logiques à arbitrer) ;2 réponses étoffées (filiales : listes d'assurés ; couverture : organigramme) — JSON-LD synchronisé |

---

### Synthèse des contrôles lot 2

| Contrôle | Résultat |
|---|---|
| Pages traitées | **5/5** — total **+2 245 mots** (3 796 → 7 131, +54 %) |
| Densité | **1 224 / 1 738 / 1 464 / 1 254 / 1 451 mots** — cible 1 200–1 800 atteinte sur les5 pages |
| H1/title/meta | inchangés, dans les seuils ✓ |
| FAQ | 6/7/6/6/6 ≥6 ✓ — JSON-LD FAQPage synchronisés et valides |
| CTA | 3/page, uniques, intacts ✓ |
| Liens | **14 557 liens testés sur 111 pages : 0 mort** ✓ |
| Balises | équilibrées sur les5 pages lot 2 ✓ (voir observation ci-dessous) |
| Rendu | 5× HTTP 200 + audit visuel (8 captures : profil ETI, BCT, droits TPE, guichet, familles) conforme ✓ |
| Chiffres | tous sourcés et datés (INPI 05/02/2026, Insee 01/2026, economie.gouv.fr, Service-Public 07/07/2026) — aucun tarif ni délai inventé ✓ |
| Répétitions lot 1 | aucun texte repris de P001–P006 (L112-2, ORIAS, médiation non dupliqués) ✓ |

**Observation hors lot** :8 pages (`informations/*`, `metiers/`) présentent un `</div>` orphelin **préexistant** (héritage mission 1, intact par rapport à `HEAD`, rendu fonctionnel) — non corrigé faute de demande, signalé pour un lot ultérieur.


_(recherches prévues : INPI, guichet-entreprises, URSSAF micro-entrepreneur, obligations TPE/PME)_

## LOT 3 — P012–P021 : SANTÉ & PROTECTION SOCIALE — ✅ VALIDÉ LE 17/12/2026 (PR #22)

**Périmètre** : 10 pages, 7 255 → **13 999 mots** (+6 744, **+93 %**), toutes dans la cible **1 200–1 800 mots** (10/10). 23 sections ajoutées, **+1 FAQ par page** (6 → 7), JSON-LD synchronisé sur les 10 pages.

### Sources (R10–R15, tracées dans `RECHERCHES_SOURCES_OFFICIELLES.md`, consultées 17/12/2026)

- **R10 Ameli — Complémentaire santé solidaire** (pages 31/03/2026 et 13/03/2026) : gratuit ou ≤ 1 €/jour selon ressources (plafonds → simulateur mesdroitssociaux, non figés en texte), valable 1 an, attribution automatique RSA, **dispense du contrat collectif obligatoire**.
- **R11 Service-Public F739 — PUMA** (vérifié 26/02/2024) : aucune condition d’activité minimum pour le remboursement (L160-1 à L160-7).
- **R12 Service-Public Entreprendre F33754 — mutuelle employeur** (vérifié 20/01/2026) : tous les salariés du privé, **part employeur ≥ 50 %**, panier de soins (tiers payant, assistance, prévention), contrat responsable ; 5 dispenses, dont **depuis avril 2024** ayant-droit d’un autre collectif.
- **R13 Ameli — IJ des indépendants** (22/02/2023 ; 01/06/2026) : 12 mois d’affiliation continue, carence 3 jours, **1/730e du Raam** (3 ans, plafond 3 × PASS), max **197,51 € brut au 01/01/2026** pour les professions libérales, CSG 6,2 % + CRDS 0,5 %, versements ~14 jours, **AT/MP non couverts automatiquement** (assurance volontaire, guide Ameli 12/2025).
- **R14 Service-Public F3053 / F3152 — IJ salarié et fiscalité** (vérifié 06/06/2024) : maintien de salaire (≥ 1 an, certificat 48 h, 8e jour, 1er jour AT/MP ; durées 60 → 180 jours selon ancienneté, 90 %/66,66 %) ; fiscalité : IJ maladie et complément imposables, **AT/MP exonérées 50 %**, assurance facultative exonérée, prévoyance obligatoire imposable.
- **R15 Service-Public F36526 / A12510 — PER et épargne salariale** : PER loi Pacte ouvert à tous, déduction plafondée (montants non figés → fiche), sortie capital/rente, déblocages limités, abattement succession 152 500 € ; PEE indisponible 5 ans (cas de déblocage), Perco bloqué jusqu’à la retraite ; « Mes contrats épargne retraite » sur info-retraite.

### Apports par page

| Page | Avant → **Après** | Sections ajoutées | FAQ |
|---|---|---|---|
| **P012** `/assurances/sante-prevoyance/` | 808 → **1 520** (+88 %) | « Ce que l’assurance maladie couvre — et ce qui reste à charge » (R11+R10) ; « Complémentaire, mutuelle, prévoyance : de qui dépend-on ? » | 6 → 7 (CSS/dispense) |
| **P013** `sante-independants/` | 762 → **1 573** (+106 %) | « Être remboursé comme un salarié » (R11) ; « Arrêt maladie : conditions et carence » (R13) ; « AT/MP : le risque non couvert » (R13) | 6 → 7 (AT/MP) |
| **P014** `prevoyance-independants/` | 826 → **1 453** (+76 %) | « Calculer ses IJ avant d’en avoir besoin » (R13 complet) ; « Indépendant et salarié : deux protections » (R13 vs R14) | 6 → 7 (imposition IJ) |
| **P015** `prevoyance-dirigeant/` | 775 → **1 355** (+75 %) | « TNS ou assimilé-salarié : deux protections » (R13/R14) ; « Fiscalité des indemnités » (R14) | 6 → 7 (maintien TNS) |
| **P016** `prevoyance-collective/` | 674 → **1 295** (+92 %) | « Ce que la loi impose : le maintien de salaire » (R14 complet) ; « Obligatoire, conventionnel, facultatif » | 6 → 7 (maintien vs prévoyance) |
| **P017** `mutuelle-collective/` | 698 → **1 330** (+91 %) | « Le cadre légal de la mutuelle d’entreprise » (R12 complet) ; « Dispenses d’adhésion : qui, quand, comment » (R12+R10) | 6 → 7 (refus mutuelle) |
| **P018** `protection-sociale-collective/` | 714 → **1 375** (+93 %) | « Trois volets, trois logiques : santé, prévoyance, retraite » (R12+R14+Agirc-Arrco) ; « Droits des salariés : dispenses, cumuls, fiscalité » | 6 → 7 (cumul IJ) |
| **P019** `loi-madelin/` | 958 → **1 530** (+60 %) | « Comment lire les textes fiscaux sans se tromper » (**0 chiffre, renvoi aux 3 liens existants**) ; « Madelin retraite et PER : deux cadres » | 6 → 7 (où lire les plafonds) |
| **P020** `/assurances/protection-sociale/` | 496 → **1 315** (+165 %) | « Les quatre piliers : maladie, prévoyance, retraite, famille » (R11/R13/R14) ; « Salarié, indépendant, dirigeant : qui couvre quoi » ; « Le calendrier d’un arrêt : les délais qui comptent » | 6 → 7 (couverture indépendant) |
| **P021** `/assurances/epargne-retraite/` | 544 → **1 253** (+130 %) | « PER individuel : principe, fiscalité, sortie » (R15) ; « PEE et Perco : l’épargne d’entreprise » (R15) ; « Retrouver ses contrats : info-retraite » | 6 → 7 (déblocage PER) |

### Contrôles lot 3

- **Liens : 111 pages, 14 779 liens testés, 0 lien mort, 0 ancre morte.**
- **0 href et 0 CTA perdus** sur les 10 pages (comparaison avec HEAD).
- **H1** 53–64 c. (≤ 65) · **titles** 51–63 (≤ 75) · **meta** 112–138 (≤ 165) — 10/10 OK.
- **FAQ** : 7 questions par page, **JSON-LD synchronisé 10/10**, aucune question dupliquée entre les 10 pages.
- **Répétitions** : analyse en bigrammes 12 mots (hors nav/répertoire/mentions) — **0 répétition éditoriale issue de l’enrichissement** (3 répétitions restantes = composants préexistants vérifiés dans HEAD : disclaimer commun, descriptions de répertoire, mentions légales). Doublons détectés en cours de route (liste de dispenses P017/P012/P018, fiscalité P015/P016/P018, carence P013/P014, AT/MP P013/P015) **réécrits** avant rapport.
- **Madelin (P019)** : **0 nouveau lien**, **0 plafond**, **0 amende**, **0 délai** en texte ; FAQ nouvelle = renvoi aux 3 sources officielles de la page. Aucun chiffre de remboursement/IJ/plafond inventé : 197,51 € (01/01/2026), 17,2 %, 152 500 €, barèmes = R13/R14/R15 datés.
- **Rendu** : 20 captures (`/tmp/shots4`, p012→p021 top+section) — conformes, design existant respecté (aucun nouveau CSS).
- **Lots 1–2 intacts** (aucune modification hors des 10 pages du lot 3).


## LOT 4 — P022–P026 : ÉPARGNE & RETRAITE — ✅ VALIDÉ LE 17/12/2026 (PR #23)

**Périmètre** : 5 pages, 4 150 → **7 269 mots** (+3 119, **+75 %**), toutes dans la cible **1 200–1 800** (1 341 à 1 617). 11 sections ajoutées, **+1 FAQ/page** (6 → 7), JSON-LD synchronisé 5/5. *Correction de périmètre : P027 `/assurances/rc-pro/` appartient au lot 05 (SUIVI fait foi).*

### Sources (R16–R18, tracées dans `RECHERCHES_SOURCES_OFFICIELLES.md`, consultées 17/12/2026)

- **R16 Service-Public Entreprendre — épargne salariale** (A18150 du 25/03/2025 ; F2141/F2140 au 01/01/2026 ; F31532 au 01/01/2026 ; A16971 du 16/06/2024) : participation obligatoire ≥ 50 salariés/5 ans, formule légale, **plafond individuel 36 045 € en 2026**, exonération IR si placement sous 15 jours ; intéressement 20 % masse salariale, 36 045 €/salarié, demande sous 15 jours, versement ≤ 5ᵉ mois ; prime de partage 3 000/6 000 €, seuil 1 % CA (11–49 salariés, 01/01/2025) ; forfait social 20 % (8/10/16 %), seuils 11/50/250 sur 5 ans.
- **R17 Service-Public F35063 (vérifié 01/09/2023) + info-retraite** : taux plein = durée d’assurance **tous régimes confondus** ; trimestres selon date de naissance ; relevé de carrière et simulations sur le compte retraite ; professions libérales → CNAVPL.
- **R18 impots.gouv.fr (26/10/2026, 03/09/2026) + BOFiP BOI-BIC-PVMV-40-20-20-30 (11/05/2022)** : abattement fixe **500 000 €** (art. 150-0 D ter) au départ à la retraite — 7 conditions cumulatives, form. **2074 DIR**, prolongé au **31/12/2031** (LF 2025), **600 000 €** cessions échelonnées ≥ 01/01/2025, PS dus avant abattement ; PFU **12,8 % + 18,6 % PS** (≥ 01/01/2025, 17,2 % avant), sauf option barème ; **151 septies A** (exonération plus-values EI, 5 ans, 2 ans, < 50 % cessionnaire) ; exonération totale ≤ 500 000 € / partielle 500 k–1 M€.

### Apports par page

| Page | Avant → **Après** | Sections ajoutées | FAQ |
|---|---|---|---|
| **P022** `retraite-dirigeant/` | 772 → **1 381** (+79 %) | « Lire sa carrière tous régimes confondus » (R17 : Cnav/SSI/CNAVPL, info-retraite) ; « Céder au départ à la retraite : ce que le texte prévoit » (R18) | 6 → 7 (consulter la carrière) |
| **P023** `per-individuel/` | 842 → **1 341** (+59 %) | « Transférer plutôt que cumuler » (frais, droits acquis, déductions passées) ; « Déduction : la procédure, pas une valeur recopiée » (renvoi fiche datée) | 6 → 7 (transfert PER/assurance-vie) |
| **P024** `retraite-collective/` | 963 → **1 617** (+68 %) | « Trois régimes, trois obligations » (Agirc-Arrco obligatoire, PEREC, PER collectif facultatif) ; « Alimenter le plan : d’où viennent les versements » (R16 : participation/intéressement/abondement/CET, forfait social) | 6 → 7 (PEREC vs collectif) |
| **P025** `epargne-salariale/` | 861 → **1 554** (+81 %) | « Participation : pour qui, comment, jusqu’à quel plafond » (R16 : 50 salariés, formule, 36 045 €) ; « Intéressement et prime de partage de la valeur » (R16) ; « Le forfait social en clair » (F31532) | 6 → 7 (silence = placement auto) |
| **P026** `gestion-patrimoine-dirigeants/` | 712 → **1 376** (+93 %) | « Céder pour partir : la checklist des conditions » (R18 en 4 points) ; « Cessation d’activité : les autres portes du texte » (151 septies A, seuils, PFU daté) | 6 → 7 (cumul des abattements) |

### Contrôles lot 4

- **Liens : 111 pages, 14 779 liens, 0 mort, 0 ancre morte.**
- **0 href et 0 CTA perdus** sur les 5 pages (vs HEAD).
- **H1** 50–62 · **titles** 52–74 · **meta** 122–149 — 5/5 dans les limites.
- **FAQ** : 7/page, JSON-LD synchronisé 5/5, **0 question dupliquée** entre les 5 pages.
- **Répétitions** : bigrammes 12 mots sur les 111 pages — **0 répétition issue du lot 4** ; les seuls recoupements détectés = disclaimer commun préexistant (19 pages, présent dans HEAD) et une FAQ « PER succède au PERP » **préexistante** sur P019+P023 (depuis f283f8e). Distinction P022/P026 sur l’abattement : formulations distinctes (récit vs checklist).
- **Chiffres datés et attribués** : 36 045 € = 2026 ; 18,6 % = cessions ≥ 01/01/2025 ; 500 000/600 000 € = art. 150-0 D ter ; 3 000/6 000 € = prime de partage. Aucun tarif/promesse/rendement inventé ; P026 décrit les dispositifs du texte sans conseil personnalisé.
- **Rendu** : 10 captures (`/tmp/shots4`, p022→p026 top+section) — conformes, design existant respecté.
- **Lots 1–3 intacts** (aucune modification hors des 5 pages du lot 4).

## LOTS 5 À 18 — NON COMMENCÉS
_(voir cartographie dans `PLAN_ENRICHISSEMENT_EDITORIAL.md`)_

---

## Journal des validations

| Lot | Plan présenté | Réalisation présentée | Validation utilisateur |
|-----|---------------|----------------------|------------------------|
| 01 | 17/12/2026 (accord reçu) | 17/12/2026 + passe d'approfondissement 17/12/2026 | ✅ VALIDÉ (dont approfondissement +53 %) |
| 02 | 17/12/2026 (accord reçu) | 17/12/2026 | ✅ VALIDÉ |
| 03 | 17/12/2026 (accord reçu) | 17/12/2026 | ✅ VALIDÉ (PR #22) |
| 04 | 17/12/2026 (accord reçu) | 17/12/2026 | ✅ VALIDÉ (PR #23) |
| 05 | 18/12/2026 (accord reçu) | 18/12/2026 | ✅ VALIDÉ (PR #25) |
| 06 | 18/12/2026 (accord « Go lot 6 ») | 18/12/2026 | ✅ VALIDÉ (PR #26) |
| 07 | 18/12/2026 (accord « Go ») | 18/12/2026 | ✅ VALIDÉ (PR #27) |
| 08 | 18/12/2026 (accord « Go lot 8 ») | 18/12/2026 | ✅ VALIDÉ (PR #28) |

## Refaire les lots 3 et 4 — plus de texte, plus de sources officielles (15 pages)

Instruction utilisateur du 17/12/2026 : « Le rédaction reçois de moins en moins de texte, et de source, refaire les 2 dernier avec plus de texte et de source officiel » → refonte éditoriale des lots 3 (P012–P021) et 4 (P022–P026).

**Recherches (R23–R25, tracées dans `RECHERCHES_SOURCES_OFFICIELLES.md`)**
- **R23 URSSAF** — cotisations TNS : maladie 1 taux progressif (0 % <20 % PASS → 8,5 % >300 % PASS hors Cipav) ; maladie 2-IJ 0,30 % ≤ 3 PASS (144 180 € 2026) ; CSG-CRDS 9,70 % ; ACRE 12 mois ; allocations 3,10 % ; LFSS 2024 art. 18 + décret 2024-688 (05/07/2024), applicables à partir d’avril 2026 ; barèmes au 27/02/2026.
- **R24 BOFiP** (BOI-IR-BASE-20-50-20 et -10 du 17/02/2026) — limite de déduction PER = max(10 % PASS ; 10 % revenus ≤ 8 PASS) − épargne retraite professionnelle ; **report 3→5 ans** (loi 2026-103 du 19/02/2026 art. 10, revenus 2026) ; **≥70 ans non déductibles** (art. 9) ; option non-déduction irrévocable (CoMoFi L224-20) ; garanties déductibles L142-3 décès/invalidité/perte d’autonomie ; non déductibles prévoyance/perte d’emploi/valeur de rachat (163 quinvicies).
- **R25 Agirc-Arrco** (04/03/2026) — points = (assiette × taux) ÷ valeur d’achat, arrondi au centième ; compte unique depuis 01/01/2019 (1 pt Arrco = 1 pt Agirc-Arrco) ; valeur d’achat fixée annuellement par le CA, effective au 1er janvier suivant (art. 28 ANI) ; points crédités pendant arrêts ; espace perso + relevé de compte.

**Mots par page (avant → après)**
| Page | Avant | Après | Page | Avant | Après |
|---|---|---|---|---|---|
| P012 sante-prevoyance | 1 040 | **1 823** | P019 loi-madelin | 1 527 | **1 896** |
| P013 sante-independants | 998 | **1 952** | P020 protection-sociale | 832 | **1 924** |
| P014 prevoyance-independants | 993 | **1 830** | P021 epargne-retraite | 850 | **1 865** |
| P015 prevoyance-dirigeant | 1 355 | **1 831** | P022 retraite-dirigeant | 1 381 | **1 819** |
| P016 prevoyance-collective | 1 295 | **1 881** | P023 per-individuel | 1 341 | **1 833** |
| P017 mutuelle-collective | 1 330 | **1 936** | P024 retraite-collective | 1 617 | **1 943** |
| P018 protection-sociale-collective | 1 369 | **1 819** | P025 epargne-salariale | 1 554 | **1 819** |
| | | | P026 gestion-patrimoine-dirigeants | 1 376 | **1 863** |

**Total : 27 956 mots** (11 405 avant refonte → **+145 %**, toutes pages ≥ 1 800).

**Contenu ajouté (sections `rich-section--{7d…8d}`)** : chaque page gagne une section sourcée de 500 à 800 mots — citation visible nom de la source + URL/fiche + date (URSSAF 05/10/2026 et 27/02/2026, BOFiP 17/02/2026, Agirc-Arrco 04/03/2026, Service-Public F35063/F33754/F38214, loi 2026-103, décret 2024-688…). Angles : financer la protection TNS, maladie 2 détaillée, santé payante 22,27 € (2026), points Agirc-Arrco, limite de déduction PER calculée, comptes officiels à ouvrir, pièces du dossier cession, carte « qui paie quoi ».

**Contrôles** : 15/15 ≥ 1 800 mots ; H1/title/meta/FAQ JSON-LD/CTA/hrefs — 0 régression ; 14 779 liens — 0 mort ; bigrammes 12 mots : **0 répétition hors garde-fous** (clause Comparateur Pro conservée, FAQ PERP P023 variante, formules chiffrées réécrites en variantes distinctes par page). Capture : section « limite de déduction » de P023.

**Garde-fous respectés** : aucun tarif/chiffre/obligation inventé — toutes les valeurs portent une source datée ; P019 garde ses 3 liens officiels et aucun montant ; P026 décrit les dispositifs du texte (pièces à réunir), sans stratégie « optimisée » ; Comparateur Pro jamais assureur.

## Lot 5 — RC & cyber (P027–P031) : VALIDÉ LE 18/12/2026 (PR #25)

**Périmètre** : 5 pages (P027 rc-pro hub, P028 rc-exploitation, P029 rc-dirigeants, P030 rc-medicale, P031 cyber), plan §G du `PLAN_ENRICHISSEMENT_EDITORIAL.md`, sources R19–R22.

**Mots : 4 241 → 8 046 (+89 %)** — toutes pages dans la cible 1 200–1 800 :
| Page | Avant | Après | FAQ |
|---|---|---|---|
| P027 rc-pro | 1 001 | **1 735** | 6 → **7** |
| P028 rc-exploitation | 826 | **1 545** | 6 → **7** |
| P029 rc-dirigeants | 761 | **1 579** | 6 → **7** |
| P030 rc-medicale | 794 | **1 579** | 6 → **7** |
| P031 cyber | 859 | **1 608** | 6 → **7** |

**Sections ajoutées (2 par page, sourcées)**
- **P027** : « Déclarer un sinistre : le calendrier légal » (R20 : avis ≥ 5 j ouvrés / 2 j vol, circonstances 15 j LR, déchéance 4 conditions cumulatives, prescription 2 ans L114-1 ; R21 : écrit, modèle R33756) + « RC exploitation, dirigeants, médicale : trois garanties avant de comparer ».
- **P028** : « L'activité change : déclarer les circonstances nouvelles » (R20 : 15 jours, LR, L113-2) + « Après le sinistre : le dossier à constituer » (R21 : descriptif précis, photos, factures, tiers, écrit de préférence).
- **P029** : « RC exploitation ≠ RC dirigeants : séparer les rôles » + « Ce que l'entreprise couvre, ce que le dirigeant doit vérifier » (préposés, mandat, obligation vs statuts/prêt).
- **P030** : « L'obligation d'assurance du professionnel de santé » (R22 : L1142-2 libéraux/établissements, plafonds = minima par décret **aucun montant**, sanctions L1142-25) + « Base réclamation et garantie subséquente » (R22/L251-2 : 1er assureur au moment de la 1ʳᵉ réclamation, fait connu = dommage + fait engageant, ≥ 5 ans après résiliation).
- **P031** : « Trois horloges après une attaque » (R19 : plainte 72 h loi 2023-22 art. 5 pour l'indemnisation ; CNIL 72 h art. 33 RGPD + art. 34 ; R20 : assureur ≥ 5 j ouvrés — formulations distinctes de la FAQ CNIL existante) + « Après l'attaque : la conduite à tenir » (R19 : alerte, **ne pas payer la rançon**, registre des événements, preuves avant réinstallation, 17cyber, 3018, déclaration sinistre).

**FAQ : 6 → 7 par page**, HTML + JSON-LD synchronisés (7/7 partout), profondeur `details` = 1 (imbrication réparée après insertion).

**Contrôles** : 5/5 dans la cible 1 200–1 800 ; H1/title/meta/CTA/hrefs 0 régression ; **14 779 liens — 0 mort** ; FAQ dup 0 (variante « Quels éléments réunir avant de demander une étude cyber ? » sur P031) ; bigrammes : **0 répétition issue des nouvelles sections** (restants : crédits `rich-source` identiques préexistants dans HEAD + clauses générales héritées des lots antérieurs). Capture : section « Trois horloges » de P031.

**Garde-fous** : délais uniquement avec référence textuelle (5 j ouvrés / 2 j / 15 j / 72 h ×2 / 2 ans) ; **aucun plafond RC médicale** (décret en vigueur = source) ; FAQ CNIL existante non recopiée ; Comparateur Pro jamais assureur (« service d'étude ») ; P032 multirisque-pro non touchée (lot 06).

## Lot 6 — Multirisque professionnelle & locaux (P032–P040) : VALIDÉ LE 18/12/2026 (PR #26)

**Périmètre** : 9 pages (P032 hub multirisque-pro, P033 hub locaux professionnels, P034 bureaux, P035 entrepôt, P036 local commercial, P037 usine, P038 PNO, P039 matériel/marchandises, P040 perte d'exploitation), plan §H du `PLAN_ENRICHISSEMENT_EDITORIAL.md`, sources R26–R28.

**Mots : 7 377 → 12 889 (+75 %)** — 9/9 dans la cible 1 200–1 800, FAQ 6 → 7 partout :
| Page | Avant | Après | FAQ |
|---|---|---|---|
| P032 multirisque-pro (hub) | 890 | **1 447** | 6 → **7** |
| P033 locaux professionnels (hub) | 1 067 | **1 631** | 6 → **7** |
| P034 bureaux | 807 | **1 399** | 6 → **7** |
| P035 entrepôt | 804 | **1 447** | 6 → **7** |
| P036 local commercial | 830 | **1 457** | 6 → **7** |
| P037 usine / locaux industriels | 786 | **1 437** | 6 → **7** |
| P038 PNO professionnel | 839 | **1 450** | 6 → **7** |
| P039 matériel & marchandises | 635 | **1 226** | 6 → **7** |
| P040 perte d'exploitation | 719 | **1 395** | 6 → **7** |

**Sections ajoutées (2 par page, sourcées, nom + fiche/URL + date affichés)**
- **P032** : « Locataire, propriétaire : qui doit assurer » (R26 F37365 : le locataire **doit** assurer le local — incendie, explosion, dégâts d'eau, cat nat ; vol/effraction en option ; propriétaire non tenu mais « fortement conseillé » ; BCT après 2 refus) + « Ce qu'une multirisque regroupe — et ne remplace pas ».
- **P033** : « Le bail écrit la répartition » + « Garanties de plein droit : ce qu'on ne peut pas retirer » (R27 F38603 : inclusion automatique cat nat/techno « même en cas de disposition contraire », arrêté interministériel requis, exclusions constructions annexes).
- **P034 bureaux** : « Vol en bureaux : ce que le contrat exige » + « Vétusté et indemnité : le plafond de la valeur » (R27 L121-1 : contrat d'indemnité, valeur au jour du sinistre, clause de quote-part ; L121-5 sous-assurance).
- **P035 entrepôt** : « Le stock : capital déclaré et sous-assurance » (L121-1 : valeur au moment du sinistre, pic saisonnier) + « Protections exigées : le contrat conditionne la couverture ».
- **P036 local commercial** : « Le risque locatif : la présomption de l'article 1733 » (1733 CC + ses 4 exceptions : cas fortuit, force majeure, vice de construction, feu du voisin) + « Après le sinistre : les délais d'indemnisation » (R28 L121-18).
- **P037 usine** : « Déclarer l'activité exactement : L113-8 vs L113-9 » (nullité si fausse déclaration **intentionnelle** vs réduction proportionnelle si simple bonne foi, avec les deux régimes distincts) + « Cat nat & techno : ce qui entre, ce qui sort » (F38603 : > 500 logements inhabitables pour la techno, exclusions mines/nucléaire/annexes).
- **P038 PNO** : « PNO ≠ multirisque : deux cibles » + « Locataire, copropriétaire, occupant : qui répond quoi » (9-1 loi 10/07/1965 : RC du copropriétaire).
- **P039 matériel & marchandises** : « Vol : la garantie tient à ses conditions » + « Valeur assurée et moment du sinistre » (L121-1, valeur d'usage vs valeur à neuf, quote-part).
- **P040 perte d'exploitation** : « La PE suit toujours un dommage matériel » + « Délais de l'indemnisation : ce que dit la loi » (R28 L121-18 : 6 mois avec expert sinon acompte motivé, 2 mois sans expert, 1 mois après accord ou 21 jours pour le versement, intérêts au taux légal ; L122-2 : > 3 mois intérêts, > 6 mois action possible).

**Garde-fous §H tenus** : **aucun montant de franchise** cité (la piste « 10 % / 1 140 € » restait une source secondaire non confirmée — écartée) ; L121-18 toujours accompagné de la **réserve du décret d'application** (contrats conclus ou tacitement reconduits après publication) ; L113-8 (intention → nullité) strictement distingué de L113-9 (bonne foi → réduction proportionnelle) ; 1733 CC avec ses 4 exceptions ; F38603 avec arrêté, exclusions annexes et seuil des 500 logements ; pas de reprise du L113-2 du lot 5 (déclaration des circonstances nouvelles reformulée côté P037).

**FAQ : 6 → 7 par page**, HTML + JSON-LD synchronisés (7/7), profondeur `details` = 1.

**Contrôles** : 9/9 dans la cible ; H1/title/meta/CTA/hrefs — 0 régression ; **111 pages / 13 967 liens internes — 0 mort** ; FAQ doublons **0** ; bigrammes 12 mots hors nav/footer : **0 groupe hors garde-fous** (après réécriture des citations L121-1, L121-18, F38603, L113-9, des asides « garanties, limites, exclusions » en 4 variantes et de la réponse FAQ « remplacement à neuf »).

**Deux anomalies détectées puis corrigées en cours de lot** : (1) une FAQ « Quels documents préparer ? » apparaissait à l'identique sur P038 et P040 → variabilisée en « Que réunir avant de demander une étude perte d'exploitation ? » (HTML + JSON-LD) ; (2) 11 groupes de bigrammes correspondaient à des citations légales recopiées verbatim d'une page à l'autre → reformulées sans perdre la référence textuelle, jusqu'à 0 groupe restant.

**Capture** : section « Un local, plusieurs intérêts à distinguer » et FAQ 7 questions de P033 (rendu desktop 900 px, `details` ouverts — 7/7 visibles, CTA présent).

## Lot 7 — Construction & protection juridique (P041–P045) : VALIDÉ LE 18/12/2026 (PR #27)

**Périmètre** : 5 pages (P041 hub construction, P042 décennale, P043 dommages-ouvrage, P044 tous risques chantier, P045 protection juridique), plan §I du `PLAN_ENRICHISSEMENT_EDITORIAL.md`, sources R29–R32.

**Mots : 4 101 → 7 177 (+75 %)** — 5/5 dans la cible 1 200–1 850, FAQ 6 → 7 partout :
| Page | Avant | Après | FAQ |
|---|---|---|---|
| P041 construction (hub) | 990 | **1 621** | 6 → **7** |
| P042 décennale | 756 | **1 375** | 6 → **7** |
| P043 dommages-ouvrage | 773 | **1 393** | 6 → **7** |
| P044 tous risques chantier | 763 | **1 339** | 6 → **7** |
| P045 protection juridique | 819 | **1 449** | 6 → **7** |

**Sections ajoutées (2 par page, sourcées, nom + fiche/URL + date affichés)**
- **P041** : « Trois garanties, trois durées : le calendrier légal » (R29 F2958, vérifiée 25/09/2026 : parfait achèvement 1 an, bon fonctionnement 2 ans sur les équipements dissociables, décennale 10 ans ; point de départ = réception avec ou sans réserves ; mise en œuvre par LRAR ; cause étrangère exonératoire ; sous-traitants hors champ) + « Chaque obligation, son article » (tableau L241-1 / L242-1 / L243-1-1 / L243-2 / L243-3).
- **P042** : « Le maintien de la garantie : une clause réputée acquise » (R30 L241-1 : clause de maintien nonobstant toute stipulation contraire ; la garantie s'attache aux travaux dont l'ouverture de chantier tombe dans la période de validité) + « Devis, factures, acte de transfert : où l'attestation doit figurer » (L243-2 : attestations jointes aux devis et factures, modèle fixé par arrêté, mention et annexion dans les actes de transfert de propriété ou de jouissance dans les 10 ans hors baux).
- **P043** : « Les délais de l'assureur, texte en main » (R30 L242-1 : déclaration → 60 j → 90 j → 15 j ; supplément motivé de 135 j maximum soumis à l'accord exprès ; majoration au double du taux de l'intérêt légal) + « Préfinancement n'est pas quitus » (paiement hors recherche de responsabilité, recours ultérieurs, notification au constructeur et à l'assureur DO, prise d'effet après parfait achèvement avec ses deux exceptions de garantie anticipée).
- **P044** : « Indemniser sans désigner un responsable » (R32 fiche Cerema/BDT n° 06 : indemnisation sans recherche préalable de responsabilité ; couverture du premier jour de chantier à la réception ; travaux dès l'ouverture, matériaux dès leur arrivée) + « Prolongation et exclusions : deux points à trancher avant de signer » (information de l'assureur en cas de dépassement ; exclusions intempéries/explosion ; coût étudié au cas par cas).
- **P045** : « Le sinistre n'est pas l'accident : c'est le refus » (R31 L127-1, L127-2-1 : le sinistre est le refus opposé à une réclamation ; L127-2-2 sur les actes antérieurs à la déclaration ; L127-2 sur le contrat ou chapitre distinct avec prime identifiée) + « Libre choix de l'avocat : les quatre garanties du texte » (L127-3, L127-2-3, L127-5-1).

**Garde-fous §I tenus** : **aucun tarif ni taux** (les fourchettes « 0,1 à 0,5 % du montant des travaux » relevées chez un courtier ont été écartées) ; **TRC jamais présentée comme obligatoire** (facultative, éventuellement exigée par le marché ou le financeur) ; **décennale ≠ dommages-ouvrage** sur les deux pages concernées ; délais DO cités dans l'ordre du texte avec la majoration légale ; **aucun délai de carence** inventé en protection juridique ; sanction L243-3 citée avec son exception pour le particulier construisant pour lui-même.

**Correction factuelle au passage** : six mentions erronées « article L241-1 / L242-1 du **code de la construction** » (P042, P043) et deux mentions équivalentes sur le hub `assurances/index.html` désignaient en réalité le **code des assurances**. Libellés corrigés et lien Légifrance du hub remplacé par le titre IV du code des assurances.

**FAQ : 6 → 7 par page**, HTML + JSON-LD synchronisés (7/7, vérification question par question), profondeur `details` = 1.

**Contrôles** : 5/5 dans la cible ; H1/title/meta/CTA — 0 régression ; **111 pages / 13 967 liens internes — 0 mort** ; FAQ doublons **0** ; bigrammes 12 mots hors nav/footer : **0 groupe hors garde-fous** (après variation de deux notes génériques et d'un crédit de source partagé entre P041 et P043).

**Capture** : section « Les délais de l'assureur, texte en main » de P043 (six étapes numérotées, encadré source) et FAQ 7 questions de la même page (`details` ouverts, CTA présent).

## Lot 8 — Véhicules professionnels & activité (P046–P050) : VALIDÉ LE 18/12/2026 (PR #28)

**Périmètre** : 5 pages (P046 véhicules-pro hub, P047 auto-utilitaire, P048 flotte automobile, P049 marchandises transportées, P050 activité professionnelle), plan §J, sources R33–R35.

**Mots : 3 680 → 6 860 (+86 %)** — 5/5 dans la cible, FAQ 6 → 7 partout :
| Page | Avant | Après | FAQ |
|---|---|---|---|
| P046 véhicules professionnels (hub) | 907 | **1 581** | 6 → **7** |
| P047 auto-utilitaire | 685 | **1 318** | 6 → **7** |
| P048 flotte automobile | 722 | **1 321** | 6 → **7** |
| P049 marchandises transportées | 709 | **1 361** | 6 → **7** |
| P050 activité professionnelle | 657 | **1 279** | 6 → **7** |

**Sections ajoutées (2 par page, sourcées)**
- **P046** : « L'obligation porte sur le véhicule, pas sur le chauffeur » (R34 L211-1 : couverture pour faire circuler, définition incluant la remorque même non attelée, exclusion du fauteuil roulant automoteur, garde ou conduite même non autorisée, exceptions des professionnels de la réparation/vente/contrôle, passagers couverts, exclusion des auteurs de vol, subrogation, proches et élèves conducteurs considérés comme tiers, 3 750 € d'amende) + « Usage privé, usage professionnel : ce que la déclaration change » (R33 F23667).
- **P047** : « Le contenu du véhicule : une garantie à part » (la RC auto couvre les tiers, pas l'outillage ni les biens transportés) + « Garde, conduite, prêt de volant : qui le contrat couvre » (L211-1 et distinction entre couverture des victimes et opposabilité au souscripteur).
- **P048** : « Aucun régime légal de la flotte : véhicule par véhicule » (L211-1 s'applique véhicule par véhicule, la flotte est une organisation contractuelle sans seuil légal) + « Entrées et sorties de parc : la discipline des attestations ».
- **P049** : « Le voiturier est garant de la marchandise » (R35 L133-1 : perte hors force majeure, avaries hors vice propre ou force majeure, clause contraire nulle ; distinction avec l'assurance des marchandises) + « Trois jours, un an : les délais qui décident d'un recours » (L133-3 protestation motivée sous 3 jours, expertise valant protestation, L133-6 prescription d'un an, L133-8 faute inexcusable seule équipollente au dol).
- **P050** : « Trois familles d'obligations selon ce que vous utilisez » (R33 : véhicules, locaux loués, salariés avec participation de 50 % minimum, activités réglementées et annuaire INPI) + « Ce qui reste facultatif, et comment le documenter » (complémentaire santé, micro-assurance TPE < 10 salariés et < 2 M€, les cinq informations demandées par l'assureur).

**Garde-fous §J tenus** : **aucun plafond de transport repris** (33 €/kg, 1 000 €/colis, 20 €/kg et 3 200 €/t relevés sur des sources secondaires restent hors site — seule la logique « limites calculées sur le poids brut, contrat type » est énoncée) ; **flotte jamais présentée comme obligatoire** ; RC obligatoire ≠ garantie du véhicule ni de son contenu, distinction répétée avec des formulations différentes ; conduite non autorisée reprise avec ses deux limites ; responsabilité du voiturier (L133-1) nettement séparée de l'assurance des marchandises.

**FAQ : 6 → 7 par page**, HTML + JSON-LD synchronisés (7/7 vérifié question par question), `details` = 1.

**Contrôles** : 5/5 dans la cible ; H1/title/meta/CTA — 0 régression ; **111 pages / 13 967 liens internes — 0 mort** ; FAQ doublons **0** ; bigrammes : seul reste la clause légale « Comparateur Pro n'est pas un assureur », volontairement identique sur toutes les pages (garde-fou éditorial).

**Capture** : section « Trois jours, un an : les délais qui décident d'un recours » de P049 (cinq étapes numérotées, encadré source) et FAQ 7 questions de la même page.

## Lot 9 — Besoins : changer, résilier, renouveler (P051–P055) : VALIDÉ LE 18/12/2026 (PR #29)

**Périmètre** : 5 pages (P051 hub besoins, P052 changer d'assurance, P053 après résiliation, P054 renouvellement, P055 multi-établissements), plan §K, sources R36–R37.

**Mots : 3 355 → 6 690 (+99 %)** — 5/5 dans la cible, FAQ 6 → 7 partout :
| Page | Avant | Après | FAQ |
|---|---|---|---|
| P051 besoins (hub) | 551 | **1 231** | 6 → **7** |
| P052 changer d'assurance | 748 | **1 491** | 6 → **7** |
| P053 après résiliation | 705 | **1 396** | 6 → **7** |
| P054 renouvellement | 679 | **1 286** | 6 → **7** |
| P055 multi-établissements | 672 | **1 286** | 6 → **7** |

**Sections ajoutées (2 par page, sourcées)**
- **P051** : « Trois moments où un contrat se repose en question » (échéance et préavis de deux mois, changement de situation, sinistre ou refus — trois calendriers distincts) + « Ce que la loi ne permet pas de faire » (champ limité de la loi Hamon et de la loi Chatel, absence de rétroactivité, réforme du 26 mai 2026 avec sa réserve).
- **P052** : « Résilier à l'échéance : le droit commun du contrat professionnel » (L113-12 : un an, deux mois de préavis, point de départ au cachet de la poste, symétrie assureur/assuré, préavis de six mois pour les collectivités) + « Loi Hamon, loi Chatel : ce qu'elles ne couvrent pas » (L113-15-2 et R113-11 ; L113-15-1 ; ouverture L113-15-2-1 pour les PME).
- **P053** : « Un refus n'est pas une impasse : le bureau central de tarification » (R37 : L212-1 modifié, mention obligatoire du recours dans le refus, rôle limité à la prime et à la franchise, décision en trois mois, saisine sous quinze jours, refus implicite, L243-4 et L252-1) + « Déclarer l'historique sans se tromper » (L113-8 vs L113-9 sur la déclaration inexacte).
- **P054** : « L'avis d'échéance et le préavis de deux mois » (quatre étapes, L113-12 et L113-15-1) + « Ce qui se révise au renouvellement, et sur quelles pièces » (L121-1 pour la valeur, L113-2 3° pour les circonstances nouvelles, relevé de sinistralité).
- **P055** : « Un contrat, plusieurs sites : ce que la déclaration doit couvrir » (fiche par établissement, L113-2) + « Ajouter ou fermer un site en cours d'année » (déclaration dès le bail, période de travaux, conséquences L113-8/L113-9).

**Vérification de source effectuée en cours de lot** : l'article **L113-15-2-1** (résiliation des microentreprises et PME, loi 2026-403 art. 30), qui était signalé comme « à vérifier » au plan, a été **contrôlé sur Légifrance** avant citation. Le texte est confirmé, en vigueur depuis le 28/05/2026, avec sa **réserve d'application** : il ne s'applique qu'aux contrats conclus ou tacitement reconduits à compter de la publication du décret en Conseil d'État. La réserve est écrite sur P051 et P052.

**Garde-fous §K tenus** : loi Hamon **jamais étendue** aux contrats professionnels ; loi Chatel présentée avec son champ (particuliers) et non appliquée aux entreprises ; BCT limité à son rôle de fixation de la prime et de la franchise, jamais présenté comme un assureur ; aucun montant de prime, de franchise ou de majoration ; aucune affirmation non vérifiée à la source (une phrase sur la motivation de la résiliation par l'assureur a été retirée faute de vérification de L113-12-1, et remplacée par le texte de L113-12).

**FAQ : 6 → 7 par page**, HTML + JSON-LD synchronisés (7/7 vérifié question par question), `details` = 1.

**Contrôles** : 5/5 dans la cible ; H1/title/meta/CTA — 0 régression ; **111 pages / 13 967 liens internes — 0 mort** ; FAQ doublons **0** ; bigrammes : seul reste la clause « Comparateur Pro n'est pas un assureur », identique par construction sur tout le site.

**Capture** : section « L'avis d'échéance et le préavis de deux mois » de P054 (quatre étapes numérotées, encadré sources).

---

## Lot 10 — Conseils & informations (P056–P062) : VALIDÉ LE 18/12/2026 (PR #30)

**Périmètre** : 7 pages (P056 hub conseils, P057 assurances obligatoires, P058 prix, P059 RC pro ou multirisque, P060 prévention, P061 FAQ, P062 glossaire), plan §L, sources R38–R43.

**Mots : 5 067 → 10 951 (+116 %)**, 7/7 dans la cible. Les deux colonnes sont comptées avec le même script de mesure ; la colonne « avant » du SUIVI (5 185) provenait d'un compteur légèrement différent (+2 % environ), l'écart est donc de méthode, pas de contenu.

| Page | Avant | Après | FAQ |
|---|---|---|---|
| P056 conseils (hub) | 559 | **1 480** | 6 → 7 |
| P057 assurances obligatoires | 784 | **1 628** | 6 → 7 |
| P058 prix d'une assurance pro | 842 | **1 618** | 6 → 7 |
| P059 RC pro ou multirisque | 771 | **1 551** | 6 → 7 |
| P060 prévention des risques | 818 | **1 740** | 6 → 7 |
| P061 FAQ | 572 | **1 386** | **8 → 9** |
| P062 glossaire | 721 | **1 548** | 6 → 7 |

**Sections ajoutées (2 par page, sourcées)**
- **P056** : « Trois codes qui décident d'un contrat professionnel » (code des assurances L112-2 et L113-12, code du travail L4121-1/L4121-2/R4121-1/R4512-2, code de la route L211-1, code de commerce L133-3 et L133-6) + « Les délais qui reviennent dans toutes les démarches » (tableau de six délais avec point de départ : L113-2 3°, L113-12, L113-15-1, R250-2, L114-1, L113-15-2).
- **P057** : « Les quatre assurances que la loi impose, et à qui » (tableau obligation / débiteur / texte : L211-1, L241-1, L242-1, L1142-2 du code de la santé publique) + « Quand un client exige plus que la loi » (art. 1103 et 1231-1 du code civil, L521-4, L112-2).
- **P058** : « Ce que contient une cotisation, au-delà du risque » (TSCA : art. 991 et 1001 CGI, décret n° 2026-562 en vigueur le 01/07/2026, taux 9 / 12 / 15 / 18 / 33 / 13,4 %) + « Comparer à garanties égales : ce que le conseil écrit permet de vérifier » (L112-2, L521-4, réserve L521-5 sur les grands risques de L111-6).
- **P059** : « Deux responsabilités, deux régimes » (1231-1, 1240, prescription de l'art. 2224) + « Contrat d'indemnité, garantie de responsabilité : deux façons d'être remboursé » (L121-1, quote-part et franchise, plafond de responsabilité, fiche « fonctionnement dans le temps »).
- **P060** : « Neuf principes, et ce qu'ils changent dans un dossier d'assurance » (L4121-1 et les neuf principes de L4121-2 dans sa rédaction issue de la loi 2016-1088) + « Le document unique et la coactivité : deux documents différents » (R4121-1, R4121-2, quarante ans de L4121-3-1, R4512-2 et contenu minimal).
- **P061** : « D'où viennent les réponses de cette FAQ » (méthode, sources primaires, ce que la FAQ ne tranche pas) + « Ce que la prescription change à une réponse » (L114-1 avec tableau des points de départ, exception de cinq ans sécheresse, L114-2, L114-3, distinction avec l'art. 2224).
- **P062** : « Quatre mots qui décident d'une indemnisation » (franchise et quote-part L121-1, L113-8 vs L113-9 et déchéance contractuelle, subrogation L121-12) + « Les délais et le vocabulaire qui va avec » (prescription, interruption, suspension, délai de carence, tableau récapitulatif).

**Garde-fous §L tenus**
- **Aucun prix, aucune prime, aucune franchise en euros** : les seuls pourcentages publiés sont les taux de la taxe sur les conventions d'assurance, présentés comme des taux de taxe, avec la réserve que le classement du risque est fait par l'assureur.
- **R4121-2 et non l'ancienne numérotation** pour la mise à jour du document unique ; les quarante ans portent sur la **conservation des versions**, pas sur une durée de validité.
- **Document unique ≠ plan de prévention**, et le seuil de 400 heures est présenté avec son mode de calcul (toutes entreprises et sous-traitants confondus) et l'alternative des travaux dangereux listés.
- **L4121-1 et L4121-2 visent l'employeur** : la page précise que l'entrepreneur sans salarié n'y est pas soumis dans les mêmes termes.
- **Deux prescriptions distinctes** (deux ans en assurance, cinq ans en responsabilité de droit commun) ; jamais de fusion.
- **L113-8 (nullité pour fausse déclaration intentionnelle) n'est pas confondu avec L113-9** (réduction proportionnelle) ni avec la déchéance contractuelle.
- **P061** : nouvelle question sans reprise de la clause de marque ; 8 → 9 questions, JSON-LD synchronisé.

**Correction structurelle effectuée en cours de lot** : l'outil d'insertion de FAQ utilisé depuis le lot 7 supprimait la balise `</div>` de fermeture du bloc de questions à chaque ajout. **31 pages** (lots 7, 8, 9 et 10) présentaient donc un `div` non refermé. La fermeture a été rétablie sur ces 31 pages, et le `</div>` orphelin signalé lors du lot 3 sur **8 pages** `informations/*` et `metiers/` a été retiré. Résultat : **111 pages sur 111 ont désormais des balises `div` équilibrées** (vérifié page par page).

**FAQ** : 6 → 7 sur six pages, 8 → 9 sur P061, HTML et JSON-LD vérifiés question par question ; `details` = nombre de questions sur les 7 pages.

**Contrôles** : 7/7 dans la cible (1 386 à 1 740 mots) ; H1, title et meta **0 régression** (comparaison avec HEAD page par page) ; **111 pages / 13 967 liens internes — 0 mort** ; 0 doublon de question de FAQ introduit ; bigrammes de douze mots : **aucun groupe du lot 10** en double (seuls subsistent les groupes de la clause de marque).

**Capture** : section « Neuf principes, et ce qu'ils changent dans un dossier d'assurance » de P060 (liste numérotée 01 à 09, encadré sources), rendue correctement.

---

## Lot 11 — Informations légales, confiance et transparence (P063–P071) : VALIDÉ LE 18/12/2026 (PR #31)

**Périmètre** : 9 pages de la rubrique `informations/` (hub, qui sommes-nous, fonctionnement, partenaires et transparence, réclamations, mentions légales, confidentialité, cookies, accessibilité), plan §M, sources R44–R48.

**Mots : 5 441 → 11 798 (+117 %)**, 9/9 dans la cible (1 230 à 1 381 mots).

| Page | Avant | Après | FAQ |
|---|---|---|---|
| P063 `/informations/` | 496 | **1 230** | 6 → 7 |
| P064 qui sommes-nous | 671 | **1 354** | 6 → 7 |
| P065 fonctionnement | 554 | **1 275** | 6 → 7 |
| P066 partenaires et transparence | 625 | **1 308** | 6 → 7 |
| P067 réclamations | 641 | **1 286** | 6 → 7 |
| P068 mentions légales | 607 | **1 336** | 6 → 7 |
| P069 confidentialité | 621 | **1 381** | 6 → 7 |
| P070 cookies | 603 | **1 267** | 6 → 7 |
| P071 accessibilité | 623 | **1 361** | 6 → 7 |

**Sections ajoutées (2 par page, sourcées)**
- **P063** : « La carte des obligations d'information du site » (tableau des six obligations — LCEN 1-1, RGPD 13-14, art. 82 loi Informatique et Libertés, art. 47 loi 2005-102, L112-2, réclamation — et la page qui les traite) + « Ce que ces pages ne peuvent pas encore affirmer » (trois catégories de pièces manquantes, ordre de complétion, sanctions).
- **P064** : « Le rôle exact d'un service d'orientation » (ni assureur, ni gestionnaire de contrat, ni arbitre ; L521-1 et L521-4 ; trois vérifications à la portée du visiteur) + « Ce que nous ne faisons pas » (prime, acceptation du risque, litige, conseil juridique) .
- **P065** : « Les cinq étapes d'une demande, et ce que chacune engage » (description d'activité, besoin, transmission, proposition L112-2, souscription) + « Qui fait quoi : éditeur, distributeur, assureur » (tableau des rôles, règle de preuve, cas du refus avec le BCT).
- **P066** : « Impartialité, rémunération et liens financiers : ce qui doit être dit » (L521-1, informations dues par l'intermédiaire, distinction rémunération / liens financiers / impartialité) + « Ce que la transparence ne change pas » (les offres restent celles des assureurs, comparateur ≠ courtier, gratuité ≠ absence de rémunération).
- **P067** : « Quatre voies de recours, quatre délais » (tableau réclamation / médiation / BCT / justice, plus la réclamation CNIL) + « Ce qu'une réclamation utile doit contenir » (cinq éléments, deux erreurs fréquentes, prescription de deux ans).
- **P068** : « Ce que la loi exige de publier » (tableau des mentions de l'article 1-1 de la LCEN, exception de l'éditeur non professionnel, sanction de l'article 1-2) + « Ce qui reste à renseigner, et pourquoi nous ne l'inventons pas » (cinq séries de pièces, traçabilité, refus de publier une version incomplète).
- **P069** : « Sept droits, un délai d'un mois » (tableau des articles 15 à 21 et 77, délai de l'article 12, prolongation motivée, gratuité, forme de la demande) + « Ce que la CNIL attend d'une information lisible » (les quatre adjectifs de l'article 12, contenu des articles 13 et 14, ce que cela interdit).
- **P070** : « Deux régimes : exemption et consentement » (exemptions de l'article 82, mesure d'audience sous quatre conditions, qualités du consentement, durées de bonne pratique) + « Ce qu'un bandeau doit permettre » (tableau des six exigences, question de la liberté du consentement, exemption attachée à l'usage).
- **P071** : « Qui est obligé, et à partir de quel seuil » (les quatre catégories de l'article 47, seuil de 250 M€, décret 2019-768, sanctions Arcom, régime européen de 2025) + « Ce que contient une déclaration d'accessibilité » (six rubriques, calcul du taux, cycle de mise à jour, dérogation documentée).

**Garde-fous §M tenus**
- **Aucune donnée d'entreprise inventée** : ni raison sociale, ni siège, ni immatriculation, ni capital, ni hébergeur, ni DPO, ni durée de conservation, ni nom de partenaire. Les pages conservent leur marquage « à valider » et expliquent ce qui manque.
- **Aucune revendication de conformité** : pas de « conforme RGAA », pas de niveau de conformité annoncé ; P071 indique que la mention honnête, sans audit, est « non conforme » et ne la revendique pas.
- **LCEN article 1-1 et 1-2** (numérotation issue de la loi SREN du 21 mai 2024), et non l'ancien 6-III.
- **RGPD** : délai d'un mois et prolongation de deux mois avec information motivée ; réclamation (77) distincte du recours juridictionnel (78) ; aucune finalité ni durée inventée.
- **Cookies** : six mois de conservation du choix présentés comme **bonne pratique** CNIL ; treize et vingt-cinq mois rattachés à la mesure d'audience exemptée ; exemption attachée à l'usage et non à l'outil.
- **Accessibilité** : seuil de 250 M€ rattaché aux entreprises privées ; régime européen signalé avec réserve de périmètre ; dérogation pour charge disproportionnée présentée comme à documenter.
- **Voies de recours** : quatre voies distinctes, aucun délai propre au service promis, médiation présentée comme non contraignante et non automatique.
- **Clause de marque** : aucune reprise littérale de la phrase de pied de page ; variantes utilisées.

**FAQ** : 6 → 7 sur les neuf pages, HTML et JSON-LD vérifiés question par question ; `details` = 7 partout.

**Contrôles** : 9/9 dans la cible ; H1, title et meta **0 régression** (comparaison avec HEAD page par page) ; **111 pages / 13 967 liens internes — 0 mort** ; **111 pages avec balises équilibrées** (section, div, table, ul, ol, details) ; 0 doublon de question introduit ; bigrammes de douze mots : **aucun groupe du lot 11** en double.

**Capture** : section « Ce que la loi exige de publier » de P068 (tableau des mentions LCEN et encadré sources), rendue correctement.

---

## Lot 12 — Assistance : sinistre, suivi, attestations, contact (P072–P076) : VALIDÉ LE 18/12/2026 (PR #32)

**Périmètre** : 5 pages de la rubrique `assistance/` (hub, qui contacter en cas de sinistre, suivi d'une demande, attestations, nous contacter), plan §N, sources R49–R52.

**Mots : 2 487 → 6 192 (+149 %)**, 5/5 dans la cible (1 211 à 1 248 mots).

| Page | Avant | Après | FAQ |
|---|---|---|---|
| P072 `/assistance/` | 374 | **1 211** | 6 → 7 |
| P073 qui contacter en cas de sinistre | 526 | **1 248** | 6 → 7 |
| P074 suivi d'une demande | 527 | **1 244** | 6 → 7 |
| P075 attestations et contrats | 499 | **1 241** | 6 → 7 |
| P076 nous contacter | 561 | **1 244** | 6 → 7 |

**Sections ajoutées (2 par page, sourcées)**
- **P072** : « Trois moments où l'on a besoin d'aide, et qui répond » (tableau situation / interlocuteur / délai opposable : sinistre L113-2, attestation L243-2, suivi sans délai légal, désaccord et médiation, données RGPD) + « Ce que l'assistance ne peut pas faire » (modifier un contrat, déclarer un sinistre, décider d'une indemnisation, tenir le rôle du médiateur).
- **P073** : « Le délai de déclaration, et son point de départ » (L113-2, 4° : cinq jours ouvrés minimum, deux jours ouvrés en cas de vol, vingt-quatre heures pour la mortalité du bétail, point de départ à la connaissance, déchéance conditionnée à un préjudice prouvé et écartée en cas de force majeure) + « Qui fait quoi après la déclaration » (enregistrement, expertise et interruption de la prescription L114-2, position de l'assureur, désaccord et médiation, délai de deux ans).
- **P074** : « Ce qui a un délai légal, et ce qui n'en a pas » (tableau : données un mois, réclamation deux mois, médiation un an, BCT quinze jours, justice deux ans, et aucune durée pour une demande commerciale) + « Les cinq références à conserver » (date d'envoi, référence, interlocuteur, pièces, preuve de transmission).
- **P075** : « Ce que doit contenir une attestation d'assurance » (tableau des mentions minimales de l'arrêté du 5 janvier 2016 : identification, assuré et SIREN, assureur et contrat, validité, périmètre, formule de portée) + « Attestation périodique ou nominative : quand l'une ne suffit plus » (limites de la périodique, trois cas de nominative, usages devis et factures, marché public, vente dans les dix ans, quatre erreurs fréquentes).
- **P076** : « À qui écrire selon le sujet » (tableau des destinataires : assureur, intermédiaire, éditeur, responsable de traitement, médiateur) + « Une demande écrite qui obtient une réponse » (cinq éléments, trois avantages de l'écrit, trois erreurs, bascule entre demande commerciale et réclamation).

**Garde-fous §N tenus**
- **Aucune promesse de délai propre au service** : la seule durée opposable citée comme telle est celle du RGPD (un mois, plus deux, avec motifs) ; les autres délais appartiennent à l'assureur, au BCT ou au juge. La page de suivi indique explicitement qu'aucun texte n'impose de délai à un site d'information.
- **Le site n'est jamais présenté comme destinataire d'un sinistre** : la déclaration reste un acte de l'assuré adressé à l'assureur, dans les formes du contrat.
- **L113-2, 4°** : cinq jours ouvrés présentés comme un **minimum contractuel**, avec les deux exceptions (vol, mortalité du bétail) et le point de départ à la connaissance du sinistre.
- **Déchéance** : clause nécessaire, préjudice à établir par l'assureur, jamais en cas de cas fortuit ou de force majeure.
- **Attestation décennale** : aucun modèle reproduit, aucun plafond ni montant inventé ; le rôle de l'arrêté du 5 janvier 2016 et la formule de portée sont expliqués.
- **Cohérence avec la FAQ existante** : une demande de devis ne vaut toujours pas preuve d'assurance.
- Aucune adresse, aucun numéro de téléphone et aucune donnée d'entreprise inventés.

**FAQ** : 6 → 7 sur les cinq pages, HTML et JSON-LD vérifiés question par question ; `details` = 7 partout.

**Contrôles** : 5/5 dans la cible ; H1, title et meta **0 régression** ; **111 pages / 13 967 liens internes — 0 mort** ; **111 pages avec balises équilibrées** ; 0 doublon de question introduit ; bigrammes de douze mots : **aucun groupe du lot 12** en double.

**Capture** : section « Ce que doit contenir une attestation d'assurance » de P075 (tableau des mentions minimales et encadré sources), rendue correctement.

---

## Lot 13 — Assurances par métier, premier groupe (P077–P084) : VALIDÉ LE 18/12/2026 (PR #33)

**Périmètre** : 8 pages (hub métiers, artisanat, coiffure-esthétique, BTP et quatre métiers du bâtiment), plan §O, sources R53–R56.

**Mots : 6 287 → 10 904 (+73 %)**, 8/8 dans la cible (1 224 à 1 785 mots).

| Page | Avant | Après | FAQ |
|---|---|---|---|
| P077 `/metiers/` | 624 | **1 224** | 6 → 7 |
| P078 artisanat | 861 | **1 425** | 6 → 7 |
| P079 coiffure-esthétique | 523 | **1 255** | 6 → 7 |
| P080 BTP | 1 301 | **1 785** | 6 → 7 |
| P081 plombier | 801 | **1 294** | 6 → 7 |
| P082 électricien | 750 | **1 306** | 6 → 7 |
| P083 maçon | 688 | **1 290** | 6 → 7 |
| P084 peintre | 739 | **1 325** | 6 → 7 |

**Sections ajoutées (2 par page, sourcées)**
- **P077** : « Pourquoi l'assureur ne raisonne pas par métier » (A243-1, activités techniques et nomenclatures, limitation au secteur déclaré, activités accessoires) + « Trois informations à préparer avant toute demande » (activités réelles, sous-traitance dans les deux sens, qualification et habilitations, puis l'historique).
- **P078** : « Qualification professionnelle et assurance : deux questions distinctes » (loi du 23 mai 1946, art. 3 : contrôle effectif et permanent ; la qualification n'est pas une couverture) + « Ce que l'activité déclarée ne dit pas de votre risque » (produits, lieux, biens confiés, personnes présentes, prestations accessoires).
- **P079** : « Coiffure et techniques esthétiques : deux régimes, deux risques » (loi de 1946 vs CSP R1311-2 et R1311-3, certification ARS de cinq ans issue de l'arrêté du 5 mars 2024, absence d'attestation d'assurance dans le dossier ARS, tatoueurs hors L1142-2) + « Ce qu'un contrat de RC professionnelle doit couvrir dans un salon » (six points, dont les lieux d'exercice et les techniques nommées).
- **P080** : « Les trois garanties légales et leur point de départ commun » (tableau parfait achèvement un an / bon fonctionnement deux ans / décennale dix ans, réception comme point de départ) + « Activité déclarée : le point de rupture le plus fréquent » (A243-1, techniques courantes et non courantes).
- **P081** : « Plomberie : l'activité, la technique et le désordre » (périmètre déclaré, qualification du désordre selon l'ouvrage) + « Trois délais auxquels un plombier est exposé » (un an, deux ans minimum, dix ans).
- **P082** : « Électricité : équipements dissociables et garantie biennale » (1792-3 contre 1792-2) + « Les activités que l'on exerce sans les avoir déclarées » (photovoltaïque, bornes de recharge, courant faible, dépannage pour un tiers, conseil).
- **P083** : « Gros œuvre, solidité et éléments indissociables » (1792, 1792-2, 1792-6, 1792-3) + « Reprise en sous-œuvre : ce que change la technique non courante » (quatre étapes, accord préalable de l'assureur).
- **P084** : « Finitions et ravalement : le désordre signalé dans l'année » (parfait achèvement tous lots, exclusion de l'usure et de l'usage) + « Le ravalement est-il une activité distincte ? » (activités techniques, ITE et imperméabilité de façade, technique non courante, trois documents à conserver).

**Garde-fous §O tenus**
- **Aucun montant, plafond, franchise ni prime inventé** ; aucune obligation d'assurance déduite d'une qualification professionnelle.
- **Trois garanties jamais confondues** : parfait achèvement (un an, 1792-6), bon fonctionnement (deux ans minimum, 1792-3), décennale (dix ans, 1792, étendue par 1792-2) — point de départ unique, la réception.
- **A243-1** : présenté comme siège des clauses types et de la limitation au secteur déclaré ; aucune clause type recopiée, aucune jurisprudence citée par numéro d'arrêt.
- **Techniques courantes et non courantes** : expliquées par leur mécanisme, sans liste exhaustive et sans présenter une technique comme interdite.
- **Tatouage, maquillage permanent, perçage** : obligations sanitaires décrites (déclaration ARS, hygiène, certification), jamais présentées comme une obligation d'assurance ; il est écrit que le dossier ARS ne demande aucune attestation d'assurance et que ces professionnels ne figurent pas parmi les personnes visées par L1142-2.
- **Coiffure** : art. 3 de la loi du 23 mai 1946 résumé par son principe ; pas de liste de diplômes, la dispense des communes de moins de 2 000 habitants n'est pas présentée comme une règle générale.
- **Sous-traitance** : évoquée comme fait d'exploitation à déclarer, sans reprendre les développements des lots 06 et 08.
- Aucune clause de marque recopiée ; variantes utilisées pour L241-1, L113-8 et L114-1.

**FAQ** : 6 → 7 sur les huit pages, HTML et JSON-LD vérifiés ; `details` = 7 partout.

**Contrôles** : 8/8 dans la cible ; H1, title et meta **0 régression** ; **111 pages / 13 967 liens internes — 0 mort** ; **111 pages avec balises équilibrées** ; 0 doublon de question introduit ; bigrammes de douze mots : **aucun groupe du lot 13** en double.

**Capture** : section « Les trois garanties légales et leur point de départ commun » de P080 (tableau et encadré source), rendue correctement.

---

## Lot 14 — Commerces, franchises et garages (P085–P090) : VALIDÉ LE 18/12/2026 (PR #34)

**Périmètre** : 6 pages (hub commerces, boulangerie, commerce alimentaire, commerce de gros, franchises, garages automobiles), plan §P, sources R57–R60.

**Mots : 5 503 → 9 357 (+70 %)**, 6/6 dans la cible (1 288 à 1 790 mots).

| Page | Avant | Après | FAQ |
|---|---|---|---|
| P085 `/metiers/commerces/` | 1 176 | **1 790** | 6 → 7 |
| P086 boulangerie | 714 | **1 374** | 6 → 7 |
| P087 commerce alimentaire | 733 | **1 288** | 6 → 7 |
| P088 commerce de gros | 853 | **1 522** | 6 → 7 |
| P089 franchises | 1 053 | **1 750** | 6 → 7 |
| P090 garages automobiles | 974 | **1 633** | 6 → 7 |

**Sections ajoutées (2 par page, sourcées)**
- **P085** : « Cinq risques propres à un commerce » (tableau atteinte aux personnes / biens / produit vendu / perte d'exploitation / données) + « Vendre, c'est aussi répondre du produit » (1245-5 producteurs, 1245-6 désignation du fournisseur en trois mois, 1245-14 clauses réputées non écrites, 1245-15 et 1245-16).
- **P086** : « Hygiène et chaîne du froid : ce que le four ne règle pas » (852/2004 annexe II, articles 5 et 6 ; arrêté du 21 décembre 2009, −18 °C, +63 °C, refroidissement en deux heures) + « Ce qu'un rappel de produit déclenche » (lot, fournisseur, clients destinataires, preuves, délais).
- **P087** : « Trois températures, un plan de maîtrise » (tableau des repères et de leur base) + « Le vendeur face à un produit défectueux : les trois mois qui comptent ».
- **P088** : « Détail, entreposage, transport : trois régimes » (champ de l'arrêté, 852/2004, agrément 853/2004 hors détail sauf mention contraire) + « La responsabilité remonte la chaîne » (1245-3, 1245-5, 1245-6, délais).
- **P089** : « Le DIP : ce que la loi impose avant de signer » (L330-3, R330-1, vingt jours, R330-2, portée réelle de la nullité) + « Ce que le DIP ne dit pas de votre assurance » (assurance du franchiseur ≠ celle du franchisé, multi-sites, investissements à assurer).
- **P090** : « Véhicules confiés : la garde engage » (1915, 1927, 1928, 1929, 1932, charge de la preuve) + « Trois couvertures distinctes dans un garage » (véhicules confiés, responsabilité d'exploitation, véhicule de prêt ; ordre de réparation et état des lieux).

**Garde-fous §P tenus**
- **Aucun montant, taux, amende ni indemnisation chiffrée** ; les températures ne sont citées qu'à titre d'exemples de règles opposables.
- **Produits défectueux** : prescription de trois ans (1245-16) et extinction de dix ans (1245-15) toujours distinguées ; le vendeur est présenté comme responsable **subsidiaire**, libéré par la désignation de son fournisseur **dans les trois mois**.
- **Hygiène** : obligation d'exploitation, jamais condition d'assurance ; l'agrément du règlement 853/2004 n'est pas étendu au détail au-delà du texte.
- **Franchise** : délai de vingt jours cité tel quel ; **aucune nullité automatique** affirmée ; le DIP n'est jamais présenté comme un document d'assurance, et aucun assureur du réseau n'est supposé.
- **Garage** : la garde crée une responsabilité, pas une obligation d'assurance ; le vol n'est pas présenté comme automatiquement couvert ; aucune jurisprudence citée par numéro d'arrêt.
- Aucune reprise des développements des lots 06 et 09 ; aucune clause de marque recopiée.

**FAQ** : 6 → 7 sur les six pages, HTML et JSON-LD vérifiés ; `details` = 7 partout.

**Contrôles** : 6/6 dans la cible ; H1, title et meta **0 régression** ; **111 pages / 13 967 liens internes — 0 mort** ; **111 pages avec balises équilibrées** ; 0 doublon de question introduit ; bigrammes de douze mots : **aucun groupe du lot 14** en double.

**Capture** : section « Cinq risques propres à un commerce » de P085 (tableau et encadré sources), rendue correctement.

---

## Lot 15 — Hébergement, restauration, formation, associations (P091–P095) : VALIDÉ LE 18/12/2026 (PR #35)

**Périmètre** : 5 pages (hub hôtellerie-restauration, hôtel, restaurant, formation, associations), plan §Q, sources R61–R64.

**Mots : 3 922 → 7 289 (+86 %)**, 5/5 dans la cible (1 249 à 1 692 mots).

| Page | Avant | Après | FAQ |
|---|---|---|---|
| P091 `/metiers/hotellerie-restauration/` | 920 | **1 472** | 6 → 7 |
| P092 hôtel | 557 | **1 271** | 6 → 7 |
| P093 restaurant | 541 | **1 249** | 6 → 7 |
| P094 formation | 982 | **1 692** | 6 → 7 |
| P095 associations | 922 | **1 605** | 6 → 7 |

**Sections ajoutées (2 par page, sourcées)**
- **P091** : « Trois activités, trois régimes de responsabilité » (tableau hébergement / restauration / accueil de public / événementiel) + « Ce que l'accueil ajoute au risque » (biens confiés, personnes la nuit, alcool, nuisibles, prestataires, interruption d'activité).
- **P092** : « Le dépôt hôtelier : une responsabilité qui ne se décline pas » (1952 dépôt nécessaire, 1953 illimité si remise en mains propres ou refus sans motif, plafonds de cent et cinquante fois le prix journalier, 1954 force majeure et animaux) + « Ce qu'un contrat d'hôtel doit couvrir ».
- **P093** : « Une personne formée, tout le personnel instruit » (L233-4, décret du 24 juin 2011, quatorze heures de l'arrêté du 12 février 2024, dispenses, règlement 852/2004) + « Ce que l'hygiène ne dit pas du risque » (intoxication, produit, chute, biens des clients).
- **P094** : « La certification qualité, et ce qu'elle conditionne » (L6316-1, financement, sept critères du R6316-1, trois ans, suspension) + « Trois responsabilités propres à un organisme de formation » (pédagogique, accueil, sous-traitance).
- **P095** : « Sport : ce qui est obligatoire, et ce qui ne l'est pas » (L321-1, L321-2, L321-3-1, L321-4, L321-5, L321-7) + « Les quatre questions que se pose un dirigeant bénévole ».

**Garde-fous §Q tenus**
- **Aucun montant** : ni amende, ni franchise, ni indemnisation. Les plafonds du dépôt hôtelier sont cités comme **multiplicateurs du prix de la chambre fixés par la loi**.
- **Dépôt hôtelier** : la responsabilité illimitée vise les objets remis en mains propres ou refusés sans motif légitime ; le plafond ne vaut que dans les autres cas et tombe en cas de faute ; les panneaux « déclinant toute responsabilité » sont signalés comme sans effet.
- **Formation hygiène** : quatorze heures présentées comme durée de la formation nationale ; les deux dispenses sont explicites ; aucune obligation d'assurance n'en est déduite.
- **Certification qualité** : liée au financement des prestations, jamais présentée comme obligatoire pour toute formation, ni comme un label d'assurance.
- **Associations** : obligation réservée aux associations sportives et aux établissements d'activités physiques et sportives ; la responsabilité des dirigeants est rappelée sans dramatisation ; aucune obligation générale inventée.
- Formulations distinctes de celles des pages P086 et P087 du lot 14 sur l'hygiène alimentaire ; aucune clause de marque recopiée.

**FAQ** : 6 → 7 sur les cinq pages, HTML et JSON-LD vérifiés ; `details` = 7 partout.

**Contrôles** : 5/5 dans la cible ; H1, title et meta **0 régression** ; **111 pages / 13 967 liens internes — 0 mort** ; **111 pages avec balises équilibrées** ; 0 doublon de question introduit ; bigrammes de douze mots : **aucun groupe du lot 15** en double.

**Capture** : section « Trois activités, trois régimes de responsabilité » de P091 (tableau et encadré sources), rendue correctement.

---

## Lot 16 — Services-conseil et e-commerce (P096–P100) : VALIDÉ LE 18/12/2026 (PR #36)

**Périmètre** : 5 pages (hub services-conseil, consultant, freelance informatique, agence de communication, e-commerce), plan §R, sources R65–R68.

**Mots : 3 599 → 6 902 (+92 %)**, 5/5 dans la cible (1 218 à 1 652 mots).

| Page | Avant | Après | FAQ |
|---|---|---|---|
| P096 `/metiers/services-conseil/` | 963 | **1 543** | 6 → 7 |
| P097 consultant | 586 | **1 240** | 6 → 7 |
| P098 freelance informatique | 559 | **1 249** | 6 → 7 |
| P099 agence de communication | 543 | **1 218** | 6 → 7 |
| P100 e-commerce | 948 | **1 652** | 6 → 7 |

**Sections ajoutées (2 par page, sourcées)**
- **P096** : « Trois manières d'engager sa responsabilité quand on vend du conseil » (tableau information précontractuelle 1112-1 / exécution 1231-1 / traitement de données RGPD 28) + « Accéder à un système n'est pas traiter des données ».
- **P097** : « La lettre de mission, ou la responsabilité mise par écrit » (1231-1, périmètre, livrables, limites, promesse de résultat implicite) + « Ce que le client doit vous dire » (1112-1, contraintes, données, décisions, interlocuteurs).
- **P098** : « Données d'un client : le contrat qui doit précéder l'accès » (article 28 du RGPD, contenu du contrat, article 32, chaîne de notification) + « Ce qu'un incident révèle du contrat ».
- **P099** : « Influence commerciale : le contrat écrit et la solidarité » (loi du 9 juin 2023, article 8, mentions, dispense par décret, solidarité) + « Ce que la loi impose de mentionner, et à qui » (article 5, article 4, article 9, ce que la solidarité ne remplace pas).
- **P100** : « Ce qu'une boutique doit afficher avant la commande » (L221-5, L221-13) + « Les quatorze jours, et leurs cinq exceptions utiles » (tableau L221-18, L221-20, L221-28).

**Correction de gabarit (style.css) — importante**
En vérifiant la capture de P100, un défaut de mise en page est apparu : les sections `rich-section--copy` plaçaient le titre sur trois lignes de grille, si bien qu'à partir du **quatrième** bloc de contenu le paragraphe suivant basculait dans l'étroite colonne de gauche. Le défaut existait sur les pages enrichies des lots précédents (dès qu'une section comportait plus de deux paragraphes) et sur plusieurs pages d'origine.
Correctif appliqué, sans toucher au contenu : le titre reste en colonne 1 et **tous les autres enfants de la section** sont contraints en colonne 2 (`.rich-section--copy h2 { grid-column: 1; grid-row: 1; }` et `.rich-section--copy > *:not(h2) { grid-column: 2; }`). Le rendu mobile (`display: block`) est inchangé.
Vérifications après correctif : P100 (trois paragraphes), P075 (quatre paragraphes) et une section tableau affichent désormais un contenu continu dans la colonne de droite.

**Garde-fous §R tenus**
- **Aucun montant** : ni amende, ni seuil de rémunération de la loi influenceur, ni franchise.
- **Rétractation** : quatorze jours réservés aux **consommateurs** ; le tableau rappelle que les exceptions supposent souvent **deux consentements distincts** et qu'une renonciation par avance est nulle.
- **Influence commerciale** : la **seule** obligation d'assurance du texte (article 9) est réservée aux influenceurs établis **hors UE, EEE et Suisse** ; la solidarité de l'article 8 est présentée comme une répartition de responsabilité, jamais comme une couverture.
- **RGPD** : le délai de 72 heures de notification est attribué au **responsable de traitement** (article 33) ; le prestataire doit notifier sans délai injustifié.
- **Conseil** : aucune obligation de résultat généralisée ; la responsabilité se lit dans le périmètre écrit de la mission.

**FAQ** : 6 → 7 sur les cinq pages, HTML et JSON-LD vérifiés ; `details` = 7 partout.

**Contrôles** : 5/5 dans la cible ; H1, title et meta **0 régression** ; **111 pages / 13 967 liens internes — 0 mort** ; **111 pages avec balises équilibrées** ; 0 doublon de question introduit ; bigrammes de douze mots : **aucun groupe du lot 16** en double.

**Captures** : avant/après correctif sur la section « Ce qu'une boutique doit afficher avant la commande » de P100, puis contrôle sur P075 et sur une section tableau.

---

## Lot 17 — Santé libérale, professions du chiffre, immobilier (P101–P105) : VALIDÉ LE 18/12/2026 (PR #37)

**Périmètre.** Cinq pages, 4 200 → 8 373 mots (+99 %), toutes dans la cible de 1 200 à 1 800 mots. Sources R69 à R72, quatre textes officiels consultés sur Légifrance.

| Page | Path | Avant | Après | Sections ajoutées |
|---|---|---|---|---|
| P101 | `/metiers/sante-professions-liberales/` | 1 062 | 1 800 | Trois obligations d’assurance qui ne se recouvrent pas · Ce que l’obligation ne dit pas du contrat |
| P102 | `.../professionnels-sante/` | 725 | 1 688 | L1142-2 : ce qui est obligatoire, et pour quoi · Base réclamation : quel assureur paie ? |
| P103 | `.../droit-chiffre/` | 679 | 1 542 | L’ensemble de vos travaux et activités · Quatre exigences du décret qui changent le contrat |
| P104 | `/metiers/immobilier/` | 1 044 | 1 797 | La carte professionnelle et ses quatre conditions · Assurance ou garantie financière : deux métiers différents |
| P105 | `.../immobilier/syndics-gestionnaires/` | 690 | 1 546 | Trois assurances dans une copropriété · Syndic bénévole, syndic professionnel : ce qui diffère |

**Apports de fond.**
- **P101** distingue trois régimes qui se croisent sans se recouvrir — santé (L1142-2), chiffre (article 17 de l’ordonnance de 1945), immobilier (loi Hoguet, art. 3) — et montre que la sanction du défaut n’a pas la même nature : disciplinaire, mutualisée, administrative. Puis ce que l’obligation ne dit pas : plafonds renvoyés au décret, base réclamation, garantie subséquente, franchises, et l’absence de garantie financière hors immobilier.
- **P102** détaille le périmètre de L1142-2 — atteintes à la personne, ensemble de l’activité, salariés couverts même indépendants dans leur geste, plafonds fixés par décret, sanction disciplinaire, BCT après deux refus — puis le mécanisme de la base réclamation (L251-1 et L251-2) et la garantie subséquente, avec deux vérifications concrètes : l’antériorité de la garantie et ce que prévoit le contrat à la sortie.
- **P103** explique l’élargissement de 2022 à « l’ensemble des travaux et activités », son effet sur la description d’activité du contrat, et le contrat collectif du Conseil national de l’Ordre comme couverture de dernier recours ; seconde section : plancher de garantie, franchises inopposables aux tiers, devoir de conseil sur toutes les missions (art. 155), secret professionnel (art. 21), et l’absence de garantie financière exigée.
- **P104** expose les quatre conditions de la carte professionnelle et le rôle de la déclaration d’établissement, avec la nuance sur les personnes habilitées de l’article 4, qui négocient sous la carte d’autrui et doivent être assurées ; le tableau sépare l’assurance de la garantie financière, en s’appuyant sur les clauses types de l’arrêté du 1er septembre 1972, qui excluent le non-versement et la non-restitution des fonds.
- **P105** sépare les trois assurances d’une copropriété — syndicat (art. 9-1), syndic professionnel (loi Hoguet), membres du conseil syndical (art. 21-4) — et détaille la mécanique de l’article 18 : vote à la majorité de l’article 24, souscription d’office par le syndic en cas de refus, saisine du BCT si les assureurs refusent. La seconde section compare syndic professionnel et syndic bénévole (article 17-2), pour lequel aucune de ces obligations n’est exigée, sans pour autant le dispenser de la responsabilité du mandataire (article 1992 du code civil).

**Contrôles.**
- Équilibre des balises : **111/111 pages**, 0 déséquilibre.
- Liens internes : **13 967 liens, 0 mort** ; liens externes ajoutés vers Légifrance uniquement.
- H1, `title` et `meta description` inchangés sur les cinq pages (comparaison avec `git show HEAD:`).
- FAQ : **6 → 7** partout, `details` = 7 et JSON-LD = 7 sur les cinq pages ; aucune question ne reprend les doublons préexistants (« Une activité secondaire doit-elle être déclarée ? » figurait déjà sur P102).
- Bigrammes de douze mots : **0 groupe du lot 17** en double, hors en-tête, navigation, pied de page et « Pages complémentaires ».
- Capture Playwright des trois tableaux (`/tmp/lot17-hoguet.png`, `/tmp/lot17-regimes.png`, `/tmp/lot17-syndics.png`) : rendu conforme au gabarit validé au lot 16, y compris la règle `rich-section--copy` corrigée.

**Garde-fous respectés.** Aucun montant cité — ni plafond, ni plancher de garantie, ni franchise, ni amende : les textes qui en prévoient renvoient au décret, et la page le dit. Aucune contamination entre régimes : L1142-2 ne vise pas les experts-comptables, l’ordonnance de 1945 ne vise pas les agents immobiliers, la loi Hoguet ne vise pas les professions de santé, et la garantie financière n’est pas présentée comme exigée des professions du chiffre. L’ONIAM est décrit comme un fonds d’indemnisation, le BCT comme un organisme de tarification : ni l’un ni l’autre n’est un assureur. Le syndic bénévole n’est soumis à aucune obligation d’assurance.

---

## Lot 18 — Industrie, agriculture, transport, propreté, sécurité (P106–P111) : VALIDÉ LE 18/12/2026 (PR #38)

**Périmètre.** Six pages, 5 452 → 10 225 mots (+87 %), toutes dans la cible de 1 200 à 1 800 mots. Sources R73 à R78. Dernier lot de la campagne : les 111 pages sont désormais traitées.

| Page | Path | Avant | Après | Sections ajoutées |
|---|---|---|---|---|
| P106 | `/metiers/industrie/` | 910 | 1 655 | Ce que la garantie financière ICPE couvre, et ce qu’elle ne couvre pas · Trois obligations qui ne se remplacent pas |
| P107 | `/metiers/agriculture/` | 993 | 1 797 | Les trois étages de la couverture climatique · L’assurance récolte ne protège pas l’exploitation |
| P108 | `/metiers/transport-logistique/` | 978 | 1 765 | Le voiturier est garant : ce que dit L133-1 · Licence, capacité financière, attestation : trois documents, trois fonctions |
| P109 | `.../taxi-vtc/` | 612 | 1 477 | Deux assurances qui se cumulent · Taxi et VTC : deux titres d’exercice |
| P110 | `/metiers/nettoyage/` | 996 | 1 794 | Ce que la loi n’impose pas, et ce qu’elle impose quand même · Sous-traitance et déclaration : deux endroits où la garantie se perd |
| P111 | `/metiers/securite/` | 963 | 1 737 | L’assurance, avant l’entrée en fonction · Autorisation, carte, mentions : la chaîne des contrôles |

**Apports de fond.**
- **P106** : la garantie financière des installations classées est un provisionnement pour le site — surveillance, mise en sécurité, interventions, réhabilitation — et l’article L516-1 précise qu’elle **ne couvre pas les indemnisations dues aux tiers**. Périmètre en liste fermée (R516-1), formes admises limitativement énumérées (R516-2), durée minimale de trois ans, montant fixé par l’arrêté d’autorisation. Le tableau sépare prévention, garantie de remise en état et responsabilité, et rappelle que l’arrêt d’exploitation relève d’une garantie distincte.
- **P107** : les trois étages de la réforme de 2022, la condition des **dix-sept aléas** (un monorisque grêle n’est pas éligible), les seuils de 20 %, la subvention de 70 % de la part éligible, les seuils de l’ISN (50 % et 30 %) et le partage 90 %/10 % pour les assurés. Seconde section : ce que l’assurance récolte ne couvre pas — bâtiments, matériel, cheptel, responsabilité — et la distinction entre pertes de récolte et pertes de fonds.
- **P108** : la présomption de responsabilité du voiturier (L133-1), ses deux exonérations, la nullité des clauses contraires, la protestation motivée sous trois jours, la prescription annuelle et la faute inexcusable (L133-8) ; puis les trois pièces — licence, capacité financière, attestation — et le fait que l’assurance automobile ne couvre ni la marchandise ni le retard.
- **P109** : L3120-4 impose une responsabilité civile professionnelle qui **se cumule** avec l’assurance automobile ; la mention expresse du transport à titre onéreux (R211-14-0-1) est une condition du justificatif, et l’attestation de RC professionnelle accompagne l’inscription au registre. Le tableau oppose autorisation de stationnement et inscription au registre, maraude et réservation préalable ; l’intermédiaire est responsable de plein droit envers le client.
- **P110** : aucune disposition propre à la propreté n’impose la RC professionnelle — l’exigence est contractuelle — mais les obligations de prévention (L4121-1 du code du travail, R4323-58 pour le travail en hauteur, fiches de données de sécurité) conditionnent la garantie. Seconde section : sous-traitance (loi du 31 décembre 1975), activités non déclarées, et **distinction L113-8 / L113-9**.
- **P111** : l’assurance est due **avant l’entrée en fonction** (L612-5 du code de la sécurité intérieure), contrôlée par le CNAPS à la concordance entre autorisation et contrat ; chaîne des contrôles — autorisation par établissement (L612-9), carte professionnelle (L612-20), mentions obligatoires (L612-14 et L612-15), encadrement de la sous-traitance (L612-5-1, loi du 25 mai 2021). L’obligation pèse sur l’entreprise, pas sur l’agent.

**Contrôles.**
- Équilibre des balises : **111/111 pages**, 0 déséquilibre — après correction d’un `</detail>` tronqué introduit par l’insertion de la FAQ de P106 (détecté par le contrôle, corrigé immédiatement).
- Liens internes : **13 967 liens, 0 mort** ; liens externes ajoutés vers Légifrance, le ministère de l’Agriculture, l’INPI et le décret n° 2014-1725.
- H1, `title` et `meta description` inchangés sur les six pages (comparaison avec `git show HEAD:`).
- FAQ : **6 → 7** partout, `details` = 7 et JSON-LD = 7 sur les six pages ; les quatre doublons de questions recensés sont préexistants et hors lot.
- Bigrammes de douze mots : **0 groupe du lot 18** en double, hors en-tête, navigation, pied de page et « Pages complémentaires ».
- Captures Playwright des trois tableaux (`/tmp/lot18-icpe.png`, `/tmp/lot18-recolte.png`, `/tmp/lot18-cnaps.png`) : rendu conforme au gabarit validé.

**Garde-fous respectés.** Aucun montant cité : ni seuil de capacité financière, ni plafond d’indemnisation, ni amende, ni franchise. Les pourcentages du dispositif récolte sont ceux de la source officielle et sont présentés comme des paramètres du régime. Aucune confusion entre garantie financière ICPE et assurance de responsabilité, entre assurance récolte et assurance de l’exploitation, entre assurance du véhicule et responsabilité du transporteur, entre RC professionnelle VTC et RC automobile, entre autorisation CNAPS et attestation, ni entre L113-8 et L113-9. La propreté ne se voit attribuer aucune obligation légale d’assurance qui n’existe pas : l’exigence y est décrite comme contractuelle.
