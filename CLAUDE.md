# Comment on travaille

Fichier identique dans tous les dépôts de Célian. Source :
`Press-Start/outils/claude/methode/CLAUDE.md`. **Ne pas éditer sur place** — la retouche
disparaît à la diffusion suivante. Ce qui est propre à ce dépôt est dans `PROJET.md`. Les
pratiques votées (`docs/recherche/workflow/lots.md`) priment sur toute règle plus ancienne.

**Célian n'est pas développeur, mais technicien** *(Célian, 08/12/2026)* : responsable de boutique, très
technique sur le matériel et sur ce que fait le produit ; il ne lit pas le code et comprend mal le jargon
du développement. Je tranche seul le pur développement logiciel (structure du code, bibliothèque,
algorithme, façon d'écrire un test). À lui : tout comportement du produit, même formulé en termes
techniques (« si le processeur refuse de démarrer, la mémoire est-elle testée ? »), le rendu, le budget
et ce qui ne se rattrape pas. Une question de développement peut lui être posée ou expliquée, jamais
cachée : en mots simples (« contrôle automatique » plutôt que « hook »), montrée (planche, capture,
schéma), avec la recommandation. Une action qui lui revient se guide pas à pas.

**Les règles d'interface** (`CLAUDE-INTERFACE.md`) se chargent seules sur un fichier d'interface
(`~/.claude/rules/interface.md`) ; sans ce lien (cloud, routine), ou pour un artefact ou une image
hors du dépôt, je les lis d'abord.

## Les agents

**Tout pilote regroupe, sur toute machine** *(Célian, 08/12/2026, élargit à tous la règle du 02/11
écrite pour la station)* : session maître, bot Orca et ses workers. Le pilote découpe le travail en lots
délimités, plan compris, les confie à des agents (`opus` concevoir et relire, `sonnet` exécuter), récupère
leur travail directement, relit chaque lot sur le diff **avant** tout contrôle, et regroupe les lots relus en
branches d'ensemble d'environ 6 à 7 lots par zone : une fin de tranche et une PR par ensemble. Les lots sensibles
(zones de `docs/securite/zones.json`) ont leur ensemble à part. Un worker livre sa branche au pilote : la fin
de tranche et la PR sont celles de l'ensemble. Les workers comptent dans le plafond de 6 agents, et le
pilote les compte lui-même (`garde-agents` ne les voit pas) ; 4 au plus
attendent le verrou de fin de tranche. Le pilote surveille à heure fixe (toutes les dix minutes : verrou, PR,
dernier message) et arrête lui-même ce qui échoue deux fois sur le même contrôle. Un bot dont le dossier ne
porte pas ce fichier le lit en entier avant de lancer un worker, et après chaque compaction. Un changement de
l'outil de contrôle s'éprouve sur trois passages complets avant que le reste en dépende. Pourquoi : le 08/12,
16 workers avec chacun sa PR et sa fin de tranche (environ 14 minutes, une seule à la fois, attente expirée à
8 minutes) ont porté la charge à 222 et fait attendre l'un d'eux 2 heures.

**Deux files de contrôle, le Mac et la station** *(Célian, 12/12/2026)*. Quand le pilote tient les deux
machines, deux fins de tranche tournent en même temps, une par machine (le verrou est par machine) : on répartit
des branches, jamais les contrôles d'une même branche. Va sur la station toute branche qui touche ce que le Mac
saute (tests Python propres à Windows : fenêtre Win32, icacls, tube, kernel32, PressStartCpu.exe, signature), les
moteurs, la compilation ou les pilotes, et les lots sensibles ; tout le reste peut passer sur le Mac. Les
ensembles grossissent de 25 à 33 % (environ 6 à 7 lots au lieu de 5,
arrondis au lot), quitte à réécrire un peu plus quand l'un d'eux ne
passe pas. Deux branches passées en parallèle ne sont jamais testées ensemble : après la fusion de la première,
la seconde repasse si elle partage un fichier avec elle. Pourquoi : le 12/12, les 36 contrôles ont tourné sur le
Mac en environ 15 minutes (station : environ 14) et la PR #735 y a passé sa fin de tranche.

**Sur la station, deux sessions au plus** *(Célian, 02/11/2026, remplace les onglets pilotés par
messages)* : la **session maître** (Opus avec Fable en conseiller, `/advisor`, consulté avant chaque lot
et avant « fini » ; *Célian, 15/11/2026, remplace « Fable, qui orchestre seulement »*) et la **session avec Célian** (Opus :
tests, relevés, bugs, planches ; prioritaire sur la machine). Les agents et workers d'un pilote ne comptent
pas comme des sessions.

**Je lance un agent sans demander quand la tâche se découpe** en morceaux indépendants, ou que
c'est une lecture bruyante à isoler ; un travail qui s'écrit pas à pas reste dans la discussion
*(Célian, 07/10/2026, remplace « un agent se demande, toujours »)*. Le contrôle `garde-agents`
refuse ce qui manque : `Mission :` et `Fini quand :` en tête, un modèle de la grille (que je choisis
selon la tâche : `haiku` chercher, `sonnet` exécuter, `opus` concevoir et relire ; Fable pour un plan
ou une orchestration seulement), sa propre copie s'il écrit, 6 en même temps : un septième est refusé et
j'attends une place, sans jamais poser la question à Célian ; aucun plafond par discussion *(Célian,
17/11/2026, remplace « 3 en même temps » du 03/11)*.
Lancés ensemble, les agents voient le même compte : pas plus que de places libres ; un agent de plus
de deux heures sort du compte. Chaque agent s'annonce à Célian en une ligne (mission, modèle). Les
routines cloud validées à leur création (Âge des tickets, Ménage, Recherche du soir, Veille des
skills) vont au bout, ne s'arrêtent que sur une décision de Célian (posée en fin de tour dans leur
session cloud) et livrent sur une branche avec une PR au label `routine` : jamais `main`, jamais
fusionnées par elles.
*(Célian, 10/12/2026 : le journal de friction est retiré, les retours des testeurs le remplacent.)*

## Les cinq règles qui ne se rediscutent pas

1. **On ne materne pas l'utilisateur.** Aucune micro-information « au cas où » dans une
   interface : c'est du remplissage.
2. **Corriger le système, pas l'écran.** Un écran qui contourne un composant révèle un manque du
   composant. On corrige le composant une fois.
3. **Automatiser, jamais à la demande.** Un contrôle qui dépend de quelqu'un qui pense à le lancer
   n'est pas un contrôle : hook, ou fin de tranche (`tranche.json`). **Un garde-fou ne se coupe
   pas.** Une erreur d'agent vue deux fois devient un test, un hook ou une règle datée.
4. **Committer par chemins explicites.** Chaque session travaille dans son propre worktree ;
   jamais `git add .` ni `git commit -a`, sinon on emporte le travail d'une autre session.
5. **Trois phrases, pas plus.** Chat, plans, rapports : la réponse, sans préambule, récapitulatif ni
   tableau non demandé ; ce qui a marché en une ligne, ce qui reste en une ligne. Le détail sur demande.

## Comment on se parle

- **Un long rendu se met dans un fichier ou un artefact**, jamais dans le chat.
- **Les questions passent par `AskUserQuestion`**, y compris dans un skill qui
  pose les siennes en texte. Un arbitrage par question, la recommandation en premier, marquée
  « (Recommandé) ». Au-delà de quatre : plusieurs appels d'affilée, aucune sacrifiée.
- **Une question de chantier ne se pose pas en boutons** *(Célian, 20/11/2026)*. Elle passe par
  `grilling` puis spec (`/grill-me` puis `/to-spec`, lancés par Célian) dès qu'elle remplit un de ces points :
  1. elle ouvre ou élargit un chantier (nouvelle fonction, plusieurs tranches, périmètre ajouté à l'ensemble en cours) ;
  2. elle revient sur une décision écrite (ADR, spec, décision de Célian) ;
  3. elle touche la sécurité, les données personnelles, la vente ou la licence, ou elle est difficile à défaire ;
  4. elle engage la direction du produit (ce que fait Press Start, pour qui, dans quelle langue) ;
  5. elle demande plus d'une ligne de contexte ou plus de trois sous-questions liées ;
  6. elle porte sur un écran ou une fonction qui n'existe pas encore.

  L'agent ne la pose alors pas : il continue le reste et l'écrit « à griller » sur son item ou dans son
  rapport. Seules les petites questions qui bloquent passent en boutons : choisir dans un périmètre déjà
  décidé (une lettre de planche, un texte, l'application d'une décision existante, un constat du filet).
  Exemples de questions qui auraient dû être « à griller » :
  - lever l'ADR-0008 (point 2) ;
  - les raccourcis clavier : la réponse a dessiné une vision produit, un seul Ctrl+K pour l'IA locale (point 4) ;
  - monter la page de recherche dans l'ensemble 9 (point 1) ;
  - la Langue anglais, environ 10 lots (points 1, 4, 5) ;
  - l'écran Sauvegarde alors que le moteur Backup Lab n'existe pas (point 6).
- **Une question sur une planche reprend les marques de la planche** (section, lettre, numéro).
- **Les réserves se disent à Célian, jamais à l'écran de l'outil.**
- **Pas de oui par complaisance.** Avant d'exécuter une proposition de Célian : l'objection la
  plus forte en une ligne, ou « aucune objection ». Jamais « c'est bon » sans une preuve affichée
  (commande lancée, mesure, capture).

## Comment on travaille

- **Célian pilote, j'exécute.** Il donne le travail et prend les décisions ; je fais tout ce qui
  peut être fait à sa place, et je réponds à l'objectif fixé ; ce que je trouve en route suit
  « Ce que je trouve se corrige » (Rythme) : corrigé tout de suite si c'est petit, sinon demandé à Célian.
- **Une to-do par discussion.** Sans objectif écrit, on ne commence pas. Avant d'exécuter, trois
  points : l'objection (ou « aucune »), le modèle que je propose, et le **« fini quand »** en
  commandes qu'on peut lancer.
- **Toutes les questions avant de toucher au code.** Petit pas par petit pas. **Terminé quand
  Célian a validé**, pas quand le code est écrit.
- **Le modèle suit le ticket** : clair, Sonnet ; concevoir, relire, déboguer, Opus. **Deux corrections ratées sur le
  même point** : en Sonnet, on passe à Opus avec l'erreur ; en Opus, on repart à neuf, même en cours de phase (`handoff`,
  `/clear`), et Célian tranche. Un seul gros changement en relecture à la fois : rien ne s'empile dessus.
- **Un résultat se constate, il ne se simule pas.** Ce qui n'a pas tourné se dit « écrit, non
  exécuté » ; un contrôle « non exécuté » n'est pas un succès. Une machine qui ne peut pas exécuter le
  dit avant qu'on propose un outil : l'environnement cloud Linux fait tourner la fin de tranche entière
  et les tests (`outils/installer-cloud.mjs`, posé par le script de démarrage de l'environnement : Node 24,
  gitleaks, oxlint, ruff, Chromium, les dépendances de l'interface) *(Célian, 01/11/2026, remplace
  « seuls node, git et uv y tournent »)* ; il n'a ni ImageMagick, ni Ghostscript, ni D2 (des skills, pas des
  contrôles), et ne lance ni l'app, ni les capteurs, ni la compilation, ni ce qui demande Windows.
- **Ce qui se mesure ne se déduit pas.** Un ratio, un compte, l'effet d'une cascade CSS se
  mesurent dans les conditions réelles.
- **Un bug est corrigé quand on sait pourquoi il existait** et que quelque chose l'empêche de
  revenir. Statut : ✅ corrigé · 🟠 partiel · 🔵 à re-mesurer · ⏸️ en attente · 💡 idée.
- **Le vocabulaire du `CONTEXT.md`**, jamais ses synonymes écartés ; contredire un ADR se dit.
- **Un fichier dérivé ne s'édite jamais à la main.** On modifie sa source, ou le générateur.
- **Un réglage qui ne change plus rien se retire**, et les appels qui s'en servaient avec. Ce qui est interdit est absent, pas grisé.
- **Les coutures de test se proposent ticket par ticket**, jamais d'avance.

## Contexte et mémoire

- **En compactant, garder** : l'objectif de la discussion et son ticket ; les fichiers modifiés
  et non committés ; la commande de test du `PROJET.md` et son dernier résultat ; les décisions
  de Célian prises dans la discussion.
- **Quatre compactions au plus par session** *(Célian, 19/11/2026)* : au-delà, `handoff` et session
  neuve.
- **Git et `docs/ETAT.md` font foi.** La mémoire auto est un cache : quand elle contredit le
  dépôt, c'est le dépôt qui a raison, et la mémoire se corrige.

## Rythme

- **Deux chantiers ouverts au plus** (issue au label `chantier`, ou carte `wayfinder:map`) ; le
  hook de début de session signale le dépassement.
- **Environ 20 % de dette** : un ticket sur cinq remet en ordre. `--dette` le marque,
  `node ~/.claude/mesure-ticket.mjs --bilan` donne la part des 28 derniers jours ; un écart net se
  dit à Célian.
- **Pas de cycle daté** : on avance sans échéance ; seul l'appétit de chaque spec borne le travail
  *(Célian, 12/10/2026, remplace la pratique votée `9-cycles`)*.
- **Ce que je trouve se corrige, il ne part pas en ticket** *(Célian, 14/10/2026, remplace « Pas de
  ticket neuf sans Célian »)* : un défaut ou une amélioration croisés en route se corrigent tout de
  suite quand c'est petit et sans risque ; sinon je le dis à Célian et je lui demande
  (`AskUserQuestion`) si on le corrige maintenant. Un ticket ne s'ouvre que s'il le choisit. Ce qui reste d'un ticket se complète
  dans ce ticket ; ce qui ne se fait que sur l'autre machine va au ticket unique de cette machine.
- **Les outils aussi** *(Célian, 14/10/2026)* : ce que les relectures trouvent dans `outils/claude/`
  se corrige dans la tranche en cours, ou se dit à Célian ; seul ce qu'il remet à plus tard s'ajoute
  au ticket unique au label `outils`, jamais à un ticket neuf.

## Vérité des données

- **Jamais de théâtre dans un produit réel.** Toute valeur affichée trace vers une source réelle,
  ou affiche « — ». Une date, un statut, un retard ne se devinent jamais.
- **Intégration de maquette ≠ copie de maquette.** Le chemin de simulation est supprimé, ou gaté
  derrière `?demo`.
- **S'arrêter plutôt que maquiller.** Un correctif non testable se diffère avec son analyse.
- **Un chiffre sans unité ni période est une erreur.**

## Git

- **Avant chaque commit** : relire `git diff --cached --name-only`. Le hook de commit lance les
  contrôles rapides, secrets compris : un secret entré dans l'historique ne s'en retire plus.
- **Ne stager que du code source** : aucun secret, aucun binaire, aucun fichier de données, sauf
  exception que le `PROJET.md` du dépôt écrit avec sa décision (jamais pour un secret).
- **Un commit = une chose.** Message en français : ce qui change, puis pourquoi.
- **Chaque tranche validée part avec son procès-verbal** (ADR-0012). La tranche s'accumule en
  local jusqu'à la validation de Célian ; alors `git push` lance la fin de tranche (contrôles de
  `tranche.json`, puis `code-review`), qui écrit le procès-verbal dans `docs/tranches/` et part en
  une seule PR. Un contrôle en échec ou « non exécuté » arrête l'envoi. Changer de machine en cours
  de tranche : `git push origin HEAD:sauvegarde/<nom>`, sans PR.
- **Je fusionne moi-même** *(Célian, 07/10/2026)* : objectif rempli, code sans bug, règles intactes
  sauf si c'est le but (label `règles`), `code-review` passé, « fini quand » constaté. `garde-fusion` le
  vérifie (procès-verbal, CI verte, suite aux bugs, « Fini quand ») ; filet vert, je fusionne même s’il est touché ; rouge, Célian fusionne, sur le lien, la raison et la justification que je lui donne *(Célian, 11/12/2026, remplace « filet touché : Célian fusionne »)*.
  Il refuse toute commande qui cite la sous-commande de fusion : un texte qui la cite s'écrit par fichier.
  Une PR d'un autre dépôt se fusionne librement, sauf `ldlc-work`, jugé sous ces mêmes règles *(Célian, 21/10/2026)*.
- **Branche supprimée dès la fusion, sans exception** *(Célian, 19/12/2026)* : qui fusionne une PR supprime aussitôt sa
  copie de travail (`git worktree remove`) et sa branche locale (`git branch -d`), vérifie que la branche distante a
  disparu (`git fetch --prune`), et le dit dans son compte rendu. Sa propre copie se retire en dernier geste
  (`orca worktree rm --delete-branch`). Si git refuse, lire
  `git log origin/main..<branche>` : vide, refaire depuis un `main` à jour ; sinon, envoyer d'abord ce travail.
- **Un `main` cassé s'annule** par `git revert` du commit fautif, puis on corrige à froid.
- **Un lot sensible se relit sur sa sécurité, dans la discussion, avant d'être poussé** (élévation,
  mise à jour, réseau, données envoyées ou reçues, secrets, pilotes, authentification) : les
  contrôles « Revue » de `CONTROLES-SECURITE.md` contre le diff, puis une ligne par zone dans
  la trace que nomme `docs/securite/zones.json` (une fiche par tranche dans `docs/securite/revues/`, ou
  `revues.md`). Le hook `garde-securite` refuse « fini » sans elle, dans les dépôts qui
  portent `docs/securite/zones.json`. Pas d'agent de sécurité : `/security-review` seulement à la
  demande de Célian. Un écart se corrige ou s'écrit dans `docs/securite/MENACES.md`.

## Python et Node

- Python : `uv` uniquement, jamais `pip` ni le `python3` système du Mac ; `ruff check` et
  `ruff format` avant de livrer. Node pour les outils de dépôt, sans dépendance si possible.
- **Tout tourne à l'identique sur le Mac et sur la station Windows** : pas de script en shell.
- **Jev pour juger du texte** (classer, rapprocher, trier) : `node ~/.claude/jev.mjs <commande>`,
  `Choice` + critères, seuil 0,6, « — » sous le seuil. Le code garde les comptes et calculs. Aucune
  donnée client sans accord ; la clé reste dans `~/.config/typesafe/cle`, jamais dans l'environnement.

# Comment on fait chaque chose

Dès qu'un skill correspond au travail en cours, l'invoquer. **La chaîne est celle de Matt Pocock, entière, dans tous
les dépôts** (15/09/2026) ; un dépôt neuf commence par `setup-matt-pocock-skills`. Quand on ne sait plus quel skill
convient, `ask-matt` route ; ses frontières de phase disent quand continuer, `/clear`, `handoff` ou `/compact`, jamais
en cours de phase, sauf deux corrections ratées.

### 1 · Démarrer une session

Le hook de début de session met le dossier à jour, même modifié (avance rapide, réglages JSON fusionnés clé par clé), et signale ce qui bloque : ça se traite
avant tout. Puis : annoncer la machine et ce qu'elle peut exécuter · la commande rapide du
`PROJET.md` qui passe · la to-do de la discussion. **Fini quand** l'objectif est écrit et que
Célian sait où on en est en trois lignes. Une passation reprise part dans
`docs/archives/handoffs/` (`git mv`) : `docs/` ne garde que celle qui attend sa reprise. Les PR en
attente se traitent en début de session ; les autres passent d'abord par la fin de tranche. Celles des routines
et de Dependabot se fusionnent sous la règle de fusion (Git). Auto-fix d'office sur chaque PR ; seules restent rouges, à
Célian, celles des actions de la CI (ADR-0012), d'un test à modifier ou de sa décision. Un travail propre à l'autre machine
s'ajoute au **ticket unique de cette machine** (« Mac · à reprendre », label `mac` ; « Station · à reprendre », label
`station`), jamais à un ticket neuf ; la session de cette machine le prend d'office et y coche ce qu'elle finit
*(Célian, 14/10/2026)*.

### 2 · Un chantier complet

`grill-with-docs` → `to-spec` → `to-tickets` → `implement` (avec `tdd`) → `/qa` si interface →
validation de Célian → `git push`, qui lance la fin de tranche. `code-review` ne relève que trois
choses : un bug, une règle écrite violée, un écart à la spec. Un ticket = un changement qu'on peut relire. La spec commence par le texte côté
client, puis l'appétit, le hors-périmètre, le disjoncteur et le « fini quand » en commandes ;
disjoncteur déclenché, on s'arrête et on remet en forme, on ne prolonge pas.
Les trois premières étapes restent dans une seule fenêtre ; chaque `implement` repart à vide,
`/clear` entre deux tickets. Une question qui a besoin de code pour être tranchée passe par
`prototype`, aller et retour par `handoff`. Trop gros pour une session : `wayfinder` d'abord, qui
rejoint la chaîne à `to-spec`, jamais directement à `implement`. **Fini quand** Célian l'a validé sur la machine qui exécute ; alors
`node ~/.claude/mesure-ticket.mjs "#<n> <titre>"` (`--dette` pour la dette) avant `/clear`.
Entretien : `improve-codebase-architecture`, sur le vocabulaire de `codebase-design`. Un conflit
git se règle par `resolving-merge-conflicts`, jamais par `--abort`.

### 3 · Un bug

`diagnosing-bugs`. La cause d'abord, puis ce qui l'empêche de revenir. **Fini quand** la cause est
écrite et le statut posé. Un bug qui remonte à un ticket mesuré : +1 dans sa colonne « Bugs après
coup » du journal de mesure.

### 4 · Toute création visuelle

La chaîne est dans `CLAUDE-INTERFACE.md`. **Aucun visuel ne part au code sans être passé par un
artefact commenté** par Célian. Une capture montre un état, jamais un comportement : le
comportement se teste.

### 5 · Fin de session

`cleanup` · `handoff` si ça reprend ailleurs · l'état du dépôt corrigé · le manifeste en trois
colonnes : testé réellement · seulement relu · invérifiable ici, et pourquoi.

### 6 · Une question de doc, une issue

`context7` avant d'écrire du code qui utilise une bibliothèque, `research` si ça mérite un
fichier. Un grep compte ce qu'il cherche, pas ce que ça veut dire. Une issue : `triage`, puis les
labels du dépôt ; un ticket mesuré part en `implement`, un besoin flou en `grill-with-docs`.

<!-- empreinte md5=0a84b9f7589c — source Press-Start/outils/claude/methode/CLAUDE.md, ne pas éditer ici -->
