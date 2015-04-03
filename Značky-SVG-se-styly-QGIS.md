# Značky SVG se styly QGIS
Jestliže chceme vytvořit značku SVG, kterou budeme přebarvovat pomocí editoru QGIS, je nutné do ní vložit příslušné poznámky tak, aby QGIS věděl, které parametry chceme ovládat. Obecně je značka SVG nakreslená včetně barev a tloušťky čáry, což se hodí hlavně pro vícebarevné značky.

Vše uděláme tak, že značku namalujeme, například v Inkscape a po uložení otevřeme ve vhodném textovém editoru. Pro všechny prvky kresby, pro které chceme nastavovat vlastnosti pomocí editoru QGIS, najdeme hodnotu style.

Původní, pevně stanovené vlastnosti:
    style="fill:#FFF;stroke:none;stroke-width:0.461;..."

Doplníme o identifikátory QGIS:
    style="fill:param(fill) #FFF;stroke:param(outline) none;stroke-width:param(outline-width) 0.461;..."

Samozřejmě můžeme přebírat pouze některé vlastnosti, ne všechny.