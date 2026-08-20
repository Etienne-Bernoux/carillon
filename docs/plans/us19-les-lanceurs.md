# US19 — Les lanceurs : réparer, puis rendre modifiables

> Statut : **constat, non commencé** · Signalé par Etienne le 2026-08-20 : « les lanceurs de billes sont
> buggés et j'aimerais pouvoir modifier leur type une fois posé »

## Ce que le produit appelle « lanceur »

Deux entités distinctes, créées par deux gestes différents, et **jamais convertibles l'une en l'autre** :

| | Point de lâcher (`Dropper`) | Source périodique (`Emitter`) |
|---|---|---|
| Créé par | un **tap** sur le vide | un **appui long** sur le vide |
| Champs | `{ id, pos, hue }` | `{ id, pos, divisionIndex, nextAt, hue }` |
| Comportement | rend **une** bille, qui revient quand elle sort | émet **périodiquement**, sur la grille |
| Réglable après coup | rien | la division, par sa roue (US17) |

Un point de lâcher n'a donc **aucun réglage** : son type est décidé par le geste qui l'a créé, et
définitivement.

## Deux défauts prouvés par lecture du code

Ces deux constats sont établis par lecture, pas par reproduction à l'écran — la reproduction reste à
faire, et le symptôme exact vu par Etienne reste à confirmer (question ouverte ci-dessous).

### D1 — Aucun plafond côté scène, mais une troncature silencieuse dans le lien

`addDropper` (`src/core/physics.ts:171-179`) et `addEmitter` (`src/core/emitter.ts:38-54`) acceptent un
nombre **illimité** de lanceurs. Or le format de partage en plafonne **16 de chaque** :

```ts
const MAX_EMITTERS = 16   // share.ts:39
const MAX_DROPPERS = 16   // share.ts:52
const droppers = scene.droppers.slice(0, MAX_DROPPERS)   // share.ts:185 — tronque en SILENCE
```

Au-delà de 16, le lien perd des lanceurs **sans un mot**. C'est la classe de défaut que l'US11 avait
corrigée pour les billes (« une scène partagée perdait ses billes, donc un air composé arrivait
silencieux ») revenue par une autre porte. À rapprocher de la ligne 242-243, où le **décodage** refuse
franchement au-delà du plafond (`return null`) : l'écriture est laxiste là où la lecture est stricte.

### D2 — Les lanceurs s'empilent, et les empilés sont irrécupérables

`dropBall` (`src/main.ts:220-228`) appelle `addDropper` **à chaque tap**, sans jamais vérifier s'il en
existe déjà un au même endroit. Cinq taps au même pixel créent cinq points de lâcher superposés. Le test
de proximité (`hitTestWorld`) rend le **plus proche** : un seul est donc attrapable, déplaçable et
supprimable, tandis que les autres continuent de renvoyer des billes indéfiniment.

C'est de l'**état caché** — ce que `STRATEGY.md` interdit explicitement, et exactement le motif de l'US11 :
« rien ne la montrait, rien ne permettait de la déplacer ni de la supprimer ».

Aggravant : **taper pour écouter une note laisse un lanceur permanent**. Le geste le plus léger du produit
a un effet définitif, alors qu'aucun geste ne dit « je veux juste entendre, sans rien laisser ».

## Ce qu'Etienne demande en plus

Pouvoir **changer le type d'un lanceur une fois posé** — passer d'un point de lâcher à une source
périodique et inversement, sans le supprimer et le refaire.

Le produit a déjà le mécanisme : la **roue de sélection** (US16) sert la nature d'une barre, l'instrument
et, depuis l'US17, la division d'une source. Une roue sur un lanceur listerait « une seule bille » et les
cinq divisions — ce qui, au passage, **supprimerait la distinction entre les deux entités** : un point de
lâcher deviendrait la division « une seule fois » d'un lanceur unique.

C'est une piste de conception, pas une décision : fusionner `Dropper` et `Emitter` touche le format de
partage (v4) et l'histoire des liens déjà émis.

## Questions ouvertes, à trancher avant de coder

1. **Quel symptôme Etienne a-t-il vu ?** L'empilement (D2), la troncature du lien (D1), la scène qui se
   remplit toute seule, ou autre chose. La correction diffère selon la réponse — et rien ne dit que mes
   deux constats couvrent son cas.
2. **Fusionner les deux entités ou juste convertir ?** La fusion est plus propre mais impose un format de
   partage v4 ; la conversion garde deux types et ajoute un geste.
3. **Que devient un lien v3 déjà émis** si les deux entités fusionnent ? Le produit garantit qu'un lien
   ancien reste lisible (`share.ts:26-33`).
