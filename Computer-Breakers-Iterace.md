# Plány pro jednotlivé iterace

_Pozn. k tabulkám: tabulky úkolů mají uvedenou prioritu od 1 až do N (ve speciálních případech 0 - typicky po přesunu úkolu do další iterace). Ta naznačuje, kdy je třeba dané úkoly začít ve vztahu k ostatním úkolům. Pokud mají úkoly prioritu stejnou, znamená to, že je lze začít souběžně nebo v libovolném pořadí._

_Pozn. k časovému odhadu: na základě hrubého odhadu je stanovena přibližná pracnost 10h za týden na jednoho člena týmu. Každá iterace trvá běžně 2 týdny, každý by tedy měl strávit na jejím řešení cca 20h. Pokud je na jeden úkol přiřazeno více členů týmu, jedná se o čas, který by na něm měl strávit každý zvlášť._
___

## Iterace č. 1 (konec 10. března)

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
<tr><td>4</td><td>Sepsat rozpis prací a vytvořit Ganntův diagram</td><td>Vladimír Láznička, Michal Medek</td><td>HOTOVO</td></tr>
<tr><td>5</td><td>Připravit a naformátovat dokument specifikace pro tisk</td><td>Karel Šilhavý</td><td>HOTOVO</td></tr>
</table>
___

## Iterace č. 2 (konec 24. března)

Hlavními cíly této iterace je vyhledání dostupných informací a principů, na kterých pracují algoritmy pro předzpracování signálu a extrakci příznaků a posléze i algoritmy pro klasifikaci signálu, a jejich nastudování. Následně proběhne návrh programové části a sepsání dokumentu objektové analýzy. V průběhu druhé iterace je již možné doplňovat obecnější části kódu.

<table>
<thead><td>Priorita</td><td>Úkol</td><td>Řešitel</td><td>Stav</td><td>Předpokládaný čas [h]</td></thead>
<tr><td>1</td><td>Průzkum kódu aktuální aplikace (společné sezení)</td><td>všichni</td><td>HOTOVO</td><td>2</td></tr>
<tr><td>2</td><td>Algoritmy pro předzpracování - <b>Waveletová transformace + Matching Pursuit</b> (zhruba princip; zjistit, co budeme potřebovat, abychom mohli algoritmus zapojit do programu + vyřešit zapojení do programu)</td><td>Jaroslav Klaus + Karel Šilhavý</td><td>HOTOVO</td><td>4</td></tr>
<tr><td>2</td><td>Algoritmy pro předzpracování - <b>Hilbert-Huangova transformace</b> (zhruba princip; zjistit, co budeme potřebovat, abychom mohli algoritmus zapojit do programu + vyřešit zapojení do programu)</td><td>Vladimír Láznička</td><td>HOTOVO</td><td>4</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>K Nearest Neighbours</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Vladimír Láznička</td><td>HOTOVO</td><td>10</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>Linear Discriminant Analysis</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Jaroslav Klaus</td><td>HOTOVO</td><td>10</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>Support Vector Machines</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Michal Medek</td><td>HOTOVO</td><td>10</td></tr>
<tr><td>3</td><td>Algoritmy pro klasifikaci - <b>Korelace</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Karel Šilhavý</td><td>PŘESUNUTO DO DALŠÍ ITERACE</td><td>10</td></tr>
<tr><td>4</td><td>Návrh programu a sepsaní dokumentu objektové analýzy (využití informací z předchozích částí; dohodnout se na způsobu implementace; případné společné sezení)</td><td>všichni</td><td>HOTOVO</td><td>4</td></tr>
</table>
___

## Iterace č. 3 (konec 14. dubna)

Hlavními cíly této iterace je implementace klasifikačních algoritmů dle návrhu z předchozí iterace a následné úpravy pro testování. Testování algoritmů samotné je pak druhou částí této iterace, bude také zapotřebí provést přípravu, která určí, jakým způsobem bude testování probíhat a jaké mají být jeho výstupy. Případný zbývající čas bude určen na doladění dosud zpracovaných částí projektu (bude časem doplněno jako konkrétní úkol podle potřeby) a přípravu návrhu uživatelského rozhraní.

<table>
<tr><td>0</td><td>Algoritmy pro klasifikaci - <b>Korelace</b> (princip; využití pro klasifikaci epoch; možnosti implementace)</td><td>Karel Šilhavý</td><td>HOTOVO</td><td>10</td></tr>
<thead><td>Priorita</td><td>Úkol</td><td>Řešitel</td><td>Stav</td><td>Předpokládaný čas [h]</td></thead>
<tr><td>1</td><td>Implementace algoritmů - <b>K Nearest Neighbours</b> (implementace na základě předchozí analýzy; vytvoření potřebných programových struktur)</td><td>Vladimír Láznička + Michal Medek</td><td>HOTOVO</td><td>8</td></tr>
<tr><td>1</td><td>Implementace algoritmů - <b>Linear Discriminant Analysis</b> (implementace na základě předchozí analýzy; vytvoření potřebných programových struktur)</td><td>Jaroslav Klaus</td><td>HOTOVO</td><td>8</td></tr>
<tr><td>1</td><td>Implementace algoritmů - <b>Support Vector Machines</b> (implementace na základě předchozí analýzy; vytvoření potřebných programových struktur)</td><td>Michal Medek</td><td>HOTOVO</td><td>8</td></tr>
<tr><td>1</td><td>Implementace algoritmů - <b>Korelace</b> (implementace na základě předchozí analýzy; vytvoření potřebných programových struktur)</td><td>Karel Šilhavý</td><td>HOTOVO</td><td>8</td></tr>
<tr><td>2</td><td>Doladění implementace algoritmů (např. zajištění snadného přístupu k metodám klasifikace pro jejich testování)</td><td>všichni</td><td>HOTOVO</td><td>4</td></tr>
<tr><td>3</td><td>Návrh způsobu testování algoritmů a získání výsledků (případné společné sezení)</td><td>všichni</td><td>HOTOVO</td><td>4</td></tr>
<tr><td>4</td><td>Testování algoritmů a získání potřebných výsledků</td><td>všichni</td><td>PŘESUNUTO DO DALŠÍ ITERACE</td><td>6</td>
<tr><td>5</td><td>Návrh uživatelského rozhraní (upřesnění jeho podoby; zvolení vhodného způsobu implementování)</td><td>všichni</td><td>PŘESUNUTO DO DALŠÍ ITERACE</td><td>2</td></tr>
</table>
___

## Iterace č. 4 (konec 28. dubna)

Hlavními cíly této iterace je otestování efektivity a funkčnosti implementovaných algoritmů při různých nastaveních a případné úpravy. Dalším krokem je pak návrh a implementace uživatelského rozhraní, ověření správné funkčnosti a stability aplikace a vytvoření testovacího protokolu.

<table>
<thead><td>Priorita</td><td>Úkol</td><td>Řešitel</td><td>Stav</td><td>Předpokládaný čas [h]</td></thead>
<tr><td>0</td><td>Testování algoritmů a získání potřebných výsledků + případné úpravy v kódu, pokud bude potřeba</td><td>všichni (VL: HHT+WT+KNN, MM: SVM+KNN, JK: LDA, KŠ: MP+Korelace)</td><td>HOTOVO</td><td>4 až 8</td>
<tr><td>0</td><td>Sepisování výsledků do připraveného dokumentu</td><td>všichni (VL: HHT+WT+KNN, MM: SVM+KNN, JK: LDA, KŠ: MP+Korelace)</td><td>HOTOVO</td><td>1 až 2</td>
<tr><td>1</td><td>Návrh uživatelského rozhraní (upřesnění jeho podoby; zvolení vhodného způsobu implementování)</td><td>Jaroslav Klaus + Vladimír Láznička</td><td>HOTOVO</td><td>3</td></tr>
<tr><td>2</td><td>Implementace uživatelského rozhraní</td><td>Jaroslav Klaus (ostatní se mohou přidat)</td><td>PROBÍHÁ</td><td>6</td></tr>
<tr><td>3</td><td>Domluva ohledně kontroly aplikace přes vytvořené GUI</td><td>všichni</td><td>PŘESUNUTO DO DALŠÍ ITERACE</td><td>2</td></tr>
<tr><td>4</td><td>Kontrola aplikace přes vytvořené GUI (opravy nalezených problémů)</td><td>Michal Medek + Karel Šilhavý</td><td>PŘESUNUTO DO DALŠÍ ITERACE</td><td>5</td></tr>
</table>
___

## Iterace č. 5 (konec 12. května)

Cílem této iterace je doladit případně problémy s funkčností, sepsání veškeré zbývající dokumentace projektu (Javadoc, manuál pro GUI...) a příprava na finální odevzdání.

<table>
<thead><td>Priorita</td><td>Úkol</td><td>Řešitel</td><td>Stav</td><td>Předpokládaný čas [h]</td></thead>
<tr><td>1</td><td>Úprava LDA algoritmu a jeho opětovné testování</td><td>Jaroslav Klaus</td><td>NEZAHÁJENO</td><td>4</td></tr>
<tr><td>1</td><td>Úprava MP algoritmu a jeho opětovné testování</td><td>Karel Šilhavý</td><td>NEZAHÁJENO</td><td>4</td></tr>
<tr><td>1</td><td>Doplnění Javadoc dokumentace do vytvořeného kódu</td><td>všichni</td><td>NEZAHÁJENO</td><td>2</td></tr>
<tr><td>2</td><td>Menší úpravy kódu (zpřehlednění...)</td><td>všichni</td><td>NEZAHÁJENO</td><td>2</td></tr>
<tr><td>3</td><td>Domluva ohledně kontroly aplikace přes vytvořené GUI</td><td>Michal Medek + Vladimír Láznička</td><td>NEZAHÁJENO</td><td>1</td></tr>
<tr><td>4</td><td>Kontrola aplikace přes vytvořené GUI (opravy nalezených problémů)</td><td>Michal Medek + Vladimír Láznička</td><td>NEZAHÁJENO</td><td>5</td></tr>
<tr><td>5</td><td>Vytvoření manuálu pro GUI</td><td>Vladimír Láznička</td><td>NEZAHÁJENO</td><td>3</td></tr>
<tr><td>6</td><td>Příprava na odevzdání projektu zadavateli (kompilace kódu, vyřešení posledních problémů...)</td><td>všichni</td><td>NEZAHÁJENO</td><td>2</td></tr>
</table>