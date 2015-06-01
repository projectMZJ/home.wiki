# Vizualizácia "syntactic bush" pomocou SVG

Vstupy aplikácie:

* ff.text.xml
* ff.syntax.xml
* ff.syntax-relation.xml

Proces spracovania: Vytvorili sme triedu Sentence, v ktorej sa dekóduje XML dokumenty. Na začiatku sme parsovali súbor ff.text.xml, jednotlivé vety oddelené tagom "s" a slová tagom "token". Vety sme uložili do atribútu sentence. V pomocnom poli idSentence je uložený indikátor slov. Následne sme spracovavali súbor ff.syntax.xml. V súbore ff.syntax.xml nájdeme riadky ktoré spájajú slová z načítanej vety. V závislosti na riadcích ktoré jsu označené statusem 1 se bude menit pole slov ve vete. Výsledkom je veta, ktorá obsahuje samostatné slová alebo slovné spojenia ktoré sa hodnotitel rozhodol spojiť. Vetu už možeme zobraziť na výstup. Na dokončenie výstupu použijeme ešte súbor ff.syntax-relation.xml. Vazby ako ich určil užívateľ zakreslíme priamo na výstup svg. Ziskavame grafický výstup od jedného užívateľa.

Vrstvenie hodnotení viacerých užívateľov -> Syntactic Bush: Keďže vety hodnotí viac užívateľov, bola pridaná tried Evaluation, v ktorej sa počíta pravdepodobnosť viet a rozdelenie viet. V prípade rozdielneho rozlišenia viet sa na výstup pod prvú vetu zobrazí nové rozdelenie vety a nové vazby. V prípade rovnakého rozlišenia viet sa do vety dokreslia nové unikátne vazby a v prípade rovnakej vazby sa grafická hrúbka vazby zvečší a objaví sa číselný index označújúci podiel - pocet hodnotitelov, ktorý zvolili túto vezbu/celkový počet hodnotitelov.

Grafické rozhranie: Grafické rozhranie je jednoduché. Obsahuje titulok, výber balíkov viet. Možnosťami prev, next alebo udania konkrétneho čísla vety sa bude uživatel posúvať na dalšie vety v balíku.