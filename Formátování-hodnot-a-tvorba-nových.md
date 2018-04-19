**Formátování hodnot**<br>
Každá dimenze i metrika (hodnota) má přednastavený formát. Je však možné toto formátování měnit.<br>
![](https://github.com/ChocoTUx/readmetester/blob/master/doc/hodnoty_01.JPG)<br>
U hodnoty je vlevo od názvu v malém čtverečku zobrazen typ hodnoty (123 – číslo, ABC – text, ...). Pokud na tento typ kliknete, můžete zde změnit typ, popřípadě parametry s tímto typem spojené. <br><br>
**Slučování dat pomocí dimenzí**<br>
Je třeba vědět, že pokud Data Studio dostane 3 řádky da (shodných ve všech dimenzích), sloučí je do jednoho řádku. Například si zobrazíte sloupeček _url reklamy_, _prokliky_ (ale url bude u 4 reklam stejná), v ten okamžik se sloučí do jedné a prokliky se sečtou. Tomuto chování lze zabránit přidáním dimenze, která jednotlivé řádky rozliší (popisek reklamy). <br>
Může se ale jednat o chtěné chování: necháme si sloučit všechny reklamy do jednoho řádku a u hodnoty prokliku změníme nastavení ze součtu na průměr. <br><br>
![](https://github.com/ChocoTUx/readmetester/blob/master/doc/hodnoty_02.JPG)<br>
Přes menu **Zdroj** -> **Spravovat přidané zdroje dat** se můžete dostat i na přehled všech hodnot, které jsou v konektoru dostupné. Je možné zde měnit jejich vlastnosti nebo vytvářet nové hodnoty (vpravo **Přidat**).<br><br>
![](https://github.com/ChocoTUx/readmetester/blob/master/doc/hodnoty_03.JPG)<br><br>
**Nové hodnoty**<br>
Nové hodnoty jsou založené na různé modifikaci již existujících hodnot. Můžete díky tomu kombinovat data (dělat poměry mezi dvěma sloupci, posun řádů) nebo pracovat s textovými položky, popřípadě s různými podmínkami. Pro více informací hledejte _data studio formulas_.