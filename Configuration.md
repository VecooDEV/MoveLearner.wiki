### Example main config

```
use-currency: item # Currency type: item, pixelmon, cobblemon, impactor.
item-price-move: pixelmon:rare_candy # The item that will be used as payment.
item-strong-tags: true # Will there be strict compliance testing of items?
hide-already-move: true # Hide already move pokemon?
hm-move: true # Will it be possible to set up this type of attack?
egg-move: true # Will it be possible to set up this type of attack?
level-move-price: 16 # Number of items per attack type.
tm-tr-move-price: 16 # Number of items per attack type.
hm-move-price: 32 # Number of items per attack type.
tutor-move-price: 16 # Number of items per attack type.
transfer-move-price: 16 # Number of items per attack type.
egg-move-price: 32 # Number of items per attack type.
```

### Example gui config

```
localized-name-moves: true
filler-choice-pokemon-u-i: true
filler-choice-moves-u-i: true
filler-sure-u-i: true
information-u-i: true
filler-item: minecraft:white_stained_glass_pane:0
empty-pokemon-item: pixelmon:poke_ball
previous-page-item: minecraft:arrow:0
next-page-item: minecraft:arrow:0
back-item: minecraft:red_stained_glass_pane:0
accept-item: minecraft:lime_stained_glass_pane:0
coming-item: minecraft:paper:0
cancel-item: minecraft:red_stained_glass_pane:0
information-item: minecraft:paper:0
filter-item: minecraft:hopper
search-item: minecraft:compass
select-pokemon-title: Select pokemon
select-move-title: Select move
accept-title: Are you sure?
empty-pokemon-name: '&cEmpty Pokemon'
moves-lore: '&7Moves: '
move-symbol: '&7» '
localized-move-name: ' &7(%move%)'
localized-move-lore: ' &7(%move%)'
previous-page-name: Previous page
next-page-name: Next page
back-name: '&cBack'
accept-name: '&aAccept'
cancel-name: '&cCancel'
type-lore: 'Type: '
power-lore: 'Power: %amount%'
accuracy-lore: 'Accuracy: %amount%'
pp-lore: 'PP: %amount% (%maxAmount%)'
price-lore: 'Price: %amount% %currency%'
price-free-lore: 'Price: free'
information-name: 'Information:'
information-lore: In this menu you can select a Pokemon that will be equipped with any move available to it of your choice.
filter-name: Filter
filter-symbol: '&7» '
search-name: Search
search-lore: Left click - search \nRight click - reset
search-accept-dialogue: Accept
search-lore-dialogue: Enter the first letters or the name of the move to search. Search does not support translatable names.
filter-all: All
filter-level: Level
filter-t-m-t-r: TM/TR
filter-h-m: HM
filter-tutor: Tutor
filter-transfer: Transfer
filter-egg: Egg
item-currency: rare candy
pixelmon-currency: pokedollars
impactor-currency: money
not-valid-currency: '&cType currency - %currency% not supported.'
```

### Example locale config

```
reload: '&e(!) Configs reloaded.'
open-learn: '&e(!) Learn menu opened %player%.'
buy-move: '&e(!) You buy %move% to %pokemon% for %amount% %currency%.'
buy-move-free: '&e(!) You buy %move% to %pokemon% for free.'
error-reload: '&c(!) Reload error, checking console and fixes config.'
not-currency: '&c(!) You need %amount% %currency% to move.'
not-pokemon: '&c(!) The pokemon you selected is not on your team.'
already-move: '&c(!) The pokemon %pokemon% already %move% move.'
not-valid-currency: '&c(!) Type currency - %currency% not supported.'
not-valid-item: '&c(!) The item specified in the configuration is incorrect or does not exist, please inform the administration about it.'
error: '&c(!) Error. Try again.'
item-currency: rare candy
pixelmon-currency: pokedollars
impactor-currency: money

```