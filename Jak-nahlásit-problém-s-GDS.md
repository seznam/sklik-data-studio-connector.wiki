Protože Google Data Studio neumí zobrazovat chybové hlášky, umí Sklik konektor tyto chyby logovat do vlastního souboru. Tento soubor je také výchozí zdroj informací pro podporu v případě, že nějaký graf hlásí chybu nebo nezobrazuje informace dle očekávání. 

**Zapnutí logování i rozšířené logování** <br>
V nastavení spojení (místo, kde se zadává Sklik token a další parametry) najdete dole dva checkboxy - _Zapnout logování_ a _Zapnout rozšířené logování_. Při zaškrtnutí vznikne na vašem Google Drivu (v root složce) soubor _Sklik_DataStudio_Log_, kde se zapisují všechny informace o zpracovávání dat před vykreslením grafu. Obsah tohoto souboru prosím pošlete na podporu, které velice usnadníte hledání případných problémů v napojení Skliku do GDS

**Poznámky**<br>
_Nastavení lze najít při editování datových zdrojů_<br>
_Soubor Sklik_DataStudio_Log obsahuje informace o zpracovávání posledního grafu. Pokud tedy máte v přehledu více grafů, pak je třeba obnovit pouze jeden konkrétní, popřípadě zkopírovat do samostatného přehledu_