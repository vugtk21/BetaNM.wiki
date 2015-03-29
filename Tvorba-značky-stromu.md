Tomáš namaloval značku stromu jako SVG značku asi tak, že vyřízl z PDF dokumentace rastrový obrázek značky a tu vložil do SVG souboru. To samozřejmě jde, ale značka by měla být vektorová ze dvou důvodů: při tisku budou vycházet ostře všechny hrany a hlavně půjde stejná značka dobře použít jako značka jak v HTML, tak případné nativní aplikaci.

### Značka otevřená v InkScape
![Ovocný sad pokus](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/OvocnySad01.png)

### Rozměr kresby
Rozměr plátna značky jer 640x480 pixelů, což asi nechceme. Navíc kresba značky je daleko menší, 312.575x408.908, což asi není konečný rozměr kresby:
![Rozměr kresby](https://raw.githubusercontent.com/raugustyn/BetaNM/master/Heap/OvocnySad03.png)

# Jak překreslit rastrovou značku do vektorové?
Snadno, stačí dodržet podobné zásady jako v CAD nebo jiných vektorových kreslítcích.
1. Obkreslíme všechny tvary tenkou kontrastní barvou tak, abychom byli vždy co nejvíce ve středu rastru
2. Svislé a vodorovné čáry kreslíme tak, že zapneme mřížku **View | Page Grid**