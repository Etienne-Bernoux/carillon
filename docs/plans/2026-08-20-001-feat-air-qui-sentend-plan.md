---
artifact_contract: ce-unified-plan/v1
artifact_readiness: requirements-only
product_contract_source: ce-brainstorm
date: 2026-08-20
topic: air-qui-sentend
---

# L'air qui s'entend - Plan

## Goal Capsule

**Objectif.** Faire que l'air joué par « Scène surprise » soit **reconnaissable à l'oreille** — verdict
qu'Etienne a rendu négatif le 2026-08-04 : « pas assez de notes et rythme pas bon ».

**Autorité produit.** Le juge est l'oreille d'Etienne, pas une métrique. Les mesures de ce plan servent à
savoir *si on a le droit d'espérer* que ça sonne mieux ; elles ne remplacent pas l'écoute.

**Blocages ouverts.** Aucun. Les trois arbitrages qui restaient ont été tranchés ici (§ Décisions), en
autonomie et avec leur raison.

**Hors périmètre actif.** L'US19 (les lanceurs) et l'US14 (le clavier) ne sont pas touchées.

---

## Contrat produit

### Le problème, et pourquoi il n'est pas là où on croyait

Le verdict porte deux reproches. Les deux ont une cause vérifiée dans le code, et **aucune n'est un
bug** : ce sont des concessions consignées.

Le plan de l'US10 (`docs/plans/2026-07-29-002-feat-air-connu-plan.md:127`) écrit :

> « Le taux de convergence sous fenêtre rythmique est trop bas (**1 sur 40** mesuré). Trois leviers non
> encore essayés : élargir la fenêtre, faire varier la durée de temps par tentative, et ordonner le
> parcours des angles au lieu de le balayer. Si aucun ne suffit, **l'incipit se raccourcit — c'est la
> variable d'ajustement, pas le contrat**. »

Deux des trois leviers ont été dépensés (élargir la fenêtre ; `secondsPerBeat` varie par tentative,
`melody.ts:265`), et la variable d'ajustement a été consommée aussi. Résultat mesurable aujourd'hui :

| Concession | État constaté | Effet à l'oreille |
|---|---|---|
| Incipits raccourcis | 5, 4, 7, 4 notes — quand `melody.ts:39-41` énonce qu'« il en faut cinq à huit » | « pas assez de notes » |
| Fenêtre de rythme élargie | `floor = intended × 0.55`, `ceiling = intended × 1.9` (`melody.ts:300-302`) — rapport **3,45** | « rythme pas bon » |

### La cause racine fine, trouvée en écrivant ce plan

Le troisième levier — « ordonner le parcours des angles » — **n'existe pas tel que le plan le décrit** :
les 99 candidats (`ANGLE_STEPS = 11` × `FLIGHT_STEPS = 9`) sont **tous générés puis triés par score**
(`melody.ts:356`) avant que les cinq meilleurs soient rejoués. Changer l'ordre de génération ne
changerait donc rien au résultat.

Le vrai levier est dans la **fonction de score** (`melody.ts:348`) :

```
score = room − |gap − intended| × 300
```

`room` est une distance **en pixels** — la place restante pour la bille, plusieurs centaines d'unités sur
une scène de 1280×800. La pénalité rythmique, elle, vaut au pire `0,36 s × 300 ≈ 108`. **`room` domine
donc régulièrement la pénalité de rythme** : un candidat mal placé rythmiquement mais qui laisse la bille
au large est préféré à un candidat juste mais serré. C'est cela qui produit le rythme faux, et ce n'est
la faute d'aucune des deux concessions.

C'est une bonne nouvelle : **rééquilibrer deux poids ne coûte pas une milliseconde**, alors qu'élargir la
grille en coûterait — le budget est déjà à 327 ms de pire cas sur les 350 ms du critère SC2.

### Décisions tranchées

**D1 — On attaque le score avant de toucher au catalogue.** Le score est le seul levier gratuit ; la
grille et le nombre de tentatives se paient sur un budget presque saturé. Et un score mieux réglé rend la
recherche *plus* efficace, donc libère du budget pour la suite au lieu d'en consommer.

**D2 — Le rythme se juge en valeur relative, pas en secondes.** Aujourd'hui la pénalité est absolue
(`|gap − intended| × 300`), donc un écart de 0,1 s pèse pareil sur une note longue et sur une note
courte — alors qu'à l'oreille, 0,1 s sur une croche est une faute et sur une blanche un détail. La
pénalité doit porter sur le **rapport** `gap / intended`, pas sur la différence.

**D3 — La fenêtre se resserre, mais après le score.** Resserrer d'abord ferait chuter la convergence sans
qu'on sache si le score l'aurait sauvée. Ordre imposé : mesurer, régler le score, remesurer, puis
resserrer autant que la convergence le permet.

**D4 — Les incipits remontent en dernier, et seulement avec le budget dégagé.** C'est la concession la
plus visible, donc la plus tentante à corriger en premier — et c'est un piège : rallonger l'incipit avant
d'avoir gagné de la convergence garantit l'échec, puisque chaque note ajoutée multiplie la difficulté de
la recherche.

**D5 — Repli assumé, pas honteux.** Si après tout cela la convergence interdit les 5-8 notes, on ne
raccourcit pas une troisième fois : on **change de cible**, avec des motifs originaux courts conçus pour
la contrainte (façon Westminster Quarters — 4 notes permutées sur 4 phrases). On échange « je reconnais
Ode à la joie » contre « ça sonne comme une vraie sonnerie ». C'est Etienne qui tranchera ce repli **à
l'oreille**, pas une mesure.

### Exigences

**R1 — La pénalité de rythme domine le confort géométrique.** Entre deux candidats, celui dont la durée
est plus juste doit gagner, sauf si l'autre est le seul à laisser la scène jouable. Aujourd'hui l'inverse
se produit régulièrement.

**R2 — La pénalité est relative à la durée voulue.** Un même écart relatif pèse le même poids sur une
note courte et sur une note longue.

**R3 — La justesse rythmique est mesurée, pas supposée.** Le générateur expose l'écart rythmique obtenu
(rapport `gap / intended` par note), afin qu'on puisse comparer avant/après autrement qu'à l'oreille.
C'est la mesure qui dit si on a **le droit d'espérer** un progrès — l'oreille tranche ensuite.

**R4 — La convergence ne régresse pas sous le seuil contractuel.** `melody.test.ts` exige ≥ 50 % des
graines ; le mesuré était 19/20. Toute étape qui passe sous 50 % est annulée, pas négociée.

**R5 — Le budget de temps est tenu.** SC2 de l'US10 : 350 ms, avec un pire cas mesuré à 327 ms. Aucune
étape ne doit le dépasser — c'est ce qui interdit d'élargir la grille comme premier réflexe.

**R6 — Les incipits atteignent 5 à 8 notes**, le seuil que `melody.ts:39-41` énonce lui-même — ou bien la
décision D5 s'applique et le catalogue change de nature.

**R7 — Aucun lien déjà émis ne casse.** Le catalogue des airs n'entre pas dans le format de partage (une
scène partagée porte des barres, pas un identifiant d'air), donc le risque est faible — **à vérifier**
avant de toucher au catalogue.

### Critères d'acceptation

| # | Critère | Comment on le sait |
|---|---|---|
| A1 | L'écart rythmique médian diminue, à convergence égale ou meilleure | Mesure R3, avant/après, sur les mêmes graines |
| A2 | La convergence reste ≥ 50 % des graines | `melody.test.ts` |
| A3 | La génération tient dans 350 ms | Mesure du pire cas, comme à l'US10 |
| A4 | Chaque air du catalogue compte 5 à 8 notes | Test pur sur `MELODIES` |
| A5 | **Etienne reconnaît l'air à l'écoute** | Son oreille. Aucune mesure ne remplace ce critère |
| A6 | Aucune régression | `pnpm check` (328 tests) et les 19 scénarios du harnais |

A5 est le seul critère qui compte vraiment ; les cinq autres disent seulement qu'on a le droit de le lui
soumettre.

### Ordre imposé

1. **Mesurer d'abord** (R3) : sans chiffre de départ, aucun « c'est mieux » ne sera défendable.
2. **Régler le score** (R1, R2) — gratuit en temps de calcul.
3. **Remesurer** : convergence et écart rythmique.
4. **Resserrer la fenêtre** (D3) autant que la convergence le permet.
5. **Rallonger les incipits** (R6) avec le budget dégagé — ou appliquer D5.
6. **Faire écouter** (A5).

Chaque étape est annulable seule. Si l'étape 2 ne donne rien, on le saura avant d'avoir touché au
catalogue.

### Risques

- **Le score rééquilibré peut faire chuter la convergence.** `room` n'est pas décoratif : il évite les
  culs-de-sac géométriques. Le baisser trop enferme la bille. R4 est le garde-fou.
- **La mesure d'écart rythmique peut être creuse.** Piège déjà payé plusieurs fois dans ce dépôt : une
  moyenne d'écarts peut rester basse alors qu'une note sur quatre est franchement fausse — et c'est
  l'unique note fausse que l'oreille entend. La mesure doit exposer le **pire** écart, pas seulement le
  médian.
- **L'oreille peut recaler encore.** Rien ne garantit que la justesse rythmique soit ce qui manquait ; le
  reproche « pas assez de notes » pointe peut-être une cause plus forte. D'où l'ordre imposé, qui produit
  une mesure avant chaque engagement.

### Questions restées ouvertes

1. **Combien d'écart rythmique s'entend ?** Personne ne le sait. Une écoute comparative (même air, écart
   contrôlé) le dirait — mais c'est une expérience, pas une exigence.
2. **Le repli D5 est-il acceptable pour Etienne ?** Composer des motifs originaux renonce à la
   reconnaissance immédiate. Question d'oreille et de goût, à lui.

---

## Comment ce travail s'inscrit

Cette US corrige l'US10, dont elle rembourse une dette explicitement consignée. Elle ne touche ni l'US19
(les lanceurs, signalée le 2026-08-20 et non traitée), ni l'US14 (le clavier), ni l'US15 (l'harmonie qui
avance) — cette dernière ayant son propre chemin identifié par l'idéation du 2026-08-05 (les bandes de
gamme, qui modulent par la **position** et non par le temps, seul mécanisme des trois candidats à
préserver « la géométrie *est* la partition »).
