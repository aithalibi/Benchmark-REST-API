# Benchmark — trois expositions HTTP, un seul catalogue

Le même catalogue (12 catégories × 120 articles = 1 440 lignes) est exposé par **trois couches HTTP différentes** dans une même application Spring Boot. Ce dépôt fournit les plans de charge JMeter et l'outillage pour comparer ce que chaque couche coûte réellement.

L'objectif est méthodologique : imposer **exactement les mêmes requêtes** aux trois variantes, pour que la seule variable soit la couche d'exposition.

## Les trois variantes

| Variante | Préfixe d'URL | Implémentation |
|---|---|---|
| `mvc` | `/mvc-catalogue` | `@RestController` explicite |
| `jersey` | `/jersey/catalogue` | ressources JAX-RS |
| `data` | `/data` | Spring Data REST (aucun contrôleur) |

Le serveur utilisé est celui du [tp8](https://github.com/yassineamjad/tp8) (port `18062` par défaut).

Les trois variantes partagent le même service `Catalogue`, donc les mêmes règles et les mêmes données : aucun biais de conception.

## Les quatre scénarios

`prepare.py` génère quatre plans à partir d'un **gabarit unique**, ce qui garantit des paramètres de charge identiques :

| Plan | Répartition des opérations | Ce qu'il stresse |
|---|---|---|
| `read-heavy` | 5× list, 2× filter, 2× relation, 1× categories | lecture et pagination |
| `join-filter` | 7× filter, 3× item | filtrage par catégorie (`byCategoryId`) |
| `mixed` | 4× list, 2× create, update, delete, create-category, update-category | cycle d'écriture complet |
| `heavy-body` | 1× create, 1× update avec corps de 5 000 caractères | sérialisation lourde |

## Le mécanisme intéressant : une seule requête, trois syntaxes

Chaque échantillon contient un pré-processeur Groovy qui choisit la méthode, la route et le corps selon l'opération courante, puis **réécrit le chemin selon la variante** :

```groovy
def prefix = ['mvc':'/mvc-catalogue','jersey':'/jersey/catalogue','data':'/data'][variant]
```

Le point notable est la gestion du filtre, dont l'URL diffère structurellement :

```groovy
endpoint = variant=='data'
    ? "/items/search/byCategoryId?categoryId=${category}&page=0&size=50"
    : "/items?categoryId=${category}&page=0&size=50"
```

De même, la création exige `category: "/data/categories/${category}"` (lien HATEOAS) en mode `data`, contre un simple `categoryId` ailleurs. Un benchmark naïf ignorerait cette différence et conclurait à tort à la supériorité d'une variante qui échoue en silence — c'est ici que la comparaison devient honnête.

Un post-processeur mémorise l'identifiant de l'article créé (via l'en-tête `Location`, avec repli sur le corps JSON) afin que le `delete` du cycle suivant porte sur une ressource qui existe réellement.

## Lancer

```bash
python3 prepare.py        # régénère fixtures.csv (1 440 lignes) et les 4 plans .jmx
```

Puis un scénario donné sur une variante donnée :

```bash
jmeter -n -t mixed.jmx -l results/mixed-mvc.csv \
       -Jvariant=mvc -Jport=18062 \
       -Jthreads=50 -Jramp=10 -Jduration=120 \
       -Jloops=-1 -Jfixtures=fixtures.csv
```

| Propriété | Rôle |
|---|---|
| `-Jvariant` | `mvc` · `jersey` · `data` |
| `-Jthreads` / `-Jramp` | montée en charge et durée de la rampe |
| `-Jduration` | phase stable, en secondes |
| `-Jloops` | `-1` = itérer jusqu'à la fin de la durée |

## Dépouillement

```bash
python3 summarize.py results/*.csv
```

`summarize.py` calcule le taux de succès, la médiane, le **p95** et le débit réel (temps écoulé entre le premier et le dernier échantillon, pas la durée théorique) :

```
results/mixed-mvc.csv: 2413/2500 OK, p50=18.4ms, p95=124ms, débit=198.7/s
```

Le taux de succès est affiché avant la latence : un p95 excellent sur des requêtes en échec n'a aucune valeur.

## Contenu

```
prepare.py      # génère fixtures.csv et les 4 plans .jmx
summarize.py    # succès, p50, p95, débit
fixtures.csv    # 1 440 couples (category,item)
*.jmx           # plans générés (reproductibles, pas éditables à la main)
```

Les `.jmx` sont des **artefacts générés** : toute modification doit passer par `prepare.py`, sinon elle est perdue à la régénération.

Stack : JMeter 5.6.3 · Groovy (JSR223) · Spring Boot · Java 21 · Jersey · Spring Data REST
