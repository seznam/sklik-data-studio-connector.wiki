**Časové osy** <br>
Konektor umí vytvořit i časové osy. 
![](https://github.com/ChocoTUx/readmetester/blob/master/doc/casova_01.JPG)
Pokud se podíváte do skupin DIMENZÍ jsou zde u každého typu (campaings, ads, groups, banners) všechny dostupné granularity (například časová dimenze kampaně po dnech se nachází ve skupině CampaignsDays). Jedna z nich udává data časové osy, druhá id entit (id lze nahradit jinou dimenzí z výběru Campaigns). <br>
Časovou dimenzi zobrazuje **číslo 1** na obrázku. Dělení dimenzí podle entit **číslo 2**. <br>
Pro vývoj v čase je třeba přidat jednu metriku **číslo 3**. Tato metrika musí mít vývoj v čase (není možné zobrazit například ID kampaně), jinak budou vstupy nevalidní. <br><br>
![](https://github.com/ChocoTUx/readmetester/blob/master/doc/casova_02.JPG)
<br>_Statistiky pro reklamy v rámci dvou sestav, které byly zadány v konfigu konektoru_
<br><br> -------- <br>
Pokud máte v účtu 4 kampaně, ale nezvolíte dimenzi entit, Data Studio zobrazí u každého dne jeden údaj jako součet ze všech 4 kampaní.  <br><br>

Pokud jste v konfigu zadali výčet ID kampaní nebo ID sestav. Všechny kategorie o úroveň níže budou nabízet časové osy pro jednotlivé ID. Například při zadání dvou ID kampaní bude možné zobrazit časovou osu jenom pro skupiny obsažené buď v jedné, nebo druhé kampani.

