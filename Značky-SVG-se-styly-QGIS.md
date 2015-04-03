# Značky SVG se styly QGIS
Jestliže chceme vytvořit značku SVG, kterou budeme přebarvovat pomocí editoru QGIS, je nutné do ní vložit příslušné poznámky tak, aby QGIS věděl, které parametry chceme ovládat. Obecně je značka SVG nakreslená včetně barev a tloušťky čáry, což se hodí hlavně pro vícebarevné značky.

Vše uděláme tak, že značku namalujeme, například v Inkscape a po uložení otevřeme ve vhodném textovém editoru. Pro všechny prvky kresby, pro které chceme nastavovat vlastnosti pomocí editoru QGIS, najdeme hodnotu style. 

Původní, pevně stanovené vlastnosti:

    style="fill:#FFF;stroke:none;stroke-width:0.461;..."

Doplníme o identifikátory QGIS tam, kde je chceme z QGIS nastavovat:

    style="fill:_param(fill)_ #FFF;stroke:_param(outline)_ none;stroke-width:_param(outline-width)_ 0.461;..."


Poté již v editoru QGIS lze nastavovat zvolené grafické vlastnosti značky:
![](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/SVGSetProperties.png)

Vzorová značka je v souboru [2_10_dreveny_prebarvovaci.svg](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/2_10_dreveny_prebarvovaci.svg)