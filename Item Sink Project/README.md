# OSRS Item Sink Analysis

> **Currently Dead Project.** I might come back to this but I would look at the changes tax made to the game over the item sink, probably this would be in combination

Tracking how Old School RuneScape Item Sink using Grand Exchange data and wiki revision history

> **Work in progress.** Most of this repository is raw data and notebooks.


## Items Covered
So far I have been able to grab a timeline for each item found here: 

[Items in Sink History Notebook](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/blob/main/Item%20Sink%20Project/Historical%20Sink%20Items%20Wiki.ipynb)

[Items in Sink History Table](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/blob/main/Item%20Sink%20Project/Items%20in%20Sink%20Hist.png)

I have also started to look at how the Item Sink affected the price and volume for each item here:

[Item Sink Price/Volume Notebook](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/blob/main/Item%20Sink%20Project/ItemSinkData.ipynb)

[Item Sink Price/Volume Graphs](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/tree/main/Item%20Sink%20Project/Price%20and%20Volume%20Graphs)

## Methods

- **Python** with `requests` for API calls and `pandas` for cleaning and analysis
- Data from the Reldo Wiki Archive
- Prices plotted on line graphs with indicator for game updates
- Eventually there will be one color per item for easy comparison

## Findings

So far I have found that some items drastically went up in price after they were included in the sink, while others stayed the same. There were a few cases where the item price skyrocketed and that is unlikely to be because of the Item Sink, however there are some items whose price change closely matches the reduction in trade volume which might be indicative of the item sink leading to price increase.


## List of Items

| # | Item |
|---|---|
| 1 | Ancestral hat |
| 2 | Ancestral robe top |
| 3 | Ancestral robe bottom |
| 4 | Dinh's bulwark |
| 5 | Elder maul |
| 6 | Kodai wand |
| 7 | Prayer scrolls (Arcane, Dexterous) |
| 8 | Twisted buckler |
| 9 | Twisted bow |
| 10 | Avernic defender hilt |
| 11 | Sanguinesti staff |
| 12 | Scythe of Vitur |
| 13 | Elidinis' ward |
| 14 | Lightbearer |
| 15 | Masori mask (f) |
| 16 | Masori body (f) |
| 17 | Masori chaps (f) |
| 18 | Osmumten's fang |
| 19 | Tumeken's shadow |
| 20 | Archers ring |
| 21 | Berserker ring |
| 22 | Armadyl armour |
| 23 | Bandos armour (except Bandos boots) |
| 24 | Godswords (Ancient, Armadyl, Bandos, Saradomin, Zamorak) |
| 25 | Torva full helm |
| 26 | Torva platebody |
| 27 | Torva platelegs |
| 28 | Zamorakian spear |
| 29 | Zaryte crossbow |
| 30 | Zaryte vambraces |
| 31 | Inquisitor's armour |
| 32 | Inquisitor's mace |
| 33 | Nightmare staff and eldritch, harmonised, and volatile orbs |
| 34 | Abyssal bludgeon |
| 35 | Dark bow |
| 36 | Dragon hunter lance |
| 37 | Occult necklace |
| 38 | Smoke battlestaff |
| 39 | Trident of the seas (uncharged only) |
| 40 | Uncut zenyte and cut zenyte |
| 41 | Amulet of torture |
| 42 | Necklace of anguish |
| 43 | Ring of suffering |
| 44 | Tormented bracelet |
| 45 | Arcane and spectral spirit shields |
| 46 | Burning claws |
| 47 | Dragon pickaxe |
| 48 | Dragon warhammer |
| 49 | Toxic blowpipe |
