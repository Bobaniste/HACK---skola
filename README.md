Průzkum:
    do pole jsem naspal ', abych zjistil zda se input vkládá do SQL dotazu a ANO, vkládá. po zadání mi to vrátilo chybu " SQL Chyba: unrecognized token: "'" ".Tato chybová hláška potvrzuje, že uživatelský vstup je přímo součástí SQL dotazu a není správně filtrován, což indikuje zranitelnost typu SQL Injection.

Zjištění Struktury:
    Pro zjištění počtu sloupců v původním SQL dotazu jsem použil ORDER BY.
    Postupně byly testovány následující payloady:
    ' ORDER BY 1--
    ' ORDER BY 2--
    ' ORDER BY 3--

    Při použití payloadu ' ORDER BY 3-- server vrátil chybu SQL Chyba: 1st ORDER BY term out of range - should be between 1 and 2 . Z této chybové hlášky je jasné, že původní SQL dotaz obsahuje pouze dva sloupce, jelikož řazení podle třetího sloupce není možný.

Exfiltrace dat:
    Po zjištění struktury databáze bylo možné vypsat obsah tabulky config.
    Z předchozích kroků bylo zjištěno, že tabulka obsahuje sloupce key a value a že aplikace zobrazuje druhý sloupec výsledku SQL dotazu.

    Pro získání dat ze sloupce value byl do vyhledávacího pole zadán následující payload:' UNION SELECT 1, value FROM config--
    po odeslani aplikace vypsala obsah tabulky config a mazi zobrazenými hodnotami se nacházela vlajka ve formátu FLAG{Sql_Un1on_M4st3r_S0SE}
    Tímto krokem se podařilo získat vlajku uloženou v databázi.




