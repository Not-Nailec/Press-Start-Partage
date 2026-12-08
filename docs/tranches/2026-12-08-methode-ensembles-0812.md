# Procès-verbal · methode/ensembles-0812

**Dernier commit :** `e292c4651b3c820d4afac2a455bac16d7a188564`

## Contrôles

| Contrôle | Résultat |
|---|---|
| secrets et fichiers sensibles | réussi |
| sécurité mécanique | réussi |
| fichiers communs intacts | réussi |
| Dependabot couvre chaque dossier npm | réussi |

## Durées

Contrôles : 1,0 s en tout, 5 à la fois au plus.

| Contrôle | Durée |
|---|---|
| secrets et fichiers sensibles | 0,3 s |
| sécurité mécanique | 0,1 s |
| fichiers communs intacts | 0,1 s |
| Dependabot couvre chaque dossier npm | 0,1 s |
| relecture par Claude | 14,3 s |

## Coût

Aucune session de cette machine n'a créé de commit de la tranche : —.

## Relecture

Modèle : sonnet

### Standards

Aucun bug de code : le diff ne change que le texte diffusé de `CLAUDE.md`. Deux incohérences de règles sont à corriger dans la source (`Press-Start/outils/claude/methode/CLAUDE.md`), pas sur place.

1. **« Lot sensible » a deux définitions** (`CLAUDE.md:27-28` contre `CLAUDE.md:187-188`).
   - Le nouveau passage limite les lots à isoler aux « zones de `docs/securite/zones.json` ».
   - La règle Git définit un lot sensible par son contenu : élévation, mise à jour, réseau, données, secrets, pilotes, authentification.
   - Ici, `zones.json` ne liste que l'intégration continue et les contrôles de sécurité. Un lot touchant aux secrets ou au réseau hors de ces chemins rejoindrait donc un ensemble ordinaire. Dans un dépôt sans `zones.json`, aucun lot ne serait isolé.

2. **File d'attente du verrou** (`CLAUDE.md:28-31`).
   - « Un worker livre sa branche au pilote : la fin de tranche et la PR sont celles de l'ensemble. »
   - La phrase suivante dit pourtant : « Les workers comptent […] ; 4 au plus attendent le verrou de fin de tranche ».
   - Si les workers ne lancent pas la fin de tranche, on ne sait pas qui sont ces 4 (workers, ensembles ou pilotes). La limite ne peut pas être appliquée telle quelle.

### Spec

Aucune spec trouvée.
