# DOSSIER DE FINANCEMENT — recherche ouverte sur la longévité

**Version 1 — 5 décembre 2026.** Ce dossier sert à demander : des dons, du calcul offert,
du matériel, ou un partenariat. Tout ce qui y est affirmé a été mesuré sur la machine et
est vérifiable en ligne.

---

## 1. En une phrase

Un programme indépendant qui **vérifie publiquement les promesses de longévité** et
**teste les outils d'IA sur des données ouvertes**, avec un budget transparent et des
résultats publiés — y compris les échecs.

## 2. Ce qui est déjà fait (vérifiable)

| Livrable | Où le vérifier |
|---|---|
| Analyse des 6 demandes internationales de Seragon Biosciences : **toutes sur la fabrication NMN/NR, aucune sur la molécule vedette SRN-820** | `SRN901-DOSSIER/DOSSIER-SRN-901.md`, `osint/brevets-seragon.json` |
| Recalcul complet de l'étude SRN-901 à partir du texte intégral (73 786 caractères) : **+33,02 % de durée restante mais +10,72 % en durée totale** ; NR seule −3,88 % (ns) ; rapamycine +6,72 % (n=20) | `SRN901-DOSSIER/OSINT-RECALCUL-2026-12-02.md`, `osint/article-fulltext.txt` |
| Traduction en doses humaines : **2,83 g/j**, soit des doses de compléments standard ; coût matières ≈ 67 €/mois contre ≈ 385 €/mois pour le produit importé | même dossier, §2–3 |
| 8 fiches de preuves par gène (expériences comptées, hallmarks, associations, DOI) | `https://cryptofuturetech.org/genetics/` |
| 3 serveurs MCP open source (Cell2Sentence, OpenGenes, Atomica) | `longevity-genie/` |
| Veille brevets/presse automatisée (Europe PMC, ClinicalTrials, EPO OPS prêt) | `veille_srn/` |

## 3. Ce qui manque, et ce que ça coûte

| Besoin | Montant estimé | Ce que ça débloque |
|---|---|---|
| Heures GPU (A100 80 Go, ≈ 2,95 €/h) | **5–50 €** | Tester le modèle de prédiction d'âge (contrôle de validité ≈ 46,0) sur des phrases cellulaires réelles |
| Campagne complète (pont knockout × hallmarks) | **≈ 40 €** | Classement des hallmarks par impact de perturbation, avec contrôles aléatoires |
| Machine locale (Mac Studio 128 Go) | **≈ 4 300 €** | Modèle 27B en précision native, sans cloud : reproductibilité totale |
| Alternative GPU (station 2 × RTX 4090) | **≈ 3 500 €** | Modèle quantifié 4 bits, coût d'usage nul |
| Sauvegarde/archivage | **≈ 250 €** | Conservation hors site des données et résultats |
| Protocole cellulaire (option) | **2 000 – 4 000 €** | Sénescence, autophagie, Δâge prédit — avec un laboratoire partenaire |

## 4. Calendrier réaliste

1. **Semaine 1** — test de l'endpoint sur GPU loué (5 €) : `predict_age` de référence, contrôle ≈ 46,0.
2. **Semaines 2–3** — pont knockout × hallmarks : 247 gènes documentés, contrôles aléatoires et ménagers, publication en open source.
3. **Mois 2** — rédaction du rapport public « ce que les données disent vraiment des cocktails de longévité » (SRN-901 comme cas d'école).
4. **Ensuite** — protocole cellulaire, si un laboratoire partenaire ou les fonds le permettent.

## 5. Budget et transparence

- Budget et dépenses publiés sur `/financement/` (page publique).
- Aucun salaire. Aucun dividende. Aucune publicité.
- Sorties ouvertes : données licence libre, code MIT.
- Reçus conservés et disponibles sur demande.

## 6. Ce que le programme ne fait pas

- Aucune promesse de guérison ou de longévité.
- Aucun conseil médical ni prédiction individuelle.
- Aucune vente de compléments.
- Aucun investissement, aucun token, aucun rendement.

## 7. Contact

**Crypto Future Tech** — Edmond Mickael, Genève, raison individuelle CH-660.6.918.025-9
`micke.entreprise@gmail.com` · https://cryptofuturetech.org

## 8. Phrase pour un sponsor (copiable)

> Le programme « Longevity Evidence » de Crypto Future Tech vérifie publiquement les
> affirmations des produits de longévité et construit des outils d'IA ouverts : analyse
> critique des brevets et des études, fiches de preuves sourcées, pont entre modèles de
> perturbation cellulaire et hallmarks du vieillissement. Ce qui est déjà publié est
> vérifiable (6 brevets analysés, étude SRN-901 recalculée sur son texte intégral,
> 8 fiches de preuves, 3 serveurs MCP open source). Il manque 4 300 € pour une machine
> locale (Mac Studio 128 Go) ou 40 € pour une campagne complète de calcul GPU. Les dons
> financent le calcul, pas des salaires ; chaque dépense et chaque résultat sont publiés.
