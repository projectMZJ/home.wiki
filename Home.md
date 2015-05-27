Welcome to the home wiki!
Vizualization "syntactic bush" using SVG.

Syntactic bush je štruktúra, ktorá vznikla zobrazením viacerých syntaktických stromov do jednej štruktúry, kde každá z hrán je reprezentovaná pravdepodobnosťou. Sada takýchto štruktúr je umiestnená v XML súboroch. Vašou úlohou bude vytvoriť webový nástroj, ktorý na základe vstupných dát, umožní prehliadať takéto sady dát. Vizualizácia jednotlivých štruktúr by mala prebiehať pomocou SVG.

Developers team:
* Oliver Mačejovský - backend
* Filip Pražák - backend - 
* Šimon Priadka - frontend
* Petra Jouzová - backend


Vstupy aplikácie:
* text.xml
* syntax.xml
* syntax-relation.xml

Proces spracovania:
Na začiatku začneme parsovať súbor text.xml, jednotlivé vety oddelené tagom "s" a slová tagom "token". Vety budú uložené v datovej štruktúre, ktorá okrem slov bude obsahovať aj head a tail (začiatočný a konečný index vety) zo súboru text.xml. V pomocném poli bude uložen indikátor slov.
Následne budeme spracovaváť súbor syntax.xml. V súbore syntax.xml nájdeme riadky ktoré spájajú slová z načítanej vety. V závislosti na riadcích ktoré jsu označené statusem 1 se bude menit pole slov ve vete.
Výsledkom je veta ktorá obsahuje samostatné slová alebo slovné spojenia ktoré sa hodnotitel rozhodol spojiť.
Vetu už možeme zobraziť na výstup.
Na dokončenie výstupu použijeme ešte súbor syntax-relation.xml. Vazby ako ich určil užívateľ zakreslíme priamo na výstup svg.
Ziskavame grafický výstup od jedného užívateľa.

Vrstvenie hodnotení viacerých užívateľov -> Syntactic Bush:
V prípade rozdielneho rozlišenia viet sa na výstup pod prvú vetu zobrazí nové rozdelenie vety a nové vazby.
V prípade rovnakého rozlišenia viet sa do vety dokreslia nové unikátne vazby a v prípade rovnakej vazby sa grafická hrúbka vazby zvečší a objaví sa číselný index označújúci podiel -  pocet hodnotitelov ktorý zvolili túto vezbu/celkový počet hodnotitelov.

Grafické rozhranie:
Grafické rozhranie bude jednoduché. Bude obsahovať titulok, výber balíkov viet (poprípade aj výber konkrétnej vety). Možnosťami prev a next sa bude uživatel posúvať na dalšie vety v balíku.
