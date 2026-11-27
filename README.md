# Entrepôt de données de santé : les 5 V du Big Data

**[▶ Essayer l'outil en ligne](https://valentin-auger-laboratoire.github.io/portfolio/outils/entrepot-sante/)** · [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/) · [English below](#english)

![Aperçu de l'outil](images/apercu.jpg)

Projet personnel (novembre 2026), réalisé après mon cours de Data Mining, entrepôts de données, visualisation, Big Data et NoSQL pour les systèmes de santé (EPISEN).

Un groupement de trois hôpitaux fictifs veut analyser ses séjours. Chaque site envoie ses données dans son propre format, avec ses erreurs, pendant que les moniteurs des chambres produisent un flux continu. L'outil suit tout le chemin, des messages bruts jusqu'aux indicateurs et à la fouille de données, en illustrant les **5 V** :

| V | Onglet | Ce qu'on y voit |
|---|---|---|
| **Vélocité** | 1 | Flux des moniteurs (fréquence cardiaque, SpO₂) : file d'attente, débit entrant / traité, retard, fenêtre glissante de 10 s par lit, alertes de désaturation. Si la capacité est inférieure au débit, la file grossit sans fin. Volume produit par jour et par an. |
| **Variété** | 2 | Le même séjour en **HL7 v2.5** (site A), **FHIR R4** en JSON (site B) et **CSV** avec dates jj/mm/aaaa, virgules décimales et unités en **mg/dL** (site C), puis le modèle commun après lecture. |
| **Véracité** | 3 | Erreurs injectées à l'envoi (doublons, libellés mal écrits, mmol/L dans la colonne mg/dL, valeurs impossibles, dates inversées, sexe manquant), règles de qualité, taux de détection, score par site et effet sur les indicateurs avant et après nettoyage. |
| **Valeur** | 4 | Entrepôt en étoile (fait_sejour + dimensions temps, service, diagnostic, patient + table pont), pseudonymisation de l'identifiant, cube OLAP avec agrégation et détail (roll-up / drill-down) et découpage (slice / dice), et la requête SQL `GROUP BY ROLLUP` équivalente. |
| **Volume** | 5 | Un patient vu comme un **document NoSQL** ou comme des lignes dans 5 tables SQL ; **MapReduce** réparti sur 1 à 12 nœuds (map, combiner, shuffle par hachage, reduce), avec le nombre de paires échangées. |
| Cours | 6 | **Lac, Parquet, Spark** : structuré / semi-structuré / non structuré, métadonnées, zones du lac (brut, calculé, métier), ETL ou ELT, traitement par lots ou temps réel, **CSV contre stockage en colonnes** façon Parquet (dictionnaire, groupes de lignes avec min/max, partitions), **scale up / scale out** (partitions, loi d'Amdahl, déséquilibre, panne d'un nœud), **évaluation paresseuse** façon Spark (plan naïf / optimisé) et **transactions ACID** avec time travel. |
| Fouille | 7 | **k-means++** sur les profils patients (coude de l'inertie, silhouette, projection sur l'**ACP**) et **règles d'association** (Apriori : support, confiance, lift). |

### Exemples de résultats (données par défaut)

- **Véracité** : sans nettoyage, la glycémie moyenne des diabétiques ressort à **33,9 mmol/L**, à cause des mg/dL non convertis et des valeurs en mmol/L glissées dans la colonne mg/dL. Après nettoyage, elle ressort à **9,06 mmol/L**, comme la vraie valeur. Doublons, dates inversées, libellés et sexe manquant : 100 % retrouvés, sans fausse alerte.
- **Volume** : avec un combiner local, le MapReduce échange **204 paires** au lieu de **4 476**, pour exactement le même résultat que le comptage direct.
- **Fouille** : Apriori retrouve les liens du générateur (apixaban → fibrillation atriale, confiance 100 % ; salbutamol → BPCO, confiance 100 % ; diabète de type 2 → metformine, confiance ≈ 75 %).

## Fichiers

| Fichier | Rôle |
|---|---|
| `entrepot.js` | Moteur, sans dépendance : générateur de données fictives, écriture et lecture des trois formats, règles de qualité, entrepôt, cube OLAP, NoSQL, MapReduce, k-means, silhouette, ACP, Apriori, flux temps réel |
| `app.js`, `index.html` | Interface (7 onglets, français et anglais) |
| `commun.js`, `commun.css` | Graphiques et thème partagés avec les autres outils du portfolio |
| `stockage.js` | Onglet 6 : formats en colonnes, partitions, ordonnancement des tâches, mini DataFrame paresseux, table transactionnelle |
| `tests/test.js` | 117 vérifications : `node tests/test.js` |

## Ce qui est vérifié (`tests/test.js`)

- Les trois formats sont relus **sans aucune perte** sur les 2 470 séjours.
- Aucune fausse alerte sur des données propres.
- Chaque type d'erreur injectée est retrouvé (100 % pour les doublons, libellés, dates et sexe manquant ; > 97 % pour les unités ; > 90 % pour les valeurs impossibles).
- Après nettoyage, durées et services sont identiques à la vérité.
- Cube : somme des cellules = total, mois agrégés = année, slice et dice exacts.
- Aucun identifiant en clair dans l'entrepôt, et réhospitalisations à 30 jours recalculées exactes.
- MapReduce donne le comptage direct, avec ou sans combiner, quel que soit le nombre de nœuds.
- Apriori : supports et confiances identiques au comptage exhaustif, toutes les paires fréquentes trouvées.
- k-means retrouve des groupes nets, et l'ACP capte > 99 % de la variance sur des données alignées.
- Colonnes et partitions : même résultat que le CSV en lisant 0,2 % des octets ; plan Spark optimisé = plan naïf ; transaction interrompue sans effet, règle métier violée refusée, version ancienne lisible (time travel).
- Flux : toutes les désaturations sont alertées en moins de 15 s quand la capacité suffit, et la file grossit quand elle ne suffit pas.

## Limites

- **Données entièrement fictives**, générées dans le navigateur ; rien n'est envoyé.
- **Formats simplifiés** : seuls les segments et ressources utiles sont produits (PID, PV1, DG1, RXE, OBX ; Patient, Encounter, Condition, MedicationRequest, Observation).
- **Identité** : on suppose un identifiant national commun aux trois sites. En réalité, rapprocher les identités entre établissements est un problème à part entière.
- **Pseudonymisation** : hachage salé de démonstration. En production, il faut un HMAC-SHA-256 avec une clé gardée hors de l'entrepôt.
- **Simulation** : la répartition MapReduce et le flux tournent dans une seule page, pour montrer le principe, pas pour mesurer des performances.
- **Usage** : outil pédagogique, pas un entrepôt de données de santé certifié (HDS).

---

<a id="english"></a>
## English

**[▶ Try the tool online](https://valentin-auger-laboratoire.github.io/portfolio/outils/entrepot-sante/)**

Personal project (November 2026), built after my Data Mining, Data Warehouse, Visualisation, Big Data and NoSQL for healthcare course (EPISEN).

Three fictitious hospitals send their stays in HL7 v2.5, FHIR R4 (JSON) and CSV (mg/dL, dd/mm/yyyy, decimal commas), while bedside monitors produce a continuous stream. The tool illustrates the **5 Vs**:

- **Velocity**: queue, sliding windows, desaturation alerts, lag when capacity is too low.
- **Variety**: parsing of the three formats into a common model.
- **Veracity**: injected errors, quality rules, detection rates, indicators before and after cleaning; the mean glucose of diabetics goes from 33.9 to 9.06 mmol/L, the true value.
- **Value**: pseudonymised star schema, OLAP cube (roll-up, drill-down, slice, dice) with the equivalent SQL query.
- **Volume**: a NoSQL document versus SQL rows, and a distributed MapReduce with combiner (204 pairs shuffled instead of 4,476).

A tab also covers the course notions: data lake zones, ETL vs ELT, CSV vs Parquet-like columnar storage with partitions, scale up vs out, Spark-like lazy evaluation and ACID transactions with time travel. Then k-means++, silhouette, PCA and Apriori association rules. Dependency-free JavaScript, 117 tests (`node tests/test.js`). Fictitious data only; educational tool, not a certified health data warehouse.
