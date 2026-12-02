# TP 8 – Stratégies GitHub Actions – Réponses

**Dépôt :** https://github.com/Uftdcghtddgh/python-fastapi-app
**Branche :** [`feature/tp-strategies`](https://github.com/Uftdcghtddgh/python-fastapi-app/tree/feature/tp-strategies) (créée depuis `main`, puis fusionnée dans `main`)
**Workflow :** [`.github/workflows/tp-strategies.yml`](.github/workflows/tp-strategies.yml)

Le workflow s'appelle **Matrix Strategy Lab** et se lance manuellement (`workflow_dispatch`). Il installe les
dépendances, lance le linter `ruff` puis les tests `pytest` de l'API FastAPI sur une matrice de systèmes et de
versions de Python.

| Run | Scénario | Réf. | Conclusion | Détail |
|-----|----------|------|------------|--------|
| [#10](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46779744362) | Partie 1 – matrice de base | `2130231` | ✅ success | 6 jobs verts (48 s) |
| [#11](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46779863382) | Partie 2 – `exclude` + `include` | `f8b9299` | ✅ success | 6 jobs verts (48 s) |
| [#12](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46779989158) | Partie 3.1 – `fail-fast` par défaut | `9bcd10c` | ❌ failure | 4 succès, 1 échec, 1 **annulé** |
| [#13](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46780141156) | Partie 3.2 – `fail-fast: false` | `3df6073` | ❌ failure | 4 succès, 2 échecs (aucun annulé) |
| [#14](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46780260845) | Partie 4 – `max-parallel: 2` | `eb60c01` | ✅ success | 6 jobs verts (1 min 30 s) |

> **Note technique :** le squelette fourni dans l'énoncé n'installe que `pip install -r requirements-dev.txt`,
> ce qui fait échouer la collecte de `pytest` (`ModuleNotFoundError: fastapi / pydantic_settings`). Comme dans le
> CI du TP 5, les dépendances applicatives ont donc été ajoutées : `pip install -r requirements.txt -r requirements-dev.txt`
> (commit `02b7321`).

> **Note sur `workflow_dispatch` :** GitHub n'expose un workflow dans l'onglet *Actions* que si son fichier existe sur
> la branche par défaut. La branche `feature/tp-strategies` a donc été fusionnée en fast-forward dans `main` (comme
> pour les TP précédents) pour permettre les déclenchements manuels.

> **Reproductibilité :** les scénarios des runs #10 à #13 ont été déclenchés depuis des branches temporaires
> pointant sur le commit correspondant (`lab-matrix`, `lab-exclude-include`, `lab-fail-fast-default`,
> `lab-fail-fast-false`), supprimées après l'observation ; les commits concernés restent dans l'historique de `main`.

---

## Partie 1 – La matrice de base

### Q1. Combien de jobs sont générés ? Donnez la liste des combinaisons.

**6 jobs**, soit 2 systèmes d'exploitation × 3 versions de Python = **6 combinaisons** :

| # | OS | Version Python |
|---|----|----------------|
| 1 | `ubuntu-latest` | `3.11` |
| 2 | `ubuntu-latest` | `3.12` |
| 3 | `ubuntu-latest` | `3.13` |
| 4 | `windows-latest` | `3.11` |
| 5 | `windows-latest` | `3.12` |
| 6 | `windows-latest` | `3.13` |

Les jobs sont nommés `test (ubuntu-latest, python 3.11)`, `test (windows-latest, python 3.13)`, etc.
Chaque version est écrite entre guillemets (`"3.11"`) : sans guillemets, YAML convertit `3.10` en `3.1`.

Vérification : [run #10](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46779744362) → 6 jobs, 6 succès.

![Matrice de base – run #10](docs/tp8-part1-matrix.png)

---

## Partie 2 – `exclude` et `include`

### Q2. Combien de jobs au total ?

**6 jobs au total** : 6 combinaisons de la base − 1 exclue (`windows-latest` + `3.11`) + 1 ajoutée (`ubuntu-latest` + `"3.14"` expérimentale) = **6**.

| # | OS | Version Python | Origine |
|---|----|----------------|---------|
| 1 | `ubuntu-latest` | `3.11` | matrice |
| 2 | `ubuntu-latest` | `3.12` | matrice |
| 3 | `ubuntu-latest` | `3.13` | matrice |
| 4 | `windows-latest` | `3.12` | matrice |
| 5 | `windows-latest` | `3.13` | matrice |
| 6 | `ubuntu-latest` | `3.14` | `include` (expérimental) |

La version expérimentale ne bloque pas le pipeline grâce à :

```yaml
continue-on-error: ${{ matrix.experimental == true }}
```

Pour les jobs issus de la matrice, `matrix.experimental` vaut `null`, donc `null == true` est `false` : ils restent
bloquants. Seul le job `3.14` est non bloquant.

Vérification : [run #11](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46779863382) → 6 jobs
(la combinaison `windows-latest` + `3.11` est absente, le job `ubuntu-latest` + `3.14` est présent), 6 succès.

![exclude + include – run #11](docs/tp8-part2-exclude-include.png)

### Q3. Que se passerait-il si vous tentiez d'exclure la combinaison 3.14 ? Pourquoi ?

**Rien : le job `ubuntu-latest` + `3.14` continuerait à s'exécuter.**

L'ordre d'évaluation est : produit cartésien des axes (`os` × `python-version`) → application de `exclude` → ajout
des entrées `include`. Une combinaison ajoutée par `include` n'existe donc pas encore quand `exclude` est évalué :
`exclude` ne peut filtrer que les combinaisons issues des axes, pas celles ajoutées par `include`. Pour retirer la
version expérimentale, il faut supprimer son entrée `include` (ou conditionner le job), pas l'ajouter à `exclude`.

---

## Partie 3 – `fail-fast`

Un test volontairement cassé a été ajouté temporairement dans `tests/test_break.py` :

```python
import sys


def test_break():
    assert sys.platform != "win32"   # échoue uniquement sur Windows
```

Il passe sur Linux et échoue sur Windows : les jobs Ubuntu restent verts, les jobs Windows deviennent rouges.

### Q4. Quelle est la différence observée ?

**Avec `fail-fast: true` (valeur par défaut) – [run #12](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46779989158) :**

| Job | Résultat |
|-----|----------|
| `test (ubuntu-latest, python 3.11)` | ✅ success |
| `test (ubuntu-latest, python 3.12)` | ✅ success |
| `test (ubuntu-latest, python 3.13)` | ✅ success |
| `test (ubuntu-latest, python 3.14)` | ✅ success |
| `test (windows-latest, python 3.13)` | ❌ failure |
| `test (windows-latest, python 3.12)` | ⏹️ **cancelled** |

Dès que le premier job Windows a échoué, GitHub a **annulé** l'autre job Windows encore en cours
(l'annotation du run indique : *« The strategy configuration was cancelled because test.windows-latest_3_13 failed »*).
Les jobs Ubuntu déjà lancés ont terminé normalement. Total : 55 s.

**Avec `fail-fast: false` – [run #13](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46780141156) :**

| Job | Résultat |
|-----|----------|
| `test (ubuntu-latest, python 3.11)` | ✅ success |
| `test (ubuntu-latest, python 3.12)` | ✅ success |
| `test (ubuntu-latest, python 3.13)` | ✅ success |
| `test (ubuntu-latest, python 3.14)` | ✅ success |
| `test (windows-latest, python 3.12)` | ❌ failure |
| `test (windows-latest, python 3.13)` | ❌ failure |

Tous les jobs de la matrice sont exécutés jusqu'au bout : **aucun job annulé**, on voit les **deux** échecs Windows.
Le run reste rouge, mais le diagnostic est complet.

**Dans quel cas choisir quoi ?**

- `fail-fast: true` : pour les **Pull Requests** et les commits de développement. Retour rapide, minutes de runners
  économisées, pas d'attente inutile dès qu'on sait que le code est cassé.
- `fail-fast: false` : pour les runs **planifiés (nightly)**, les tests de compatibilité ou la branche principale,
  quand on veut la liste **exhaustive** des combinaisons qui échouent (une régression peut ne toucher qu'un OS ou
  qu'une version de Python) et éviter de relancer plusieurs fois le pipeline pour tout voir.

Le fichier `tests/test_break.py` a ensuite été supprimé (commit `66b8854`).

![fail-fast: true – run #12](docs/tp8-fail-fast-true.png)
![fail-fast: false – run #13](docs/tp8-fail-fast-false.png)

---

## Partie 4 – `max-parallel`

Ajout de `max-parallel: 2` : GitHub ne lance que **2 jobs à la fois**, les autres restent en attente puis démarrent
au fur et à mesure. Les horaires de démarrage du [run #14](https://github.com/Uftdcghtddgh/python-fastapi-app/actions/runs/46780260845)
le montrent clairement (2 jobs démarrent ensemble, puis un nouveau à chaque libération de slot) :

| Démarrage | Job | Fin |
|-----------|-----|-----|
| `00:36:05` | `test (ubuntu-latest, python 3.11)` | `00:36:25` |
| `00:36:05` | `test (ubuntu-latest, python 3.12)` | `00:36:23` |
| `00:36:25` | `test (ubuntu-latest, python 3.13)` | `00:36:44` |
| `00:36:27` | `test (windows-latest, python 3.12)` | `00:37:10` |
| `00:36:46` | `test (windows-latest, python 3.13)` | `00:37:25` |
| `00:37:11` | `test (ubuntu-latest, python 3.14)` | `00:37:31` |

Conséquence visible : le run #14 dure **1 min 30 s**, contre **48 s** pour le run #10 sans `max-parallel`.

### Q5. Donnez deux raisons d'utiliser `max-parallel` en entreprise.

1. **Maîtriser le coût et la charge d'exécution** : limiter les jobs simultanés évite de saturer les runners
   disponibles (concurrence du plan GitHub, pool auto-hébergé, quota de minutes facturées) et laisse des
   ressources aux autres pipelines de l'organisation. Cela évite aussi les files d'attente interminables.
2. **Protéger les ressources externes partagées** : les jobs d'une matrice peuvent contacter une base de test, un
   environnement de staging, un registre Docker ou une API tierce. En régulant la concurrence, on évite les
   *rate limits*, les collisions d'état et les tests instables (flaky) dus à des appels trop nombreux simultanés.

> À cela s'ajoute la possibilité de progresser par vagues (déploiements canary, montée en charge contrôlée).

![max-parallel: 2 – run #14](docs/tp8-actions-matrix.png)

---

## Workflow final

```yaml
name: Matrix Strategy Lab

on:
  workflow_dispatch:

jobs:
  test:
    name: test (${{ matrix.os }}, python ${{ matrix.python-version }})
    runs-on: ${{ matrix.os }}
    continue-on-error: ${{ matrix.experimental == true }}
    strategy:
      fail-fast: false
      max-parallel: 2
      matrix:
        os: [ubuntu-latest, windows-latest]
        python-version: ["3.11", "3.12", "3.13"]
        exclude:
          - os: windows-latest
            python-version: "3.11"
        include:
          - os: ubuntu-latest
            python-version: "3.14"
            experimental: true
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install dependencies
        run: pip install -r requirements.txt -r requirements-dev.txt
      - name: Run linter
        run: ruff check .
      - name: Run tests
        run: pytest
```

## Historique des commits

| Commit | Message |
|--------|---------|
| `b99b330` | `ci(tp8): add matrix strategy lab workflow skeleton` |
| `02b7321` | `ci(tp8): install application dependencies before running the tests` |
| `2130231` | `ci(tp8): run tests on ubuntu and windows across python 3.11 3.12 3.13` |
| `f8b9299` | `ci(tp8): exclude windows 3.11 and add experimental python 3.14 with continue-on-error` |
| `9bcd10c` | `test(tp8): add temporary platform-failing test to observe fail-fast behaviour` |
| `3df6073` | `ci(tp8): disable fail-fast so the whole matrix runs to completion` |
| `66b8854` | `test(tp8): remove temporary platform-failing test` |
| `eb60c01` | `ci(tp8): limit matrix concurrency with max-parallel 2` |
| `—` | `docs(tp8): add observed run results and Actions screenshots` |

## Captures d'écran

Toutes les captures sont dans [`docs/`](docs/) :

| Fichier | Contenu |
|---------|---------|
| `tp8-actions-matrix.png` | Run final #14 (`max-parallel: 2`) – les 6 jobs de la matrice |
| `tp8-actions-workflows.png` | Onglet Actions – le workflow `Matrix Strategy Lab` et le run #14 |
| `tp8-part1-matrix.png` | Run #10 – matrice de base (6 jobs) |
| `tp8-part2-exclude-include.png` | Run #11 – `exclude` + `include` (6 jobs, dont Python 3.14) |
| `tp8-fail-fast-true.png` | Run #12 – `fail-fast: true` (1 échec, 1 annulé) |
| `tp8-fail-fast-false.png` | Run #13 – `fail-fast: false` (tous les jobs exécutés) |
