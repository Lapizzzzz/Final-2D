# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
For Milestone 1, I made a room with furniture and platforms. One challenge was making the bookshelves solid so the cat can jump onto them. At first, I only make the tops had colliders. But I wanted the whole bookshelves to block the cat. So I change the colliders to cover the whole bookshelves. And I tested jumping onto them. I also make background decorations separate so they would not block movement. I learned that I need to check how objects look and also how the player would interacts with them.

### Milestone 2
For Milestone 2, I added more food items and an explosion effect. When I tested the game, the cat could kick the items, but there was no explosion or sound. I fixed this by connecting the explosion prefab to the items. I used OnCollisionEnter2D so the effect plays when a kicked item hits something. I learned that I need to tell Unity when to play the effect I want to apply.

#### Week 10 In-Class Activity

![Item rarity breakdown](docs/item-rarity-breakdown.png)

- In class, I used ItemRarity to group food items as Common, Uncommon, or Rare. I also made the game update the matching count when the cat kicks an item.

## Playtesting Reports
### Milestone 1
#### Report 1
Game: https://qingw7.itch.io/final-milestone-1

The gameplay worked well, and I didn’t run into any problems while playing. One small visual issue is that some of the wall tiles don’t line up.

#### Report 2
Game: https://tra1026.itch.io/final2d-0

The scene felt a little empty because there were no platforms or background decorations. I think adding platforms to jump on and some background details would make it more interesting to explore.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)
