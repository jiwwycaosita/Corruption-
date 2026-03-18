# Techniques avancées d’investigation (OSINT)

> Cadre impératif : n’utiliser que des sources publiques ou obtenues légalement, respecter les lois applicables (vie privée, diffamation, protection des données, droit d’auteur) et documenter chaque étape de validation.

## 1) Recherche inversée (Reverse Engineering)

Objectif : partir d’un résultat final visible (nomination, contrat, acquisition, subvention) et remonter la chaîne des événements.

- **Final Outcome Backward Mapping** : partir de la position finale potentiellement lucrative et remonter les étapes préalables.
- **Technique des prérequis cachés** : lister toutes les conditions légales, administratives, financières et opérationnelles nécessaires.
- **Template de questionnement systématique (à appliquer à chaque hypothèse)** :
  - *Quand* le changement est-il apparu ?
  - *Où* (juridiction, organisme, canal) ?
  - *Par qui* (personnes, signataires, intermédiaires) ?
  - *Via quelle entité* (filiale, conseil, lobby, cabinet) ?
  - *Avec quel bénéfice direct/indirect* observable ?

## 2) Métadonnées et traces numériques

Objectif : extraire les traces techniques vérifiables avant toute inférence.

- Extraction de métadonnées sur PDF/images/documents bureautiques : auteur, machine, dates de création/modification, logiciel.
- Wayback Machine : comparer versions **avant/après** pour repérer suppressions, réécritures, changements de périmètre.
- Vérifier la cohérence date/lieu/source (horodatage, fuseaux, publication secondaire).
- Reconnaissance de visages et d’événements : n’utiliser que des images publiques et dans un cadre légal strict ; traiter cela comme un **indice** à corroborer, jamais comme preuve autonome.
- Outil recommandé : `exiftool` pour l’analyse forensique de fichiers.

## 3) Bases de données publiques souvent négligées

Objectif : élargir au-delà des moteurs de recherche généralistes.

- Registres corporatifs : OpenCorporates, Companies House, EDGAR SEC.
- Registres de lobbyistes : Canada, USA, UE (qui a rencontré qui, quand, et sur quel sujet).
- Bases académiques : Google Scholar pour cartographier influences intellectuelles et collaborations.
- **Citation Network Analysis** : relier personnes, institutions, publications, thèmes et financeurs.

## 4) Analyse linguistique avancée

Objectif : détecter des signatures de langage et des transferts de narration.

- Stylométrie : variations de style pouvant signaler assistance rédactionnelle ou ghostwriting.
- Détection de jargon corporatif infiltré : repérer les expressions d’entreprise reprises mot à mot dans des communications publiques.
- **Proprietary Language Detection** : suivre l’émergence d’un lexique spécifique d’acteur dans des textes institutionnels.
- Timeline des termes suspects : première apparition, fréquence, contexte, cooccurrences.

## 5) Réseaux sociaux et signaux faibles

Objectif : exploiter des indices publics sans surinterprétation.

- **LinkedIn Deep Analysis** :
  - *Early connections* (liens antérieurs très anciens par rapport à une nomination).
  - *Cluster analysis* (forte densité de connexions liées à une même organisation).
  - *Endorsements timeline* (pics d’interactions avant annonce officielle).
- **X/Twitter Analysis** :
  - Retweets systématiques entre comptes donnés.
  - Réponses très rapides et répétées (< 10 minutes).
  - Hashtags coordonnés et timings simultanés.
- Règle : recouper tous signaux faibles avec preuves documentaires indépendantes et dater chaque observation.

## 6) Google dorking (requêtes avancées)

Objectif : améliorer la précision de la recherche documentaire publique.

- 9 opérateurs critiques : `site:`, `filetype:`, `inurl:`, `intitle:`, `"..."`, `OR`, `-`, `AROUND(n)`, `*`.
- Cas d’usage :
  - Trouver des CV publics ou bios archivées.
  - Trouver des présentations publiées involontairement.
  - Trouver des adresses e-mail exposées sur des documents publics.
  - Trouver des rôles de board/advisory mentionnés sur des sous-domaines.
- Exemples prêts à l’emploi :
  - `site:company.tld filetype:pdf "annual report"`
  - `site:linkedin.com/in "advisory board" "Nom Société"`
  - `site:gov.tld "disclosure" "Nom Personne"`
  - `site:slideshare.net "Nom Personne" (strategy OR roadmap) filetype:ppt`
  - `site:*.tld inurl:team ("board" OR "advisor") "Nom"`

## 7) Flux financiers (Follow the Money)

Objectif : identifier les avantages tangibles et leur temporalité.

- Cartographier : honoraires de conférence, rôles de conseil, participations, structures intermédiaires, contrats et subventions.
- **Speaking fees** : identifier les disclosures et red flags (ex. honoraires > 100k $).
- **Pension Fund Trace** : suivre les expositions via fonds de pension/gestionnaires/véhicules apparentés.
- Vérifier les séquences temporelles : avant/après décision publique, embauche, attribution.
- Sources prioritaires : Financial Disclosure Reports, CIEC Canada, UK Register, rapports financiers et dépôts réglementaires.

## 8) Triangulation et cross-validation

Objectif : réduire les faux positifs et renforcer la robustesse des conclusions.

- Règle des **trois sources indépendantes** avant conclusion forte.
- Exploitation des contradictions : les traiter comme pistes d’enquête, pas comme preuve finale.
- Protocole de validation en 5 étapes :
  1. Collecte brute
  2. Qualification de fiabilité des sources
  3. Recoupement inter-sources
  4. Test de cohérence temporelle
  5. Conclusion provisoire (niveau de confiance explicite)

## 9) Interview, demandes d’accès et elicitation

Objectif : obtenir des faits vérifiables et traçables dans un cadre légal.

- Requêtes ATIP/FOIA stratégiques : **8 types à haute valeur**
  1. Agendas et calendriers complets
  2. E-mails avec entreprises cibles
  3. Listes de voyages officiels
  4. Notes de réunion et comptes rendus
  5. Contrats, avenants et annexes
  6. Journaux de décision / pistes d’audit
  7. Documents d’évaluation interne
  8. Registres d’accès et listes de diffusion
- Structurer les entretiens avec une grille factuelle (fait allégué, source, date, élément corroborant).
- Recrutement de sources internes : identifier les employés mécontents via signaux publics et les orienter vers des canaux légaux.
- Protection des whistleblowers : minimiser l’exposition des données sensibles et respecter les mécanismes de signalement applicables.

## 10) Checklist ultime (50 points)

Répartir la vérification en 10 catégories de 5 points chacune :

1. Données personnelles (sources publiques uniquement)
2. Réseaux professionnels
3. Flux financiers
4. Documents et métadonnées
5. Bases de données publiques
6. Médias et communications
7. Événements et géolocalisation
8. Analyse temporelle
9. Validation et triangulation
10. Techniques avancées

## Sources documentaires à prioriser

- Comptes annuels et annexes (IFRS/US GAAP)
- Dépôts de brevets
- Communiqués investisseurs
- Recrutements publics et offres d’emploi
- Structures de filiales, coentreprises et partenariats

## Exemple d’API publique (jeton d’exemple)

- OpenCorporates :
  - `https://api.opencorporates.com/companies/gb/00102498?api_token=ab123cd45`

## Méthode ciblée : repérer des entreprises potentiellement avantagées par des mesures publiques (Canada)

Objectif : produire une analyse factuelle basée sur des sources ouvertes pour détecter des **alignements potentiels** entre textes publics, interactions déclarées et avantages observables, sans conclure à une intention cachée.

### A) Collecte des textes officiels

- Recenser : lois, règlements, subventions, crédits d’impôt, programmes de financement, politiques sectorielles, accords, communiqués ministériels.
- Construire une frise : annonce → dépôt → amendements → adoption → entrée en vigueur → premières applications.
- Extraire critères d’éligibilité et bénéficiaires explicitement visés.

### B) Interactions privées-publiques déclarées

- Exploiter le Registre fédéral des lobbyistes et les registres provinciaux équivalents.
- Croiser communications mensuelles (thème, entité, période) avec la frise des textes.
- Mesurer l’intensité (volume) et la proximité temporelle (avant/après annonces clés).

### C) Bénéficiaires effectifs et avantages tangibles

- Identifier les entités ayant reçu des effets concrets : contrats, subventions, exonérations, accès préférentiel.
- Comparer avec entités similaires non bénéficiaires (secteur, taille, localisation).
- Documenter les flux associés : cofinancements, partenariats, M&A, mouvements d’actifs.

### D) Conflits d’intérêts, éthique, conformité

- Vérifier la cohérence avec cadres applicables (transparence, conflits d’intérêts, déclaration).
- Isoler écarts factuels : critères atypiques, concentration élevée, temporalité resserrée.
- Conclure prudemment : niveau de vigilance (*faible/moyen/élevé*) et limites de l’analyse, jamais de verdict juridique sans preuve suffisante.

### E) Matrice de recoupement recommandée

Créer une table par mesure/texte avec colonnes :

- `Texte/mesure`
- `Dates clés`
- `Bénéficiaires visés (théoriques)`
- `Interactions déclarées (lobbying)`
- `Bénéficiaires effectifs`
- `Flux financiers / contrats`
- `Règles applicables`
- `Niveau de vigilance`
- `Sources et preuves`

## Indicateurs pratiques à calculer

- **Concentration lobbying** : part des communications portée par les 3 à 5 entités dominantes.
- **Proximité temporelle** : délai entre communication déclarée et évolution normative.
- **Concentration des avantages** : part des montants/contrats attribuée à un petit nombre d’acteurs.
- **Spécificité des critères** : degré d’exclusion implicite du reste du secteur.
- **Écart promesse/réalité** : mesure annoncée large mais distribution observée très concentrée.

## Checklist opérationnelle (50 points) — version détaillée

Attribuer 5 vérifications minimum par catégorie.

### 1) Données personnelles et identifiants d’entités

- Vérifier orthographe des noms, alias, translittérations.
- Identifier numéros d’enregistrement d’entités.
- Isoler homonymes et faux positifs.
- Confirmer juridictions pertinentes.
- Noter source primaire pour chaque identifiant.

### 2) Réseaux professionnels et gouvernance

- Lister rôles actuels/passés (board, advisory, exécutif).
- Cartographier co-mandats et chevauchements.
- Détecter transitions rapides public/privé.
- Vérifier dates exactes de nomination/départ.
- Valider via au moins deux sources.

### 3) Flux financiers et divulgations

- Relever contrats, montants, dates, donneurs d’ordre.
- Identifier honoraires et prestations externes.
- Contrôler participations directes/indirectes.
- Mesurer concentration des montants.
- Associer chaque flux à une source officielle.

### 4) Documents, versions et métadonnées

- Conserver hash/empreinte des versions critiques.
- Comparer PDF et pages web archivées.
- Relever auteurs et outils de production documentaire.
- Contrôler cohérence des horodatages.
- Journaliser toutes modifications constatées.

### 5) Registres publics et corporatifs

- Rechercher société mère, filiales, bénéficiaires effectifs.
- Vérifier historiques de dirigeants.
- Identifier dissolutions/renommages/fusions.
- Documenter adresses et juridictions d’immatriculation.
- Capturer extraits de registres pertinents.

### 6) Médias, communiqués et langage public

- Établir timeline médiatique par acteur.
- Repérer narratifs répétés et éléments de langage.
- Comparer annonces et exécution réelle.
- Distinguer source primaire vs reprise média.
- Archiver citations avec date/source.

### 7) Événements, lieux et temporalité

- Vérifier présence à événements publics documentés.
- Croiser photos, agendas publics et communiqués.
- Contrôler compatibilité géographique/horaires.
- Isoler événements charnières avant décisions.
- Marquer niveau de confiance par événement.

### 8) Séquençage chronologique des décisions

- Ordonner faits sur une frise unique.
- Repérer causalités plausibles vs corrélations.
- Identifier ruptures et accélérations atypiques.
- Tester scénarios alternatifs explicatifs.
- Documenter hypothèses rejetées.

### 9) Triangulation des sources indépendantes

- Exiger trois sources indépendantes pour allégation sensible.
- Vérifier indépendance réelle (pas même origine secondaire).
- Noter contradictions et pistes de résolution.
- Réévaluer niveau de confiance après recoupement.
- Séparer faits établis, probables et spéculatifs.

### 10) Techniques avancées et contrôle qualité

- Relecture par pair ou revue méthodologique.
- Vérification de conformité légale/éthique.
- Audit des biais (confirmation, sélection, récence).
- Vérification de reproductibilité (sources + étapes).
- Rédaction d’une synthèse prudente et falsifiable.
