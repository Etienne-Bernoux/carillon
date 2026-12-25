# Une concession consignée n'est pas un défaut — et son plan de remboursement est déjà écrit

**Trouvé le** 2026-08-05, pendant l'idéation du backlog. Pas en lisant du code : en lisant un **plan
d'US livrée**.

## Le fait

Le propriétaire juge à l'oreille que l'air composé par « Scène surprise » n'est pas reconnaissable :
« pas assez de notes et rythme pas bon ». Deux reproches, deux causes trouvables en quelques minutes dans
`melody.ts` :

- le catalogue contient des incipits de **4 notes** alors que le fichier lui-même énonce qu'« il en faut
  cinq à huit pour reconnaître un air » (`melody.ts:39-41`, catalogue à 5/4/7/4) ;
- la fenêtre de rythme vaut `floor = intended × 0.55`, `ceiling = intended × 1.9` (`melody.ts:300-302`),
  soit un rapport de **3,45** entre les durées admissibles d'une même note.

À ce stade, la conclusion évidente — et celle que j'ai tirée d'abord, puis annoncée — était :
« incohérence entre le code et sa propre doctrine ». **C'était faux.**

## Ce que disait le plan de l'US, resté fermé

`docs/plans/2026-07-29-002-feat-air-connu-plan.md`, dans les risques, ligne 127 :

> « Le taux de convergence sous fenêtre rythmique est trop bas (**1 sur 40** mesuré). Trois leviers non
> encore essayés : élargir la fenêtre, faire varier la durée de temps par tentative, et ordonner le
> parcours des angles au lieu de le balayer. Si aucun ne suffit, **l'incipit se raccourcit — c'est la
> variable d'ajustement, pas le contrat**. »

Les deux « défauts » sont donc les deux **concessions délibérées** qui ont fait passer la convergence de
1/40 aux 19/20 exigés par le critère de succès. Elles sont écrites, datées, argumentées — et elles ont
sacrifié précisément les deux propriétés que l'oreille a recalées ensuite.

## Pourquoi c'est la bonne nouvelle

Un défaut se répare à l'aveugle. Une concession consignée vient avec **son plan de remboursement** : le
même paragraphe nomme trois leviers de rattrapage. Vérification faite, un seul a été consommé (élargir la
fenêtre — celui qui a produit le symptôme), un autre l'était aussi sans que le plan le dise
(`secondsPerBeat` varie déjà par tentative, `melody.ts:265`), et **le troisième est intact** :
l'ordonnancement du parcours des angles, encore une grille exhaustive triée après coup
(`melody.ts:305-354`, tri ligne 356).

L'US passe donc de « corriger un bug musical, cause inconnue » à « dépenser le levier restant pour
racheter les deux concessions, avec un repli déjà identifié ». Ce n'est pas la même US, ni le même risque.

## La règle

**Devant un défaut jugé à l'usage, lire le plan de l'US qui l'a livré avant de lire son code.** Le code
dit *ce qui est* ; le plan dit *ce qui a été échangé contre quoi, et ce qui restait en réserve*. Un
projet qui écrit ses arbitrages transforme ses dettes en tâches chiffrées — à condition qu'on rouvre les
plans des US **livrées**, ce que personne ne fait spontanément parce qu'ils sont classés « faits ».

Corollaire pour la rédaction des plans : une concession mérite d'être écrite **avec ses leviers de
rattrapage**, même — surtout — quand on ne compte pas s'en servir. C'est ce paragraphe-là qui a rendu
l'US18 traitable neuf jours plus tard.

Corollaire pour la vérification : une entrée de plan peut se périmer. Le même document marque G6
(« aucun écrêtage, rendu hors ligne ») comme « ⏳ non fait » alors que l'US8 l'a livré. Un plan clos n'est
pas relu, donc il ment sans qu'on le sache.

## Voir aussi

- `mutation-survivante-nest-pas-test-faible.md` — même famille : la bonne question n'est pas « qu'est-ce
  qui est cassé » mais « sous quelle condition ces deux choses diffèrent-elles ».
