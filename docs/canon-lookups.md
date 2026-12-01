# Canon lookups

How to check a post's Official Traveller Universe details against canon. Query these with `curl`; they answer in one call what reading wiki pages takes dozens of fetches to find.

## Worlds: travellermap.com sector data

```sh
curl -s 'https://travellermap.com/api/sec?sector=Spinward%20Marches&type=TabDelimited'
```

One row per world, tab-delimited, with a header row. Column 2 is the subsector letter, 3 the hex, 4 the name, 5 the UWP, 7 the remarks, and 8 the zone (`A` amber, `R` red). A hex missing from the data is empty space: a world placed there is invented.

UWP positions: starport, size, atmosphere, hydrographics, population, government, law, then technology level after the dash. Useful remarks: `Ag` agricultural, `De` desert, `An` Ancients site, `Lt` low technology.

The data is Milieu 1105, the default canon year. Set fiction then unless it needs another era; after 1116 the Imperium is in the Rebellion, and after 1130 the Virus years.

## Routes: travellermap.com jump routes

```sh
curl -s 'https://travellermap.com/api/route?start=Spinward%20Marches%203124&end=Spinward%20Marches%202137&jump=2'
```

Returns the worlds on the shortest route at that jump number. The number of jumps is one less than the number of worlds. Each jump takes about a week, so travel time is at least that many weeks.

## Details: Traveller Wiki raw pages

```sh
curl -sL 'https://wiki.travellerrpg.com/index.php?title=Efate_(world)&action=raw'
```

Returns the wikitext, which carries a world's climate, culture, history, and Ancients sites. A name several worlds share returns a disambiguation page listing titles such as `Sorel_(SM_2137)_(world)`; fetch that title instead. The wiki cites its sources by edition, so check whether a fact is from the 1977 books or from later ones (Traveller5 especially).
