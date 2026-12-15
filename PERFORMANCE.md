# Phase 2 — optimisation de la présentation (lot 1)

Base : `509f45e01b0216f6b833130e55efaefecefe45d5` (phase 1 fusionnée). Version de développement : 3.1.7-custom.2-dev.

## Constats statiques

- Le formatage des tableaux ajoutait chaque espace et chaque tiret dans une boucle GreyScript. La multiplication de chaînes permet une répétition directe (voir le manuel inclus dans GreyScript_FR.zip, documentation extraite de Grey Hack 0.9.7442).
- La largeur de certaines cellules était évaluée deux fois.
- La complexité du parcours des lignes et des colonnes reste inchangée. Le gain espéré concerne les boucles de formatage et les allocations intermédiaires ; il n'est pas mesuré à ce stade.

## Changements

Les fonctions pures de formatage sont isolées dans utils/table-format.src. Les tableaux conservent leurs colonnes, leurs couleurs et leur ordre. Les appels métier, les commandes, les mécanismes offensifs, les bibliothèques réseau et le démarrage fonctionnel ne sont pas modifiés. Le bandeau indique une version de développement distincte.

## Validation attendue

- Exécuter test.src avec le simulateur du Greybel-RS corrigé : les 28 tests antérieurs doivent rester verts et les trois nouveaux groupes de formatage doivent réussir.
- Exécuter tests/benchmark-table.src indépendamment au moins cinq fois ; noter les durées brutes, la médiane de chaque variante et le ratio. Le benchmark utilise uniquement des chaînes synthétiques. Si la résolution du timer est insuffisante, augmenter les itérations sur le projet de test. Vérifier la parité des chaînes avant toute comparaison.
- Vérifier les tableaux ordinaires (colonnes, couleurs, alignement, lignes vides, noms longs) et le bandeau dans une instance locale de Grey Hack.
- Ne pas extrapoler les résultats du benchmark au temps de démarrage, à la mémoire ou à l'ensemble de Viper.

## État réel

Inspection statique et modifications effectuées. Compilation, exécution des nouveaux tests, mesures et validation en jeu non réalisées dans cet environnement (Greybel/Cargo indisponibles). Aucun chiffre de gain revendiqué. La phase 1 reste intacte sur main.

## Lots ultérieurs possibles

Mesurer séparément le démarrage de l'interface et la mémoire des structures de présentation avant de décider d'autres optimisations. Conserver les préférences, l'ergonomie et la compatibilité des commandes. Ne pas optimiser les mécanismes offensifs.
