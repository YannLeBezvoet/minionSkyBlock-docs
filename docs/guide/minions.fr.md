# Guide des Minions

Les Minions sont des automates qui génèrent des ressources automatiquement, toutes les quelques secondes. Vous n'avez rien à faire : laissez-les travailler pendant que vous vous occupez d'autre chose.

## Craft

Les recettes se font sur une **table de craft standard** (grille 9 cases). La forme est toujours la même :

```
M M M
M C M
M M M
```

- **M** = 8× le matériau principal
- **C** = **torche de redstone** pour le Tier I / **bloc de redstone** pour le Tier II

Le matériau suit une logique de progression :

- **Tier I** : forme transformée/fondue (lingot, poudre, objet récolté)
- **Tier II** : forme en bloc (bloc de fer, bloc de charbon, botte de foin…)

| Minion | Matériau T1 (×8) | Matériau T2 (×8) |
|---|---|---|
| Cobblestone | Cobblestone | Pierre |
| Chêne | Planches de chêne | Bûche de chêne |
| Épicéa | Planches d'épicéa | Bûche d'épicéa |
| Bouleau | Planches de bouleau | Bûche de bouleau |
| Jungle | Planches de jungle | Bûche de jungle |
| Acacia | Planches d'acacia | Bûche d'acacia |
| Chêne noir | Planches de chêne noir | Bûche de chêne noir |
| Mangrove | Planches de mangrove | Bûche de mangrove |
| Cerisier | Planches de cerisier | Bûche de cerisier |
| Chêne pâle | Planches de chêne pâle | Bûche de chêne pâle |
| Blé | Blé | Botte de foin |
| Fer | Lingot de fer | Bloc de fer |
| Terre | Terre | Boue |
| Charbon | Charbon | Bloc de charbon |
| Cuivre | Lingot de cuivre | Bloc de cuivre |
| Or | Lingot d'or | Bloc d'or |
| Redstone | Redstone | Bloc de redstone (×9) |
| Lapis | Lapis-lazuli | Bloc de lapis |
| Diamant | Diamant | Bloc de diamant |
| Émeraude | Émeraude | Bloc d'émeraude |
| Sable | Sable | Verre |
| Gravier | Gravier | Silex |
| Quartz | Quartz | Bloc de quartz |
| Obsidienne | Obsidienne | Obsidienne ardente |
| Glace | Glace | Glace compacte |

Exemple avec le craft du Minion Chêne, Tier I (torche de redstone) et Tier II (bloc de redstone) :

![Craft du Minion Chêne Tier I](../img/oak_t1.png)
![Craft du Minion Chêne Tier II](../img/oak_t2.png)

!!! tip "Résultat du craft"
    Le résultat est un objet spécial avec un nom coloré et un effet d'enchantement — c'est votre Minion, prêt à être placé.

## Placement

**Clic droit** avec le Minion en main pour le **placer** sur votre île. Un petit porte-armure apparaît avec son outil en main : il se met au travail immédiatement, face à la direction cardinale (Nord/Sud/Est/Ouest) que vous regardiez au moment du placement.

!!! note "Un Minion par bloc"
    Si vous êtes sur le même bloc qu'un Minion déjà placé, le placement est annulé et l'objet Minion vous est rendu — les Minions ne peuvent plus se superposer.

### Minions décorés

Chaque Minion porte un ensemble d'armure thématique :

- **Cuivre, Fer, Or, Diamant** portent leur armure vanilla assortie (cuivre/fer/or/diamant) ; le Tier II porte en plus une **garniture Flow en redstone** — un ornement tourbillonnant — sur chaque pièce.
- **Obsidienne** (le Minion le plus coûteux) porte une armure complète en **Netherite** ; le Tier II obtient aussi la garniture Flow.
- **Cobblestone, Terre, Chêne, Épicéa, Bouleau, Jungle, Acacia, Chêne noir, Mangrove, Cerisier, Chêne pâle, Blé, Charbon, Redstone, Lapis, Émeraude, Sable, Gravier, Quartz, Glace** portent une armure en cuir teintée dans la couleur de leur bloc, avec une teinte plus claire au Tier II.

!!! tip "Étiquettes de nom"
    Le nom d'un Minion est masqué par défaut pour garder une vue dégagée une fois que vous en avez plusieurs. **Accroupissez-vous (Shift)** près d'un Minion pour révéler son nom.

## Fonctionnement

- S'il n'y a **pas de coffre** à côté, le Minion dépose les blocs récoltés directement autour de lui (à ramasser à la main).
- S'il y a **un coffre adjacent** (dans les 4 directions cardinales ou les 4 diagonales, au même niveau Y), le Minion dépose automatiquement ses ressources dedans. Quand le coffre est plein, les objets tombent au sol.

## Récupérer un Minion

**Clic gauche** sur le porte-armure pour **récupérer** le Minion. Vous récupérez l'objet Minion dans votre inventaire, prêt à être replacé ailleurs.

## Tiers

Chaque Minion existe en **Tier I** et **Tier II**. Le Tier II est plus rapide et possède un meilleur outil.

| Minion | Intervalle T1 | Intervalle T2 |
|---|---|---|
| Cobblestone | 15 ticks | 8 ticks |
| Chêne | 20 ticks | 10 ticks |
| Épicéa | 20 ticks | 10 ticks |
| Bouleau | 20 ticks | 10 ticks |
| Jungle | 20 ticks | 10 ticks |
| Acacia | 20 ticks | 10 ticks |
| Chêne noir | 20 ticks | 10 ticks |
| Mangrove | 20 ticks | 10 ticks |
| Cerisier | 20 ticks | 10 ticks |
| Chêne pâle | 20 ticks | 10 ticks |
| Blé | 20 ticks | 10 ticks |
| Fer | 60 ticks | 30 ticks |
| Terre | 10 ticks | 5 ticks |
| Charbon | 30 ticks | 15 ticks |
| Cuivre | 40 ticks | 20 ticks |
| Or | 60 ticks | 30 ticks |
| Redstone | 45 ticks | 22 ticks |
| Lapis | 45 ticks | 22 ticks |
| Diamant | 120 ticks | 60 ticks |
| Émeraude | 120 ticks | 60 ticks |
| Sable | 10 ticks | 5 ticks |
| Gravier | 10 ticks | 5 ticks |
| Quartz | 50 ticks | 25 ticks |
| Obsidienne | 180 ticks | 90 ticks |
| Glace | 10 ticks | 5 ticks |

Pour fabriquer un Tier II, remplacez la torche de redstone par un **bloc de redstone** et les matériaux par leur forme en bloc.

## Progression suggérée

1. **Minion Cobblestone T1** en premier — recette peu coûteuse (8 cobblestone + torche de redstone)
2. Continuez à couper votre arbre et miner à la main pendant qu'il travaille, pour accumuler de quoi faire vos prochains Minions
3. **Minion Blé T1** — craftez avec 8 blé + torche de redstone, vous nourrit et stocke pour un futur Minion Blé T2
4. **Minion Bois T1** pour l'arbre que vous avez (Chêne, Épicéa, Bouleau, Jungle, Acacia, Chêne noir, Mangrove, Cerisier, Chêne pâle — tous fonctionnent pareil) — planches au lieu de bûches pour le T1
5. Améliorez vos premiers Minions en **T2** (matériaux en bloc + bloc de redstone)
6. Placez des **coffres** à côté de vos Minions pour une collecte automatique sans intervention

!!! warning "Minions de minerai"
    Les Minions Charbon/Cuivre/Fer/Or/Redstone/Lapis/Diamant/Émeraude/Sable/Gravier/Quartz/Obsidienne nécessitent que leurs matériaux bruts soient récoltés à la main d'abord — voir la **[Dimension minière](mining-dimension.md)** pour savoir où les trouver.
