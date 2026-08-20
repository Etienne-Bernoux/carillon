---
date: 2026-08-05
topic: backlog-carillon
focus: remplir et prioriser le backlog produit
mode: repo-grounded
---

# Idéation : le backlog de Carillon

45 candidats bruts sur six cadres, fusionnés en 27, vérifiés en contexte neuf, 7 retenus.

## Contexte du dépôt

Carillon : bac à sable musical navigateur, la hauteur d'une note vient de la **longueur** d'une barre — la
géométrie *est* la partition. 15 US livrées et déployées. Contraintes dures : aucun backend ni compte, pas
un DAW (ni piste, ni partition, ni MIDI, ni export audio ou vidéo), zéro dépendance runtime, aucun état
caché, cœur pur et déterministe.

Trois faits ont structuré le classement, et deux ont été trouvés **pendant** l'idéation :

**Le verdict d'oreille du propriétaire porte sur une dette consignée, pas sur un défaut.** L'air composé
n'est pas reconnaissable — « pas assez de notes et rythme pas bon ». Les deux causes sont chiffrées :
« Ode à la joie » et « Frère Jacques » tiennent sur **4 notes** quand `melody.ts:39-41` affirme que « cinq
à huit notes suffisent à reconnaître un air » (comptés : 5, 4, 7, 4) ; et la fenêtre de rythme vaut
`floor = intended × 0.55`, `ceiling = intended × 1.9` (`melody.ts:300-302`), soit un rapport de **3,45**
entre les durées admissibles d'une même note — sur un air à durées égales, les durées jouées peuvent
sortir à 0,55 · 1,9 · 0,7 · 1,2. Or ces deux concessions sont **délibérées et écrites** : le plan de l'US10
(ligne 127) mesure une convergence de **1 sur 40** sous fenêtre serrée et désigne le raccourcissement de
l'incipit comme « la variable d'ajustement, pas le contrat ». Elles ont acheté les 19/20 exigés par SC1.

**Sur les trois leviers de rattrapage nommés dans ce même paragraphe, un seul reste intact.** Vérifié :
`secondsPerBeat` varie bien par tentative (`melody.ts:265`) — consommé ; l'**ordonnancement du parcours
des angles** ne l'est pas, la grille reste balayée exhaustivement (`melody.ts:305-354`) et triée seulement
après coup (`melody.ts:356`).

**Le coût marginal d'une US n'est pas dans le code.** Sur les trois dernières, onze défauts ont été
trouvés par des reviews adverses déléguées, dont **huit dans les preuves et non dans le produit**.

## Axes du sujet

- `ce-quon-entend` — la musicalité : justesse, air reconnaissable, harmonie, rythme, densité.
- `ce-quon-fait` — les gestes et l'édition : découvrabilité, précision, vitesse d'itération.
- `qui-peut-jouer` — l'accessibilité et l'entrée : clavier, lecteur d'écran, tactile, dix premières secondes.
- `ce-qui-circule` — le partage et la réception, la boucle sociale sans backend.
- `ce-qui-tient` — la solidité et le coût du futur : perf, déterminisme, dette de vérification.

## Idées classées

1. [L'air qui s'entend : refaire l'arbitrage de l'US10 dans l'autre sens](#1)
2. [Le clavier par delta sur objets adressables](#2)
3. [Un invariant par type d'objet, pas un compteur par bug](#3)
4. [Scène en bandes de gamme](#4)
5. [Aperçu fantôme avant lâcher](#5)
6. [Le rythme comme degré de liberté physique](#6)
7. [Scènes superposées : recevoir devient composer](#7)

---

### <a id="1"></a>1. L'air qui s'entend : refaire l'arbitrage de l'US10 dans l'autre sens

**Description :** l'US10 a échangé deux choses contre de la convergence — la longueur des incipits et la
précision du rythme. Ce sont exactement les deux que l'oreille a recalées. Cette idée reprend l'arbitrage
avec le levier resté intact : **ordonner le parcours des angles** au lieu de balayer une grille
exhaustive, ce qui achète de la convergence sans payer en notes ni en rythme. Le budget ainsi dégagé sert
à remonter les incipits à 5-8 notes (le seuil que le fichier énonce lui-même) et à resserrer la fenêtre de
rythme. Si la convergence ne suit pas, le repli n'est pas de re-raccourcir mais de **changer de cible** :
composer des motifs originaux courts, conçus pour la contrainte — comme les Westminster Quarters, quatre
notes permutées sur quatre phrases, jamais un air emprunté.

```mermaid
flowchart LR
  A["Convergence exigée<br/>19/20 (SC1)"] --> B{"Trois leviers<br/>du plan US10"}
  B --> C["Élargir la fenêtre<br/>CONSOMMÉ → ratio 3,45"]
  B --> D["Durée variable par tentative<br/>CONSOMMÉ (melody.ts:265)"]
  B --> E["Ordonner le parcours des angles<br/>INTACT"]
  C --> F["Rythme faux"]
  G["Raccourcir l'incipit<br/>« variable d'ajustement »"] --> H["4 notes < seuil de 5-8"]
  F --> I["Verdict d'oreille :<br/>pas reconnaissable"]
  H --> I
  E --> J["Marge à dépenser<br/>en notes et en rythme"]
```

**Axe :** `ce-quon-entend`

**Base :** `direct:` `melody.ts:39-41` (« cinq à huit notes suffisent »), `melody.ts:43-68` (catalogue à
5/4/7/4 notes), `melody.ts:300-302` (fenêtre 0,55×–1,9×), `melody.ts:265` (durée déjà variable),
`melody.ts:305-354` et `356` (grille exhaustive, tri après coup),
`docs/plans/2026-07-29-002-feat-air-connu-plan.md:79` (19/20 mesuré) et `:127` (les trois leviers, et
l'incipit comme variable d'ajustement). `external:` Westminster Quarters pour le repli.

**Rationale :** c'est la seule direction du backlog qui corrige une fonction **déjà recalée par l'oreille
du propriétaire**, et sa cause est écrite dans le dépôt depuis l'US10. Le levier inexploité est nommé par
le plan lui-même : on ne part pas d'une intuition mais d'une dette documentée avec son plan de
remboursement.

**Downsides :** l'ordonnancement des angles peut ne pas suffire — le gain est une hypothèse, pas une
mesure. Le repli (motifs originaux) renonce à la reconnaissance immédiate d'un air connu, qui était
l'attrait de l'US10 : on échange « je reconnais Ode à la joie » contre « ça sonne comme une vraie
sonnerie ». Et resserrer la fenêtre fera chuter la convergence avant que le levier ne la remonte : il faut
accepter une phase où le générateur échoue plus souvent.

**Confidence :** 85 %

**Complexity :** Medium

---

### <a id="2"></a>2. Le clavier par delta sur objets adressables

**Description :** `Tab` cycle les objets de scène — ils ont déjà des identifiants —, les flèches
appliquent un **delta** sur leur géométrie et jamais une position absolue. Une couche d'éléments DOM
invisibles en miroir, un par objet, synchronisée bidirectionnellement avec la sélection dans le canvas,
porte le focus, l'`aria-label` (nature + note + division) et l'activation. Chaque arrivée de focus **joue
la note** de la barre : le son est déjà l'identité de l'objet, on ne double rien.

**Axe :** `qui-peut-jouer`

**Base :** `direct:` `main.ts:1312-1317` — seul gestionnaire `keydown` de tout le fichier, l'annulation
uniquement, et aucun `tabindex` sur la toile ; `main.ts:503-506` — le patron `aria-live` existe déjà pour
l'indice ; `clock.ts:61-71` — le principe « la valeur suit le déplacement, jamais la position absolue »,
payé à l'US16. `external:` Figma, « Building Accessibility Into a Canvas-Based Product » (synchronisation
bidirectionnelle sélection↔focus + éléments DOM synthétiques miroir) ; html-in-canvas.dev.

**Rationale :** c'est le seul manque du produit qui **exclut des gens** au lieu de limiter une fonction, et
il traîne depuis l'US6 faute d'un modèle. Le modèle existe maintenant : quatre cadres d'idéation sur cinq
y ont convergé indépendamment, et le patron est documenté par un produit canvas-first. Le principe
delta-plutôt-qu'absolu a déjà été payé une fois au pointeur — le porter au clavier ne le réinvente pas.

**Downsides :** un miroir DOM crée un second endroit où l'état est représenté, ce qui frotte contre
« aucun état caché » — il faut qu'il reste un **reflet dérivé** et jamais une source de vérité. Et le
modèle de focus est un vrai morceau : ordre de parcours stable, entrée et sortie de la toile, ce que
`Échap` fait, comment on crée une barre sans pointeur.

**Confidence :** 90 %

**Complexity :** High

---

### <a id="3"></a>3. Un invariant par type d'objet, pas un compteur par bug

**Description :** `barsOutOfBounds` et `barsUnderHud` n'existent que parce qu'un bug précis les a exigés
après coup. Généraliser avant le prochain type d'objet : un contrat d'invariants systématique — bornes,
comptage, cohérence géométrie↔état — exposé pour **tout** objet de scène, plus un utilitaire de sonde de
zone réutilisable dans le harnais, pour que la prochaine US à effet visuel n'ait pas à réinventer une
sonde correcte.

**Axe :** `ce-qui-tient`

**Base :** `direct:` `main.ts:1587-1747` (`barsOutOfBounds`, `barsUnderHud`, `countOutOfBounds`,
`countUnderHud`), `main.ts:1277` (« exactement ce que `barsOutOfBounds` existe pour interdire ») ; les
learnings sur la sonde à un seul point, qui a laissé passer un trait deux fois trop fin qu'il suffisait de
déplacer.

**Rationale :** huit des onze défauts des trois dernières US étaient dans les preuves. Ce n'est pas un
problème de discipline — les règles sont écrites et relues — mais de **structure** : chaque compteur
naît d'un incident au lieu d'exister par construction. Généraliser fait baisser mécaniquement le poste de
coût le plus cher du produit, et sur toutes les US suivantes.

**Downsides :** aucun bénéfice visible par l'utilisateur, donc facile à repousser indéfiniment. Risque de
sur-ingénierie : un contrat d'invariants trop général produit des assertions vraies mais vides, exactement
le défaut qu'il prétend combattre.

**Confidence :** 80 %

**Complexity :** Medium

---

### <a id="4"></a>4. Scène en bandes de gamme

**Description :** la gamme est aujourd'hui une variable **globale** qui réaccorde toutes les barres à la
fois. Découper la toile en deux ou trois bandes verticales, chacune avec sa tonalité ; déplacer une barre
d'une bande à l'autre la retonalise en direct.

**Axe :** `ce-quon-entend`

**Base :** `direct:` `main.ts:122` (`let tuning: Tuning = DEFAULT_TUNING`, unique et globale),
`main.ts:205` (`retuneBars(world.bars, tuning, world.bounds.w)` appliqué à tout).

**Rationale :** c'est le chemin vers l'US15 — « le plus gros gain musical du backlog » — qui **ne se
heurte pas** au principe que STRATEGY.md protège. L'US15 est bloquée parce qu'une tonique mobile ferait
jouer à une même barre des notes différentes selon le moment. Ici c'est la **position** qui module, pas le
temps : une barre donnée sonne toujours la même chose à tout instant, et la géométrie reste la partition.
Vérifié en contexte neuf comme le seul des trois mécanismes rivaux à tenir cette propriété.

**Downsides :** deux ou trois bandes découpent l'espace de dessin, qui est déjà contraint à 375 px de
large — et le produit a déjà payé cher pour récupérer de la place à l'écran (US6). La frontière entre
bandes doit se voir sans ajouter de chrome, et il faut décider ce qu'une barre **à cheval** joue.

**Confidence :** 75 %

**Complexity :** Medium

---

### <a id="5"></a>5. Aperçu fantôme avant lâcher

**Description :** pendant qu'on pose ou déplace une barre, prévisualiser la trajectoire simulée de la
prochaine bille — avant tout engagement. Le geste voit son effet avant de le committer.

**Axe :** `ce-quon-fait`

**Base :** `direct:` `melody.ts:190-223` — le rejeu déterministe depuis l'instant zéro est déjà construit,
il sert au moteur de composition ; `CLAUDE.md:187-189` — « le cœur simulation/audio est pur et
déterministe […] c'est ce qui rend la vérification bon marché ».

**Rationale :** la propriété qui rend la vérification bon marché rend la prévisualisation **gratuite** :
c'est la même fonction, appelée pour l'œil au lieu du test. Le produit possède déjà un simulateur capable
de rejouer une scène depuis zéro et ne l'utilise qu'en coulisse. Et ça sert directement le critère de
succès affiché « on veut recommencer » : la boucle dessiner→écouter→ajuster se raccourcit à
dessiner→**voir**→ajuster.

**Downsides :** un rejeu complet par frame de glissement peut coûter cher — le budget mesuré à l'US10 est
de 60 ms médian et 327 ms au pire cas pour une composition, donc il faudra une version tronquée. Et
afficher une trajectoire prédite qui diverge ensuite du réel serait pire que rien : le chaos du système de
rebonds est documenté (une reprise n'est pas identique au bit près).

**Confidence :** 70 %

**Complexity :** Medium

---

### <a id="6"></a>6. Le rythme comme degré de liberté physique

**Description :** plutôt que de chercher un angle qui satisfasse à la fois la hauteur et le timing — ce
que le code démontre insoluble —, donner à une nature de barre un effet **temporel** contrôlé : un nombre
de rebonds imposé avant de relâcher la bille. Le placement recouvre alors une dimension de plus.

**Axe :** `ce-quon-entend`

**Base :** `direct:` `melody.ts:18-20` — « la rythmique exacte rend le problème insoluble (la durée fige
le point d'impact, donc la recherche n'a plus qu'un angle pour satisfaire toute la suite) » ; `nature.ts`
— les natures altèrent déjà la physique de façon déterministe (restitution du trampoline, absence de
l'éphémère).

**Rationale :** attaque la cause racine nommée par le code lui-même, et par un autre chemin que l'idée n°1
— là où celle-ci dépense un levier de recherche, celle-ci **change le problème** en ajoutant une variable
libre. Les deux composent : un degré de liberté de plus rend l'arbitrage de l'idée n°1 moins tendu.

**Downsides :** c'est la proposition qui frotte le plus contre « pas un DAW » — un nombre de rebonds
imposé commence à ressembler à une durée écrite dans la partition. Et une quatrième nature de barre se
paie sur la lisibilité : `nature.ts:5-6` prévient que « chacune ajoutée est un rendu supplémentaire à
distinguer d'un coup d'œil sur une scène de quinze barres ».

**Confidence :** 65 %

**Complexity :** High

---

### <a id="7"></a>7. Scènes superposées : recevoir devient composer

**Description :** un lien reçu n'écrase plus la scène en cours. Un bouton « superposer » ajoute les barres
reçues aux siennes, dans une couleur distincte, jusqu'au plafond existant — un duo asynchrone sans
serveur commun.

**Axe :** `ce-qui-circule`

**Base :** `direct:` `share.ts:38` (`MAX_BARS = 120` existe déjà comme plafond ; fusionner deux payloads
est une opération locale sur des tableaux, pas un nouveau format). `external:` l'art antérieur montre que
les jouets qui circulent le font par la coprésence (Plink) ou le vote (Incredibox) — deux mécanismes qui
exigent un serveur ; la superposition est le seul qui n'en demande pas.

**Rationale :** le partage actuel est un remplacement un-pour-un : recevoir un lien est un acte de
**lecture**. La superposition en fait un acte de **composition**, ce qui est la seule façon de fermer une
boucle sociale sous la contrainte « aucun backend ». Aucun art antérieur relevé ne le fait.

**Downsides :** deux scènes superposées peuvent produire une bouillie sonore — rien ne garantit que les
deux moitiés s'accordent, surtout si les gammes diffèrent. Et il faut décider ce que devient le lien après
superposition : la scène fusionnée est-elle repartageable, et si oui, sous quelle filiation.

**Confidence :** 70 %

**Complexity :** Medium

## Ce qui a été écarté

| # | Idée | Raison |
|---|------|--------|
| 1 | Cible mélodique ouverte — le joueur saisit son motif | **Base réfutée** : le « 4 notes sur 11 au mieux » cité vient de la sonde 2 (reprise depuis un état sauvegardé), défaut corrigé ensuite par le rejeu depuis zéro ; l'architecture finale mesure 19/20 |
| 2 | Barre transpositrice (degré relatif à l'accord courant) | La base `reasoned:` **reformule l'objection au lieu de la désamorcer** : un degré relatif à un accord mobile signifie bien qu'une barre joue des notes différentes selon le moment |
| 3 | Prouver que le motif boucle (fermer G5 de l'US7) | Base directe solide et critère réellement « non fait », mais le bénéfice annoncé — ancrer l'US15 — est une extrapolation, pas une preuve. À reprendre quand l'US15 sera décidée |
| 4 | Gamme portée par la bille (chaque point de lâcher la sienne) | Doublon plus faible de l'idée n°4 : dépend d'un état moins visible (quel point de lâcher a produit quelle bille), proche de la régression fantôme de l'US11 |
| 5 | Canon à lâchers décalés | Ne répond pas au diagnostic : canoniser un incipit de 4 notes déjà jugé non reconnaissable ne le rend pas reconnaissable |
| 6 | L'angle module le timbre | Base directe exacte et idée séduisante, mais recouvre l'espace expressif sans traiter aucun problème constaté — en dessous des sept retenues à valeur égale de coût |
| 7 | Composition de fond sur huit heures | Base `external:` seule (Bloom), analogie lâche, hors des problèmes constatés du backlog |
| 8 | Une seule barre, graduée | `reasoned:` seul ; « extension directe » surestime le saut entre une nature par barre et une physique variant le long d'une barre |
| 9 | Un trait, une phrase (tracé segmenté en barres) | **Citation fautive** : `input.ts:11` est le docstring de `LONG_PRESS_MS`, pas la définition du geste de création |
| 10 | Le réglage à la hausse (crans de gamme visibles au glissement) | Solide et bon marché, mais recouvert par l'idée n°5, qui donne le même retour au geste en montrant directement le résultat |
| 11 | Fredonner pour poser | Solide, mais une entrée micro pose une question de permission et de bruit ambiant que rien dans le produit n'a encore traitée |
| 12 | Inspecteur furtif au doigt | Solide et utile, mais l'appui long est déjà pris par la roue de nature — le geste entrerait en conflit avec l'US16 |
| 13 | Une seule grammaire de geste : roue ou rail | Solide, mais c'est une règle de méthode, pas un produit : sa place est dans `CLAUDE.md`, pas dans le backlog |
| 14 | Usure de barre généralisée | Solide, mais recouvre partiellement l'idée n°5 et se paie sur la lisibilité déjà défendue par `nature.ts:5-6` |
| 15 | Devine l'air (le jeu joue, le joueur reproduit) | Solide et élégant, mais suppose que l'air soit reconnaissable — donc **dépend** de l'idée n°1 |
| 16 | Pas de dessin : on ne fait que trier | Solide comme expérience, mais c'est un test produit, pas une direction : à garder comme sonde d'une demi-journée |
| 17 | Le balayage qui raconte la scène | Base mince ; ne démontre pas qu'un balayage soit un bon geste d'orientation |
| 18 | Sans écran : la gravité au poignet | `reasoned:` seul, plus ambitieux que ce que sa base établit |
| 19 | Ce qui a changé le dit tout seul (phrase de diff) | Solide et bon marché, mais l'idée n°7 traite le même axe plus profondément — à reprendre comme complément |
| 20 | Réception à l'aveugle (son d'abord, image au tap) | Base générique (« US5/US11 existent »), aucune ligne précise |
| 21 | Le lien qui garde sa filiation | `share.ts:26-33` parle de compatibilité de **format**, pas de filiation ; l'analogie stemmatique dépasse la citation |
| 22 | Deux téléphones, une scène, sans serveur | N'adresse pas le vrai problème : deux horloges système désynchronisées sans aucun échange après le chargement |
| 23 | Vignette de prévisualisation près du lien | Solide et respecte « pas de vidéo », mais gain marginal face à l'idée n°7 sur le même axe |
| 24 | Scène-graine à 20 caractères | Solide, mais résout un problème non constaté : rien ne montre que 161 caractères gênent le partage |
| 25 | La preuve regardée devient scénario | Solide, mais recouvert par l'idée n°3, qui attaque la même dette par sa structure plutôt que par un automatisme |
| 26 | Corpus de liens historiques + budget d'octets | Solide, et à faire — mais c'est une tâche d'hygiène d'une heure, pas une direction de backlog |
| 27 | Le vrai GPU ou rien | Solide, même remarque : à intégrer au harnais, pas à arbitrer comme direction |
| 28 | Garantie par construction plutôt que détection | Le saut n'est pas montré : une garantie de groupe de permutations suppose un séquenceur discret, pas une physique de collisions émergente |
| 29 | Mode nappe au-delà du seuil | `MAX_BARS` est une troncature, pas un « changement de régime » — l'analogie ne tient pas |
| 30 | HUD à zéro | Solide et cohérent avec la trajectoire US6→US16→US17, mais retire la découvrabilité passive sans qu'aucun constat ne la montre nuisible |
