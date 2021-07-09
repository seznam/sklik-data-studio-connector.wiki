Každé nastavení datového zdroje, v našem případě Sklik konektor, se vztahuje na všechny tabulky a grafy v celém přehledu. Je však možné pomocí parametrů měnit toto nastavení u jednotlivých tabulek.

## Jak to funguje
Do grafu se přidá nový parametr (který je na stejné úrovni jako parametry v konfiguraci). Konektor pak v případě existenci tohoto parametru jeho hodnotu upřednostní před původní z konfigurace. Tato logika funguje pro každý graf zvláště, proto je možné individuálně měnit nastavení. 

## Jak přidat nový parametr
Klikněte na libovolný graf. Vpravo v nastavení pod seznamem všech dostupných metrik najdete tlačítko "Add a parameter", která vás přesune na formulář. 
Ve formuláři je klíčový Parametr ID, který musí odpovídat názvům, které najdete níže s popisem jejich funkcí. Parametr name si zvolte libovolný a výchozí hodnotu můžete nechat prázdnou. 

Parametr uložte. Následně jej najdete u každého grafu v levém sloupci nastavení. Budou tam vždy vypsané všechny dostupné parametry včetně defaultních hodnot, ale až při zadání konkrétní hodnoty se parametr upřednostní před nastavením konfigurace. 

> Někdy je třeba přenačíst celou stránku, aby se změny projevili správně.

## Dostupné parametry
**Filtr typů kampaní**: rw_campaigns_types: [combined, video, context, fulltext, product, zbozi] - Jednotlivé kampaně je třeba oddělovat čárkou

**Filtr na vybrané ID kampaní**: rw_campaigns_id

**Filtr na vybrané ID sestav**: rw_group_id

### Parametry pro logování
*Je možné si výstup z jednoho grafu zalogovat zvlášť do jiného souboru*
**Umožnit logování do zvláštního souboru**: rw_log_file_name

**Umožnit logování do speciální složky**: rw_log_folder_id

## Hondnota ignore
Pokud naopak chcete v daném grafu ignorovat původní nastavení, stačí do parametru napsat "ignore" a konektor to bude vnímat, jako nulovou hodnotu.
