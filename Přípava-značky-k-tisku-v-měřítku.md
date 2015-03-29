# Přípava značky k tisku v měřítku
QGIS funguje podobně jako ostatní GIS systémy, proto umožňuje nastavení velikosti značek a jejich parametrů buď v `milimetrech`, nebo v tzv. `mapových jednotkách`. Nastavení hodnot v `milimetrech` znamená, že jak na obrazovce, tak na papírovém výtisku bude hodnota odpovídat nastavení. To není často vhodné, jestliže chceme při přípravě vidět přesnou kopii kresby tak, jak bude na výsledném tisku nezávisle na zvětšení. V takovém případě volíme nastavení v `mapových jednotkách`, což jsou až na výjimky metry zobrazovací roviny mapy. Zároveň musíme znát měřítko tisku, kterému bude naše kresba a symbolika značek odpovídat. To platí jak pro bodové, tak liniové prvky případně výplně ploch.

### Projekt a testovací data
Vytvoříme prázdný projekt s jednoduchou kresbou ve vrstvách z adresáře misc. Předpokládejme měřítko tisku 1:1000.

1. Nastavíme výběrový box `Symbol layer type` na hodnotu `SVG Marker`.
2. Hodnotu `Size` nastavíme na `10` `Map Unit`.
3. Vybereme značku ze souboru `ovocny_sad_pok.svg`.