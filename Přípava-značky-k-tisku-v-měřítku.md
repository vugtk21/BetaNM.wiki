# Příprava značky k tisku v měřítku
QGIS funguje podobně jako ostatní GIS systémy, proto umožňuje nastavení velikosti značek a jejich parametrů buď v `milimetrech`, nebo v tzv. `mapových jednotkách`. Nastavení hodnot v `milimetrech` znamená, že jak na obrazovce, tak na papírovém výtisku bude hodnota odpovídat nastavení. To není často vhodné, jestliže chceme při přípravě vidět přesnou kopii kresby tak, jak bude na výsledném tisku nezávisle na zvětšení. V takovém případě volíme nastavení v `mapových jednotkách`, což jsou až na výjimky metry zobrazovací roviny mapy. Zároveň musíme znát měřítko tisku, kterému bude naše kresba a symbolika značek odpovídat. To platí jak pro bodové, tak liniové prvky případně výplně ploch.

### Projekt a testovací data
Vytvoříme prázdný projekt s jednoduchou kresbou ve vrstvách z adresáře misc viz obrázek. Předpokládejme měřítko tisku 1:1000.

![Testovací projekt](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/TestProject01.png)
### Nastavení bodové značky
1. Nastavíme výběrový box `Symbol layer type` na hodnotu `SVG Marker`.
2. Hodnotu `Size` nastavíme na `10` `Map Unit`. Tato hodnota znamená šířku značky.
3. Vybereme značku ze souboru `ovocny_sad_pok.svg`.
4. Nastavíme hodnotu `Anchor point` ve svislém směru na `Bottom`, protože naše značka má vztažný bod ve středu dole.

![Vlastnosti bodové značky](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/MarkerToSVG.png)

### Symbolizovaná kresba
![Symbolizovaná kresba](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/TestProject02.png)

### Mapová kompozice v měřítku 1:1 000
Jednoduchým způsobem vytvoříme mapovou kompozici v měřítku 1:1 000, viz obrázek.
![Mapová kompozice 1:1 000] (https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/PrintComposerScale1000.png)

### Mapová kompozice v měřítku 1:500
Pokud vytvoříme kopii mapové kompozice a změníme měřítko na 1:500, je vidět že kresba včetně velikost značek se dvakrát zvětší.

![Mapová kompozice 1:500] (https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/PrintComposerScale500.png)

### Kontrola velikosti značky
Jestliže do mapy umístíme obdélník o šířce 10mm, snadno ověříme že se nám značka o šířce 10 metrů zobrazila v šířce 10mm, což odpovídá očekávané hodnotě v měřítku 1:1000.

![Kontrola velikosti značky](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/SizeMeasureRectangle.png)

### Ověření tisku v PDF
Tisk a jeho rozměry lze snadno ověřit také tiskem do formátu PDF a měřením ve vygenerovaném souboru.

[Tisk v měřítku 1:1 000](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/TestPrintScale1000.pdf)

[Tisk v měřítku 1:500](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/TestPrintScale500.pdf)