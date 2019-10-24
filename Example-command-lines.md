## A simple deck of cards with no backs, printed at home on A4 paper, to be cut by hand

**printathome.py MyDeckName --topedge --leftedge --cutlines --paper=A4**

## Folded (front & back) cards that will be trimmed with an automatic cutter

**printathome.py MyDeckName --nooverlap --distribute --flipbackx**

## Cards that will be printed double-sided and cut by hand

**printathome.py MyDeckName --backs --cutlines**

## Cards that will be printed on real card-stock (example includes BoardGamesMaker Poker sizing)

**printathome.py MyDeckName --backs --stretchtofit --paperwidth=822 --paperheight=1122 --units=px**

## Standees to be used in RPG or table-top games

**printathome.py Standees --flipbacksy --cutlines --topedge --leftedge**
