# Plány pro jednotlivé iterace
_Pozn.: tabulky úkolů mají uvedenou prioritu od 1 až do N. Ta naznačuje, kdy je třeba dané úkoly provést ve vztahu k ostatním úkolům. Pokud mají úkoly prioritu stejnou, znamená to, že je lze provádět souběžně nebo v libovolném pořadí._
___

## Iterace č. 1

Hlavními cíly této iterace je sestavení týmu, výběr projektu, komunikace se zadavatelem a postupné sepsaní specifikace. Dále je zapotřebí zavést používání všech potřebných nástrojů pro práci na projektu, zejména pak verzovací systém repozitáře.

### Soupis úkolů:
<table>
<thead><td>Priorita</td><td>Úkol</td><td>Řešitel</td><td>Stav</td></thead>
<tr><td>1</td><td>Sestavení týmu</td><td>všichni</td><td>HOTOVO</td></tr>
<tr><td>1</td><td>Výběr projektu</td><td>všichni</td><td>HOTOVO</td></tr>
<tr><td>2</td><td>Zjištění základních informací o projektu od zadavatele</td><td>všichni</td><td>HOTOVO</td></tr>
<tr><td>3</td><td>Získání přístupu k repozitáři projektu</td><td>všichni</td><td>HOTOVO</td></tr>
<tr><td>4</td><td>Nalezení a nastudování informací o algoritmech klasifikace signálu</td><td>všichni</td><td>PŘESUNUTO DO DALŠÍ ITERACE</td></tr>
<tr><td>4</td><td>Naučit se pracovat se systémem pro správu projektu</td><td>všichni</td><td>HOTOVO</td></tr>
<tr><td>4</td><td>Sepsat prvotní verzi specifikace projektu</td><td>Vladimír Láznička</td><td>HOTOVO</td></tr>
<tr><td>4</td><td>Prozkoumat možnosti využití wiki stránek na GitHubu</td><td>Jaroslav Klaus</td><td>HOTOVO</td></tr>
<tr><td>4</td><td>Sepsat rozpis prací a vytvořit Ganntův diagram</td><td>Vladimír Láznička, Michal Medek</td><td>PROBÍHÁ</td></tr>
<tr><td>5</td><td>Připravit a naformátovat dokument specifikace pro tisk</td><td>Karel Šilhavý</td><td>PROBÍHÁ</td></tr>
</table>
___

## Iterace č. 2

Hlavními cíly této iterace je vyhledání dostupných informací a principů, na kterých pracují algoritmy pro předzpracování signálu a extrakci příznaků a posleéze i algoritmy pro klasifikaci signálu, a jejich nastudování. Tyto algoritmy se poté budou (po analýze) implementovat do stávající programové struktury projektu.
<table>
<thead><td>Priorita</td><td>Úkol</td><td>Řešitel</td><td>Stav</td><td>Předpokládaný čas [h]</td></thead>
<tr><td>1</td><td>Průzkum kódu aktuální aplikace (společné sezení)</td><td>všichni</td><td>NEZAHÁJENO</td><td>2</td></tr>
<tr><td>2</td><td>Algoritmy pro předzpracování - <b>Waveletová transformace + Matching Pursuit</b> (zhruba princip; zjistit, co budeme potřebovat, abychom mohli algoritmus zapojit do programu)</td><td>Jaroslav Klaus + Karel Šilhavý</td><td>NEZAHÁJENO</td><td>4</td></tr>
<tr><td>2</td><td>Algoritmy pro předzpracování - <b>Hilbert-Huangova transformace</b> (zhruba princip; zjistit, co budeme potřebovat, abychom mohli algoritmus zapojit do programu)</td><td>Vladimír Láznička + Michal Medek</td><td>NEZAHÁJENO</td><td>4</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>K Nearest Neighbours</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Vladimír Láznička</td><td>NEZAHÁJENO</td><td>10</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>Linear Discriminant Analysis</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Jaroslav Klaus</td><td>NEZAHÁJENO</td><td>10</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>Support Vector Machines</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Michal Medek</td><td>NEZAHÁJENO</td><td>10</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>Korelace</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Karel Šilhavý</td><td>NEZAHÁJENO</td><td>10</td></tr>
<tr><td>4</td><td>Analýza programu (využití informací z předchozích částí; dohodnout se na způsobu implementace; společné sezení)</td><td>všichni</td><td>NEZAHÁJENO</td><td>4</td></tr>
<tr><td>5</td><td>Implementace algoritmů - <b>K Nearest Neighbours</b> (implementace na základě předchozí analýzy, vytvoření potřebných programových struktur)</td><td>Vladimír Láznička</td><td>NEZAHÁJENO</td><td>8</td></tr>
<tr><td>5</td><td>Implementace algoritmů - <b>Linear Discriminant Analysis</b> (implementace na základě předchozí analýzy, vytvoření potřebných programových struktur)</td><td>Jaroslav Klaus</td><td>NEZAHÁJENO</td><td>8</td></tr>
<tr><td>5</td><td>Implementace algoritmů - <b>Support Vector Machines</b> (implementace na základě předchozí analýzy, vytvoření potřebných programových struktur)</td><td>Michal Medek</td><td>NEZAHÁJENO</td><td>8</td></tr>
<tr><td>5</td><td>Implementace algoritmů - <b>Korelace</b> (implementace na základě předchozí analýzy, vytvoření potřebných programových struktur)</td><td>Karel Šilhavý</td><td>NEZAHÁJENO</td><td>8</td></tr>
<tr><td>6</td><td>Doladění implementace algoritmů (zajištění snadného přístupu k metodám klasifikace pro funkčnost řešenou v další iteraci)</td><td>všichni</td><td>NEZAHÁJENO</td><td>2</td></tr>
</table>
___

## Iterace č. 3

Hlavními cíly této iterace je implementace testování algoritmů z iterace předchozí a návrh a tvorba uživatelského rozhraní pro tyto testy.

___

## Iterace č. 4

Hlavními cíly této iterace je ověření správné funkčnosti a stability implementovaných řešení a postupné psaní dokumentace projektu.

___

## Iterace č. 5

Cílem této iterace je dokončení dokumentace projektu (programátorská, uživatelská atd.) a příprava na finální odevzdání.