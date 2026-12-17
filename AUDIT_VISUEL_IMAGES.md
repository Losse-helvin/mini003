# RAPPORT D'AUDIT VISUEL — IMAGES ET COHÉRENCE AVEC LES ASSURANCES

**Site :** Comparateur Pro (assurances professionnelles)
**Périmètre :** 111 pages HTML (accueil, rubriques principales, sous-pages, pages de catégories d'assurance, métiers, besoins, conseils, contact, informations, assistance)
**Phase :** AUDIT UNIQUEMENT — aucun fichier HTML, CSS, JS ni aucune image n'a été modifié, supprimé ou créé dans le site.
**Méthode :** recensement exhaustif des pages et des balises `<img>` (531 au total), extraction du contexte section/titre + ALT pour chaque image, observation visuelle réelle des 295 photos et 14 SVG (25 planches-contact annotées page/fichier + lecture des textes SVG), comparaison inter-pages par hachage (MD5, dHash, aHash, pHash), contrôles techniques (fichier existant, ALT, résolution, ratios, attributes), et analyse sémantique image ↔ type d'assurance ↔ cible.

---

## A. BILAN GÉNÉRAL

| Indicateur | Résultat |
|---|---|
| Nombre total de pages analysées | **111 / 111 (100 %)** |
| Nombre total de balises `<img>` | **531** (dont 222 = logo en-tête/pied, 309 = images de contenu) |
| Images de contenu inspectées (instances) | **309** (295 photos JPG + 14 SVG) |
| Fichiers image uniques de contenu utilisés | **308** (+ 1 logo) |
| Fichiers image présents dans `img/` | **328** |
| **Images incohérentes / inadaptées** (sémantique, répétition, ALT) | **10** (0 CRITIQUE, 1 ÉLEVÉ, 4 MOYEN, 5 FAIBLE — voir B) + 1 observation globale (photos 100 % IA) |
| **Doublons exacts** (même fichier, hash identique) | **0** (aucune copie de fichier) |
| **Fichier réutilisé sur plusieurs pages** | **1** (`img/assurances/construction-chantier.jpg` sur 2 pages) |
| **Images similaires / recadrées du même visuel** | **0** (distance minimale observée entre 2 photos : 144/512 bits — aucune paire n'est la même photographie) |
| **Répétition conceptuelle** (même sujet, photos distinctes) | **1** (2 photos « lit d'hôtel fait par le personnel » sur la même page) |
| **Pages sans aucune image** | **0** (minimum 2 images de contenu par page) |
| **Pages à 2 images seulement** | **24** (majoritairement pages légales/formulaires — légitime ; 3 candidates à l'enrichissement, voir D) |
| **Images cassées / ne chargant pas** | **0** (tous les chemins résolus, 0 référence externe) |
| **Images sans attribut ALT / ALT vide** | **0** (mais 6 ALT inexacts, voir B) |
| **Images sous 1000 px de large / floues / pixelisées** | **0** (1264×848 pour 270 images, 1376×768 pour 38 images) |
| **Images déformées** | **0** (`object-fit: cover` partout, ratios sources 3:2 et 16:9 alignés sur le CSS) |
| **Images non utilisées (orphelines)** | **19** (14 photos + 5 infographies SVG riches, voir D) |
| **Images à remplacer** | **4** (1 ÉLEVÉ + 3 MOYEN/FAIBLE) + **5 ALT à corriger** |

---

## B. LISTE DES ANOMALIES

| Page / URL | Section | Image actuelle (chemin) | Problème détecté | Type | Priorité | Correction recommandée |
|---|---|---|---|---|---|---|
| `/assurances/multirisque-pro/` | « Des risques différents dans une même activité » | `img/assurances/construction-chantier.jpg` | **Même fichier que le hero de `/assurances/construction/`** : réutilisation visible d'un visuel « chantier » sur le hub général de la multirisque qui couvre bureaux, commerces, entrepôts, usines. Message visuel faussé (on croit à une assurance construction) | Réutilisation + incohérence sémantique | **ÉLEVÉ** | Remplacer par un visuel « multi-univers » : grande surface de détail montrant la diversité des biens assurables. **Description :** un couple de dirigeants de TPE face à un établi, un comptoir de boutique et un poste de bureau dans un même atelier mixte ; cadrage large légèrement plongeant, lumière naturelle, ambiance sérieuse et rassurante ; format 3:2 (hero) |
| `/assistance/qui-contacter-sinistre/` | Hero « À qui déclarer un sinistre ? » | `img/assistance/orienter-sinistre.jpg` | ALT : « Une **commerçante** documente un incident matériel… » or l'image montre un **homme artisan** (tablier bleu, atelier/outils). ALT et image ne décrivent ni la même personne ni le même lieu | ALT inadapté | **MOYEN** | Corriger l'ALT (sans toucher à l'image) : « Un artisan consulte les éléments de son dossier dans son atelier après un incident. » — ou remplacer par une commerçante documentant un dégât dans sa boutique si l'on veut coller à l'ALT |
| `/` (accueil) | Hero « Votre métier change tout. » | `img/accueil/dirigeants-atelier.jpg` | ALT : « **Deux professionnels échangent autour d'un plan** dans leur atelier » alors que l'image montre **trois personnes qui marchent** et discutent, **aucun plan** visible. ALT inexact sur le visuel le plus exposé du site | ALT inexact | **MOYEN** | Corriger l'ALT : « Trois professionnels traversent leur atelier en discutant de leur activité. » (l'image elle-même est pertinente pour l'accueil) |
| `/assurances/rc-pro/rc-exploitation/` | « Les situations à décrire ne se limitent pas au chantier » | `img/generated/rc-exploitation-client-premises.jpg` | L'image montre une **réception / soirée d'entreprise** (serveur portant un plat couvert, invités avec verres) ; l'ALT annonce « des professionnels échangent dans les locaux d'un client lors d'une **réunion** ». Ni la réunion ni l'intervention/prestation chez un client ne sont lisibles | Incohérence sémantique + ALT | **MOYEN** | Remplacer. **Description :** un prestataire (technicien ou consultant) intervenant auprès de collaborateurs dans les locaux d'une entreprise cliente — plan moyen, bureau ou atelier du client, échanges orientés travail, ambiance professionnelle naturelle ; format 3:2 |
| `/metiers/hotellerie-restauration/hotel/` | Hero « Hôtel » + section « Décrire l'activité » | `img/metiers/hotel-accueil.jpg` **et** `img/generated/hotel-room-turnover.jpg` | **Deux photos quasi identiques** (personnel faisant un lit d'hôtel) sur la même page : le visiteur perçoit un manque d'effort éditorial | Répétition conceptuelle (doublon visuel) | **MOYEN** | Remplacer `hotel-room-turnover.jpg` (section « Décrire l'activité ») par une autre réalité du métier : **réception d'un client au comptoir d'accueil** (check-in), plan moyen, hall d'hôtel lumineux, sourire professionnel — format 3:2. *(14 images inutilisées sont disponibles, dont `img/generated/hotel-guest-checkin-service.jpg` et `hotel-room-arrival-service.jpg` — à observer avant de créer un nouveau visuel)* |
| `/assurances/cyber/` | Hero « Cyberassurance professionnelle » + 2 sections | `img/assurances/cyber-continuite-activite.jpg`, `cyber-backup-small-business.jpg`, `cyber-activite.jpg` | Univers cyber peu marqué : 3 visuels « personnes autour d'une table/écrans » sans indice visuel fort de cybersécurité (alerte, sauvegarde, verrou, serveur). Cohérent mais générique et indifférencié des autres pages de conseils | Image générique | **FAIBLE** | Faire évoluer le hero vers : **deux dirigeants devant un écran affichant une alerte de sauvegarde/réseau**, dans un petit bureau d'entreprise, lumière légèrement plus froide que le reste du site pour marquer l'univers numérique ; cadrage plan moyen sur l'écran et les visages ; format 3:2 |
| `/assurances/sante-prevoyance/prevoyance-collective/` | « Les éléments à décrire » | `img/generated/prevoyance-collective-health-team.jpg` | Équipe en tenue de soins (infirmier/médecin) sur une page de **prévoyance collective des salariés** qui couvre aussi décès, incapacité, perte d'autonomie : le visuel « oriente » la page vers le seul soin | Pertinence faible | **FAIBLE** | Remplacer par : **responsable RH réunissant deux salariés de profils différents (bureau + production)** autour d'un document de protection sociale, environnement d'entreprise ordinaire, ambiance humaine et sérieuse ; format 3:2 |
| `/assistance/suivi-demande/` | Hero « Suivre ma demande » | `img/assistance/retrouver-demande.jpg` | ALT « **Une professionnelle** consulte un message… » mais l'image montre **un homme** au bureau | ALT inadapté | **FAIBLE** | Corriger l'ALT : « Un professionnel consulte un message et retrouve les éléments de sa demande. » |
| `/assurances/activite-professionnelle/` | Hero « Assurances de l'activité professionnelle » | `img/generated/activite-professionnelle-hero.jpg` | ALT « **Une électricienne** vérifie un tableau… » alors que l'homme est en train d'intervenir sur le tableau et la femme tient un classeur (elle observe, elle ne vérifie pas) | ALT inexact | **FAIBLE** | Corriger l'ALT : « Un électricien vérifie un tableau électrique pendant qu'une collègue relève les observations. » |
| `/assurances/index/` | « Distinguer les besoins à examiner » | `img/generated/assurances-business-risk-review.jpg` | ALT « …examine avec **une conseillère**… » alors que le second interlocuteur est **un homme** | ALT inexact | **FAIBLE** | Corriger l'ALT : « Une commerçante examine ses besoins d'assurance avec un conseiller dans sa boutique. » |
| **Global** — toutes pages | Ensemble des 295 photos | Dossier `img/generated/` + visuels des autres dossiers | **100 % des photographies présentent les caractéristiques d'images générées par IA** (rendu très homogène, lumière et matières lissées). Cohérence parfaite du site, mais zéro photo réelle : risque progressif d'impression de « banque d'images » et de crédibilité sur les pages sensibles (RC pro, santé, décennale) | Crédibilité / qualité photographique | **MOYEN** | Stratégie progressive : introduire des photos réelles (ou banques premium sans clichés) sur l'accueil et 5-7 pages clés, en conservant la palette chaude existante pour la cohérence ; voir section F |

**Aucune image jugée CRITIQUE** : aucune voiture sur une page santé, aucun visuel médicalement incohérent, aucune famille sur une page entreprise, aucun visuel tronqué ou illisible n'a été trouvé. La pertinence sémantique globale est bonne.

---

## C. LISTE DES DOUBLONS

### C.1 Doublons exacts de fichiers
**Aucun.** Tous les fichiers de `img/` sont uniques (MD5 distincts).

### C.2 Fichier réutilisé sur plusieurs pages (1)
| Fichier | Pages concernées | Usage | Verdict |
|---|---|---|---|
| `img/assurances/construction-chantier.jpg` | 1) `/assurances/construction/` (hero)  2) `/assurances/multirisque-pro/` (section « Des risques différents… ») | Hero de la rubrique construction + illustration de la hub multirisque | **À remplacer sur la page multirisque** (priorité ÉLEVÉ) — l'usage en hero construction est légitime |

### C.3 Images similaires / recadrages du même visuel
**Aucune.** Les comparaisons dHash + aHash + pHash sur les 295 photos ne remontent aucune paire sous le seuil de similarité (la paire la plus proche est à 144/512 bits, soit deux photos distinctes). Il n'y a ni recadrage, ni redimensionnement, ni variante d'une même photographie.

### C.4 Répétition conceptuelle (même sujet, photos distinctes) (1)
| Sujet répété | Page | Images | Recommandation |
|---|---|---|---|
| Personnel préparant un lit d'hôtel | `/metiers/hotellerie-restauration/hotel/` | `hotel-accueil.jpg` (hero) + `hotel-room-turnover.jpg` (section) | Diversifier la 2ᵉ image (accueil client, petit-déjeuner, ouverture de chambre vue couloir) |

### C.5 Répétition de motifs (non bloquante)
Le motif « 2 personnes autour d'une table avec des documents » est très fréquent (c'est le style éditorial du site). Il reste différencié par les décors (atelier, boutique, cabinet, usine, cuisine…) : **aucune action requise**, mais les remplacements à venir doivent varier les mises en scène (voir F).

---

## D. LISTE DES PAGES À COMPLÉTER

### D.1 Pages / sections sans image (à évaluer)
| Page / URL | Section sans image | Jugement | Recommandation |
|---|---|---|---|
| `/` (accueil) | « Une demande utile commence par votre activité réelle » (`home-orientation`) | Section éditoriale longue sur la page la plus exposée du site ; l'accueil ne compte que 2 visuels | **Enrichir (FAIBLE)** : ajouter 1 photo « activité réelle » — artisan et conseillère en atelier, plan large, 3:2 |
| `/` (accueil) | « Un service de mise en relation, pas un assureur » (`home-service-note`) | Bloc note court, assumé | Aucune action (texte suffit) |
| `/metiers/` | « Parcourir les secteurs d'activité » | Annuaire de liens (nav), pas un contenu illustré | Aucune action — optionnel : tuile photo sur les 4-5 secteurs phares |
| `/metiers/commerces/` | 6 sections sans image sur 8 (page longue) | Déséquilibre visuel sur une page de conversion | **Enrichir (FAIBLE)** : 1 photo « commerce de proximité vu du comptoir » en milieu de page |
| `/contact/devis/`, `/contact/rappel/`, `/contact/diagnostic-assurances/`, `/informations/*` (8 pages), `/assistance/*` (4 pages) | Pages à 2 images | Légitime : pages formulaires et pages légales | Aucune action |

### D.2 Images orphelines (présentes dans `img/`, jamais affichées) — 19
| Type | Fichiers | Recommandation |
|---|---|---|
| Photos inutilisées (14) | `generated/dommages-ouvrage-project-readiness.jpg`, `dommages-ouvrage-project-survey.jpg`, `hotel-guest-checkin-service.jpg`, `hotel-room-arrival-service.jpg`, `local-retail-customer-service.jpg`, `local-retail-opening-checklist.jpg`, `materials-event-equipment-inventory.jpg`, `materiel-stage-equipment-indoors.jpg`, `multirisque-business-inventory.jpg`, `multirisque-florist-workplace.jpg`, `pno-building-tenant-fixtures.jpg`, `pno-commercial-premises-inspection.jpg`, `rc-exploitation-client-repair.jpg`, `rc-exploitation-maintenance-visit.jpg` | **À réutiliser avant toute création** : plusieurs correspondent exactement aux remplacements prévus (ex. `hotel-guest-checkin-service.jpg` pour le doublon hôtel, `rc-exploitation-client-repair.jpg` / `rc-exploitation-maintenance-visit.jpg` pour la RC exploitation, `multirisque-florist-workplace.jpg` pour le hub multirisque) |
| Infographies riches (5) | `img/illustrations/qui-contacter.svg`, `role-du-service.svg`, `points-donnees.svg`, `mentions-a-verifier.svg`, `accessibilite-reperes.svg` | Ces 5 SVG contiennent de vrais textes éditoriaux (« À qui adresser votre question ? », « Rôle de Comparateur Pro »…) et sont **plus informatifs que les SVG génériques actuellement utilisés** (`<title>` générique « Illustration éditoriale »). Intégration optionnelle sur `/assistance/`, `/informations/fonctionnement/`, `/informations/confidentialite/`, `/informations/mentions-legales/`, `/informations/accessibilite/` (FAIBLE) |

---

## E. PLAN DE CORRECTION (classé par priorité)

### Priorité 1 — ÉLEVÉ (1 intervention)
1. **`/assurances/multirisque-pro/`** : remplacer `img/assurances/construction-chantier.jpg` par un visuel multi-univers (description en B, ligne 1). Alternative immédiate : réutiliser `img/generated/multirisque-florist-workplace.jpg` ou `multirisque-business-inventory.jpg` (orphelines) si le cadrage convient.

### Priorité 2 — MOYEN (5 interventions)
2. **`/assurances/rc-pro/rc-exploitation/`** : remplacer `rc-exploitation-client-premises.jpg` (scène de réception) — alternatives orphelines : `rc-exploitation-client-repair.jpg`, `rc-exploitation-maintenance-visit.jpg`.
3. **`/metiers/hotellerie-restauration/hotel/`** : remplacer `hotel-room-turnover.jpg` — alternative orpheline : `hotel-guest-checkin-service.jpg` (check-in) ou `hotel-room-arrival-service.jpg`.
4. **`/assistance/qui-contacter-sinistre/`** : corriger l'ALT de `orienter-sinistre.jpg` (ou remplacer l'image).
5. **`/` accueil** : corriger l'ALT du hero `dirigeants-atelier.jpg`.
6. **Global** : engager la stratégie photo réelle (voir F, section « stratégie transverse ») sur accueil + 5 pages clés.

### Priorité 3 — FAIBLE (optimisations)
7. Corriger 4 ALT inexacts : `retrouver-demande.jpg`, `activite-professionnelle-hero.jpg`, `assurances-business-risk-review.jpg`.
8. `/assurances/cyber/` : renforcer l'univers visuel cyber du hero.
9. `/assurances/sante-prevoyance/prevoyance-collective/` : remplacer l'équipe de soins par un visuel « salariés ».
10. Enrichir 2 sections : accueil `home-orientation`, `/metiers/commerces/` (voir D.1).
11. Intégrer (optionnel) les 5 infographies `img/illustrations/*.svg` inutilisées et purger ou réaffecter les 14 photos orphelines.
12. Recadrage : 184 images natives 3:2 sont affichées en conteneur 16:9 (`object-fit: cover`) — sans déformation, mais un contrôle mobile des cadrages (visages non coupés) est recommandé lors des remplacements.

---

## F. BIBLIOTHÈQUE VISUELLE RECOMMANDÉE

**Règles transverses :** photographies naturelles (lumière du jour, pas de studio), personnes réelles et diversifiées, environnements de travail authentiques, palette chaude et mate en cohérence avec le site, aucun texte lisible dans l'image, cadrages variés (plan large pour les hubs, plan moyen pour les sections, détails pour les garanties), format source 3:2 pour les hero/page-visual et 16:9 pour les sections riches.

| Catégorie d'assurance | Sujet principal | Profil des personnes | Environnement | Ambiance | Cadrage / format |
|---|---|---|---|---|---|
| **Santé / mutuelle indépendants** | Un praticien remet un document de remboursement à un travailleur indépendant | Médecin généraliste + artisan/commerçant | Cabinet de consultation lumineux, sans sigle | Rassurante, discrète | Plan moyen, 3:2 |
| **Prévoyance collective** | Réunion courte d'équipe avant une prise de poste | Responsable RH + employés bureau et production | Salle de pause ou atelier | Humaine, solide | Plan large, 3:2 |
| **Prévoyance dirigeant** | Dirigeant en discussion tête-à-tête avec un conseiller, statuts et dates en fond | Dirigeant 45-55 ans, conseiller | Bureau de dirigeant avec vue, documents neutres | Sérieuse, confidentielle | Plan rapproché, 3:2 |
| **Automobile / flotte** | Contrôle matinal d'un utilitaire avant tournée | Chauffeur-livreur + responsable de parc | Dépôt en petit matin | Active, rigoureuse | Plan large, 3:2 |
| **RC Pro** | Intervenant montrant une réalisation à un client satisfait | Prestataire et client de tailles/origines différentes | Chez le client (commerce, bureau, atelier) | Fiable, relationnelle | Plan moyen, 3:2 |
| **RC médicale** | Infirmière et médecin vérifiant un protocole de soin | Professions de santé | Salle de soins | Precise, calme | Plan moyen, 16:9 |
| **Décennale** | Maçon et conductrice de travaux contrôlant un ouvrage fini | Artisan + maître d'œuvre | Chantier de rénovation en fin de travaux | Exigeante, lumineuse | Plan large, 3:2 |
| **Multirisque professionnelle** | Vue d'un même local mêlant comptoir, atelier et bureaux avec occupants | Équipe de TPE | Commerce-atelier mixte | Vivante, diversifiée | Plongée douce, 3:2 |
| **Habitation / locaux** | Visite d'un local vide avec bailleur et preneur | Deux générations de professionnels | Local commercial à reprendre | Projeteuse | Plan large, 3:2 |
| **Emprunteur / patrimoine** | Couple de futurs acquéreurs recevant les clés d'un logement avec un conseiller | Couple 35-45 ans + conseiller | Entrée d'immeuble ancien | Positive, sécurisante | Plan moyen, 3:2 |
| **Cyber** | Dirigeant et technicien face à un écran affichant une alerte de sauvegarde | Petits dirigeants | Petit bureau d'entreprise | Tension maîtrisée, technicité | Plan rapproché écran/visages, 3:2 |
| **Épargne / retraite** | Dirigeante répartissant des documents personnels et professionnels | Indépendante 40-50 ans | Atelier/bureau personnel | Équilibrée | Plan moyen, 3:2 |
| **Protection juridique** | Discussion tendue mais civile autour d'un contrat entre deux parties | Commerçant + conseiller juridique | Réserve ou bureau neutre | Contemplative du conflit résolu | Plan rapproché, 16:9 |
| **Entreprise (TPE/PME/ETI)** | Équipe dirigeante en revue de risques devant un plan de site | Comité de direction diversifié | Salle de réunion ou hall d'usine | Structurée | Plan large, 16:9 |

**Stratégie transverse « photo réelle » (priorité MOYEN) :** shooter ou acquérir 6 à 8 photographies réelles (accueil, RC pro, décennale, santé, flotte, multirisque) en gardant la lumière naturelle et les décors de métiers du site ; les intégrer d'abord sur `/`, `/assurances/rc-pro/`, `/assurances/construction/decennale/`, `/assurances/sante-prevoyance/`, `/assurances/vehicules-pro/`, `/assurances/multirisque-pro/`.

---

## COUVERTURE ET TRACES DE L'AUDIT

- **111 pages** inventoriées puis analysées une par une (menus, sous-pages, liens internes, pages légales, pages de métiers, pages d'assurance et leurs sous-pages).
- **309 images de contenu** observées visuellement (planche par planche, libellée page + fichier), jamais jugées sur le seul nom de fichier.
- **14 SVG** analysés via leur contenu textuel (`<title>`, `<desc>`, blocs de texte).
- Contrôles croisés : existence fichier, ALT, réutilisation inter-pages, hachages d'image, résolutions, ratios vs CSS, attributs `width`/`height`, `loading`, références externes.
- **Constat final :** le site est visuellement homogène, cohérent et technique-prop ; les anomalies se limitent à **1 réutilisation problématique, 1 répétition conceptuelle, 1 visuel ambigu, 6 ALT inexacts, 19 assets orphelins et l'absence totale de photographies réelles**.

**⚠️ Conformément à la consigne : aucune correction n'a été appliquée. J'attends ta validation explicite pour commencer les remplacements / corrections (plan section E).**
