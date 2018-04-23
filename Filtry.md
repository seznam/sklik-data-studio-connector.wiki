Data Studio nabízí i pokročilé filtry nad daty <br>
------ <br>
Motivace: <br>
* V jednom grafu potřebuji vyřadit konkrétní kampaně.
* Chci zobrazit jenom reklamy obsahující slovo "auto".
* Chci rozlišit kontektové kampaně od obsahových.
------ <br>

Filtry pracují až nad daty získanými z API (Sklik posílá všechna data – až Data Studio je filtruje). Je na to třeba myslet, pokud by celý objem dat měl přerůst limit 5 000, pak nastavením filtrů se nic nezmění. <br>
Konektor pro logické sloupečky používá hodnotu false (Nepravda) a true (Pravda). Například rozlišení jestli je smazaná (isDeleted), jde o kontextovou kampaň (context) nebo cílení na tablety (deviceTablet).
![](https://github.com/ChocoTUx/readmetester/blob/master/doc/filtr_01.JPG)<br>
_U každého grafu zvlášť lze nastavit filtr (filtry). Stačí jej definovat v pravém dolním menu._
<br><br>
![](https://github.com/ChocoTUx/readmetester/blob/master/doc/filtr_02.JPG)<br>
_Filtry lze spojovat do jednoho logického celku. Platí zde pravidla A, NEBO_