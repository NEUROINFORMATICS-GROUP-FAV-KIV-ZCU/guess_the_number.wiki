#DOKUMENT SPECIFIKACE POŽADAVKŮ
___
**Projekt:** Srovnání klasifikační algoritmů pro aplikaci Hádání čísel

**Tým:** Computer Breakers

**Členové:**

Vedoucí - Vladimír Láznička, E-mail - laznic@students.zcu.cz

Člen - Jaroslav Klaus, E-mail - jklaus@students.zcu.cz

Člen - Michal Medek, E-mail - mmedek@students.zcu.cz

Člen - Karel Šilhavý, E-mail - silhavyk@students.zcu.cz
___
**Verze:** 1.0 (WIP)

###Historie dokumentu

<table>
  <thead>
    <tr><td>Datum</td><td>Verze</td><td>Popis</td><td>Autor</td></tr>
  </thead>
  <tbody>
    <tr><td>9. 3. 2015</td><td>1.0</td><td>Vytvoření prvotní specifikace</td><td>Vladimír Láznička</td></tr>
  </tbody>
</table>
___


## Obsah

[1. Úvod](#1-%C3%9Avod)

+ [1.1 Předmět specifikace](#11-p%C5%99edm%C4%9Bt-specifikace)

+ [1.2 Typografické konvence](#12-typografick%C3%A9-konvence)

+ [1.3 Cílové publikum, návod ke čtení](#13-c%C3%ADlov%C3%A9-publikum-n%C3%A1vod-ke-%C4%8Dten%C3%AD)

+ [1.4 Rozsah projektu](#14-rozsah-projektu)

+ [1.5 Odkazy](#15-odkazy)

[2. Obecný popis](#2-obecn%C3%BD-popis)

+ [2.1 Kontext systému](#21-kontext-syst%C3%A9mu)

+ [2.2 Funkce produktu](#22-funkce-produktu)

+ [2.3 Třídy uživatelů](#23-t%C5%99%C3%ADdy-u%C5%BEivatel%C5%AF)

+ [2.4 Provozní prostředí](#24-provozn%C3%AD-prost%C5%99ed%C3%AD)

+ [2.5 Omezení návrhu a implementace](#25-omezen%C3%AD-n%C3%A1vrhu-a-implementace)

+ [2.6 Uživatelská dokumentace](#26-u%C5%BEivatelsk%C3%A1-dokumentace)

+ [2.7 Předpoklady a závislosti](#27-p%C5%99edpoklady-a-z%C3%A1vislosti)

[3. Funkce systému](#3-funkce-syst%C3%A9mu)

+ [3.1 Předzpracování signálu](#31-predzpracovani-signalu)

 + [3.1.1 Popis a priorita](#311-popis-a-priorita)

 + [3.1.2 Události a odpovědi](#312-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.1.3 Funkční požadavky](#313-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

+ [3.2 Klasifikace signálu](#32-klasifikace-sign%C3%A1lu)

 + [3.2.1 Popis a priorita](#321-popis-a-priorita)

 + [3.2.2 Události a odpovědi](#322-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.2.3 Funkční požadavky](#323-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

+ [3.3 Testování implementovaných klasifikačních algoritmů](#33-testov%C3%A1n%C3%AD-implementovan%C3%BDch-klasifika%C4%8Dn%C3%ADch-algoritm%C5%AF)

 + [3.3.1 Popis a priorita](#331-popis-a-priorita)

 + [3.3.2 Události a odpovědi](#332-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.3.3 Funkční požadavky](#333-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

+ [3.4 Uživatelské rozhraní](#34-u%C5%BEivatelsk%C3%A9-rozhran%C3%AD)

 + [3.4.1 Popis a priorita](#341-popis-a-priorita)

 + [3.4.2 Události a odpovědi](#342-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.4.3 Funkční požadavky](#343-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

[4. Požadavky na vnější rozhraní](#4-po%C5%BEadavky-na-vn%C4%9Bj%C5%A1%C3%AD-rozhran%C3%AD)

+ [4.1 Uživatelská rozhraní](#41-u%C5%BEivatelsk%C3%A1-rozhran%C3%AD)

+ [4.2 Hardwarová rozhraní](#42-hardwarov%C3%A1-rozhran%C3%AD)

+ [4.3 Softwarová rozhraní](#43-softwarov%C3%A1-rozhran%C3%AD)

+ [4.4 Komunikační rozhraní](#44-komunika%C4%8Dn%C3%AD-rozhran%C3%AD)

[5. Další parametrické (mimofunkční) požadavky](#5-dal%C5%A1%C3%AD-parametrick%C3%A9-mimofunk%C4%8Dn%C3%AD-po%C5%BEadavky)

+ [5.1 Výkonnostní požadavky](#51-v%C3%BDkonnostn%C3%AD-po%C5%BEadavky)

+ [5.2 Bezpečnostní požadavky](#52-bezpe%C4%8Dnostn%C3%AD-po%C5%BEadavky)

+ [5.3 Kvalitativní parametry](#53-kvalitativn%C3%AD-parametry)

[6. Ostatní požadavky](#6-ostatn%C3%AD-po%C5%BEadavky)

+ [Dodatek A: Slovníček](#dodatek-a-slovn%C3%AD%C4%8Dek)

+ [Dodatek B: Analytické modely](#dodatek-b-analytick%C3%A9-modely)

___

## 1. Úvod

### 1.1 Předmět specifikace

Tento dokument má za úkol popsat specifikaci rozšíření aplikace _Hádání čísel_ (_Guess the Number_). Aplikace je nasazena v prostředí vývoje katedry KIV na ZČU a cílem projektu popsaného touto specifikací je její doplnění o nové **algoritmy klasifikace předzpracovaného _EEG_ signálu**, **testy a porovnání těchto algoritmů** a rozšíření **uživatelského rozhraní**.

### 1.2 Typografické konvence

Dokument má několik typografických konvencí. Jedna z nich je rozdělení stylů nadpisů, hlavní kapitoly jsou označeny nadpisem úrovně 2, jejich podkapitoly nadpisem úrovně 3 a podobně. **Tučným písmem** jsou pak vyznačeny pro danou sekci důležité výrazy. _Kurzívou_ se pak vyznačují odborná slova nebo různé zkratky.

### 1.3 Cílové publikum, návod ke čtení

* Zadavatel projektu - **Ing. Lukáš Vařeka**
* Cvičící předmětu KIV/ZSWI - **Ing. Jan Štěbeták**

Dokument je rozdělen do šesti celků, přičemž každý se zaměřuje na projekt z jiného úhlu pohledu. První sekce, **Úvod**, popisuje předmět tohoto dokumentu, pro koho je specifikace určena a obsahuje odkazy na další relevantní dokumenty a internetové zdroje.

Druhá sekce, **Obecný popis**, pak popisuje samotný produkt, který je předmětem specifikace. Věci jako kontext produktu v rámci většího systému, jeho funkce, pro jaké uživatele je určen, případná omezení v implementaci a závislosti na jiných komponentách, které nejsou předmětem specifikace.

Třetí sekce, **Funkce systému**, se zabývý konkrétními prvky, které se budou implementovat. Popisuje jejich účel a také prioritu jejich vytvoření dle zadaných požadavků. Tato část se může v průběhu projektu rozšiřovat podle toho, jak bude postupovat implementace jednotlivých částí.

Čtvrtá sekce, **Požadavky na vnější rozhraní**, řeší spojení s hardwarovými (pokud jsou v rámci projektu relevantní), softwarovými a uživatelskými rozhraními s vytvářenou aplikací. I zde může dojít k úpravě informací, pokud bude potřeba.

Pátá sekce, **Další parametrické (mimofunkční) požadavky**, pak doplňuje specifikaci o případné výkonnostní a bezpečnostní požadavky a údaje související s kvalitou výsledného produktu.

Šestá sekce, **Ostatní požadavky**, slouží jako soupis dalších požadavků, které buď nezapadají do výše popsaných sekcí nebo vyvstanou v průběhu projektu. Po této sekci následují dodatky, které obsahují vysvětlení některý zkratek nebo cizích a technologických názvů a detailnější diagramy například pro programovou strukturu aplikace.

### 1.4 Rozsah projektu

Projekt je zaměřen na rozšíření aplikace _Hádání čísel_, což je vyhodnocovací software pro **data přijatá z měření EEG signálu**. Jednoduše popsáno – měření probíhá na osobě, které se zobrazují na obrazovce číslice a signály generované mozkem se pak jako **data o signálu zpracují a vyhodnotí aplikací**. Data jsou přijímána **on-line během měření** z příslušných přístrojů nebo jsou již **uložena v souborech**, se kterými aplikace pracuje. Nejedná se o kompletní vytvoření aplikace, ale pouze přidání nové funkcionality.

Cílem projektu je implementace **algoritmů pro klasifikaci signálu** – tedy výsledné určení, na jaké číslo osoba myslí. Tyto algoritmy se následně budou testovat na základě **přesnosti klasifikace** v kombinaci s různými metodami předzpracování signálu (některé jsou již v aplikaci naimplementovány). Nakonec bude vytvořeno **uživatelské rozhraní** pro snadný přístup k funkčnosti těchto algoritmů.

### 1.5 Odkazy

* https://docs.google.com/document/d/1gimpqBbgiPabslO3duygEv6Q5XNT2SdJE5AbaxqCkUI/edit?invite=CMu5uIMM – odkaz na dokument s popisem algoritmů pro extrakci příznaku signálu a jeho klasifikaci. Obsahuje odkazy na další dokumenty nebo internetové zdroje.

## 2. Obecný popis

### 2.1 Kontext systému

Cílem aplikace _Hádání čísel_ je vyhodnocování naměřených _EEG_ signálů a určení, **jaké číslo si myslí vidí** účastník měření. Signál je v podobě vstupních dat segmentován na jednotlivé _epochy_ - část signálu v pevně daném okolí simulu. Tyto _epochy_ jsou pak **předzpracovány příslušnými algoritmy** a z nich jsou **extrahovány příznaky**. Následně proběhne **klasifikace částí signálu**, přičemž pro každou se vyhodnocuje, zda obsahuje _komponentu P300_.

Cílem projektu je pak **příprava a implementace algoritmů pro klasifikaci signálu** z příznaků v jednotlivých epochách upravených pomocí algoritmů na předzpracování signálu (jsou již implementovány). Tyto algoritmy se pak následně budou **testovat na jejich úspěšnost** - jak často použitá metoda klasifikace dokáže správně klasifikovat osobou myšlené číslo. Na závěr bude doplněno **uživatelské rozhraní**, kterým bude moci uživatel pohodlně konfigurovat různé metody klasifikace.

`doplnit o diagram relací mezi částmi systému`

### 2.2 Funkce produktu

Funkce výsledného produktu spočívá v rozhraní, které umožní **využití několika daných klasifikačních algoritmů a jejich snadné porovnání na základě jejich úspěšnosti**. Uživatel by měl být schopen v uživatelském rozhraní zvolit kombinaci metod pro předzpracování signálu (_Waveletová transformace_, _Matching Pursuit_ nebo _Hilbert-Huangova transformace_) a metod pro klasifikaci signálu (_K Nearest Neighbours_, _Linear Discriminant Analysis_, _Support Vector Machines_ nebo _Korelace_) a provést jejich porovnání. Rozhraní by mělo zároveň umožnit **nastavit potřebné parametry** jako vstup souboru s daty nebo další informace potřebné pro chod algoritmů.

### 2.3 Třídy uživatelů

Aplikace bude využívána **technickými pracovníky katedry KIV**, výsledek práce předpokládá poučeného a problematiky znalého uživatele.

### 2.4 Provozní prostředí

Upravovaný software bude přijímat data ze specializovaného vybavení _BrainVision_. Část aplikace, která je předmětem této specifikace, **však nebude provozní prostředí přímo využívat**. Vstupní data ve specifickém formátu popisující signál, který se bude zpracovávat, jsou uložena v **adresářích projektu aplikace**.

### 2.5 Omezení návrhu a implementace

* Vzhledem ke stávající implementaci aplikace v jazyce _Java_ bude zapotřebí vyvíjet v tomto jazyce. Konkrétní verze SDK používaná v aplikaci je **verze 1.6**. 
* Pro vývoj projektu je také již využíván verzovací systém _Git_.

### 2.6 Uživatelská dokumentace

Dokumentace přikládaná k projektu by měla obsahovat především výsledky z testování implementovaných algoritmů, které budou ukazovat, jaké úspěšnosti bylo kde dosaženo. Součástí budou také nezbytné vysvětlivky a legenda k obsaženým datům.

### 2.7 Předpoklady a závislosti

* Projekt je závislý na knihovnách obsahujících **algoritmy pro předzpracování signálu**. Tyto knihovny jsou v projektu uloženy ve složce **/lib**.

* Část aplikace předcházející předmět této specifikace **bude upravována a doplňována jiným týmem**. Pokud by došlo k nějaké úpravě s negativním dopadem na funkci některých částí aplikace, mohlo by dojít ke komplikaci při práci našeho týmu.

## 3. Funkce systému

### 3.1 Předzpracování signálu

#### 3.1.1 Popis a priorita

V aplikaci jsou jako knihovny již zahrnuty *tři* algoritmy pro předzpracování signálu a extrakci příznaků ze získaných _epoch_. Cílem je vhodně využít knihovní třídy a metody obsahující tyto algoritmy a poskytnout je metodám provádějící klasifikaci signálu (další funkčnost).

Jedná se o následující algoritmy:

* _Matching Pursuit_
* _Diskrétní waveletová transformace_
* _Hilbertova-Huangova transformace_

Tato část má **nejvyšší prioritu** (společně s následující funkčností).

#### 3.1.2 Události a odpovědi

Předzpracování dat a extrakce příznaků probíhá po získání jednotlivých _epoch_ z přijatého signálu. Třídy a metody, které tuto funkčnost obsahují, ji pak poskytují třídám určeným pro klasifikaci signálu.

#### 3.1.3 Funkční požadavky

Požadavek 1: Zjistit možnosti využití knihovních tříd zmíněných metod předzpracování signálu z poskytnutých materiálů (viz část této specifikace 1.5).
Požadavek 2: Použít tyto třídy v metodách obstarávajících klasifikaci signálu.

### 3.2 Klasifikace signálu

#### 3.2.1 Popis a priorita

Jedná se o **čtyři** algoritmy, které mají za úkol provést klasifikaci _epoch_ a podle příznaků určit skóre jednotlivých číslic (typicky desetinná hodnota **od 0 do 1**, ale nemusí to tak vždy být), které si myslí testovaná osoba.

Vybrané klasifikační algoritmy jsou následující:

* _K Nearest Neighbours_
* _Linear Discriminant Analysis_
* _Support Vector Machines_
* _Korelace mezi epochou a vzorovou komponentou P300_

Tato část programu má **nejvyšší prioritu**, neboť bez ní nemají ostatní části smysl.

#### 3.2.2 Události a odpovědi

Klasifikace signálu bude probíhat po všech předchozích akcích jako načtení dat, jejich úprava a předzpracovaní signálu (není předmětem tohoto projektu), přičemž uživatelským vstupem bude **výběr konkrétního algoritmu** (metoda klasifikace signálu) a předání vstupních dat. Výsledkem by měla být odpověď, **která číslice má nejvyšší skóre**.

#### 3.2.3 Funkční požadavky

* Požadavek 1: Prostudovat možnosti implementace zmíněných algoritmů.
* Požadavek 2: Vytvoření _Java_ třídy pro každý z algoritmů, které budou řešit jejich obsluhu a využití již implementovaných metod pro předzpracování signálu.
* Požadavek 3: Propojení zmíněných tříd s již stávajícími částmi systému tak, aby šli využívat stejným způsobem, jako již některé implementované metody klasifikace.

### 3.3 Testování implementovaných klasifikačních algoritmů

#### 3.3.1 Popis a priorita

Další částí programu je **otestování implementovaných algoritmů**. Důležité je zjistit, který z algoritmů na množině testovacích dat dosáhl **nejvyšší úspěšnosti klasifikace**. Zároveň se nejedná pouze o výběr klasifikačního algoritmu, ale také o jeho **kombinaci s metodou předzpracování signálu a hledání příznaku**.

Tato část programu má **vysokou prioritu** po implementaci zmíněných algoritmů klasifikace a je v podstatě cílem projektu.

#### 3.3.2 Události a odpovědi

Uživatel by měl určit **kombinaci algoritmu pro klasifikaci signálu a algoritmu pro jeho předzpracování** a výstup by mu měl oznámit, která kombinace dosáhla nejlepších výsledků.

#### 3.3.3 Funkční požadavky

* Požadavek 1: Implementovat způsob ručního výběru klasifikačního algoritmu z předchozí části a algoritmu předzpracování signálu, metodu pro jejich postupné spuštění na testovacích datech a porovnání výsledků.
* Požadavek 2: Ověřit, který z algoritmů poskytuje nejlepší výsledky.

### 3.4 Uživatelské rozhraní

#### 3.4.1 Popis a priorita

Návrh a implementace uživatelského rozhraní, které umožní pohodlněji konfigurovat algoritmy z předchozí části. Rozhraní by mělo být **jednoduché, přehledné a mělo by umožňovat nastavit všechny důležité parametry** pro testování.

Tato část programu má **střední prioritu**, jedná se o nadstavbu toho, co je již implementováno v předchozí části, ale jde také o důležitou součást, byť funkcionálně ne až tak kritickou.

#### 3.4.2 Události a odpovědi

Uživatel by měl být schopen pomocí rozhraní **nastavit všechny potřebné parametry pro otestování algoritmů** a po dokončení testů by se z něj měl **dozvědět všechny důležité výsledky**. Mezi nastavované parametry patří výběr konkrétního algoritmu pro předzpracování (3 možnosti) a algoritmu pro klasifikaci (4 možnosti). Podle tohoto výběru pak uživatel nastaví vyžadované vstupní hodnoty pro vybranou kombinaci algoritmů. Jako výsledek je vrácena úspěšnost klasifikace vybraného řešení. 

#### 3.4.3 Funkční požadavky

* Požadavek 1: Navrhnout přijatelné uživatelské rozhraní pro testování klasifikačních algoritmů.
* Požadavek 2: Implementovat toto rozhraní a zajistit výše popsanou funkčnost.

## 4. Požadavky na vnější rozhraní

### 4.1 Uživatelská rozhraní

GUI systému bude využívat rozhraní _Java Swing_ a prvky, které jsou zastoupeny jeho třídami. Využívány budou prvky jako _radio-button_ pro výběr způsobů klasifikace, _rozbalovací menu s položkami_ pro nastavení vstupních parametrů a případné další. Podoba uživatelského rozhraní bude dále upřesněna v průběhu projektu.

### 4.2 Hardwarová rozhraní

Pro tento projekt není specifikováno.

### 4.3 Softwarová rozhraní

Softwarové rozhraní, které budeme používat je pouze rozhraní již existujícího programu.

### 4.4 Komunikační rozhraní

K načítání online se využívá síťová architektura klient – server a protokol TCP.

## 5. Další parametrické (mimofunkční) požadavky

### 5.1 Výkonnostní požadavky

* Základní požadavky na efektivní kód - **nepsat struktury, které by zbytečně zpomalovaly chod algoritmu**. Žádné další požadavky nebyly dosud specifikovány.

### 5.2 Bezpečnostní požadavky

Žádné nebyly specifikovány.

### 5.3 Kvalitativní parametry

* Přehledné a funkční uživatelské rozhraní bez zbytečných prvků.
* Dodržení struktury a konvencí stávající programové struktury.
* Dokumentace _Javadoc_ použitelná pro případné další rozšíření jiným týmem.

## 6. Ostatní požadavky

* Názvy tříd, metod, atributů apod. stejně jako dokumentace _Javadoc_ budou uvedeny v **anglickém jazyce**.

## Dodatek A: Slovníček

<table>
<thead><td>Zkratka / Výraz</td><td>Popis</td></thead>
<tr><td>EEG</td><td>"Electroencephalography" - proces měření elektrické aktivity na povrchu hlavy.</td></tr>
<tr><td>Epocha</td><td>Pevně dané okolí stimulu v měřeném signálu.</td></tr>
<tr><td>Komponenta P300</td><td>Typ ERP komponenty vznikající při rozhodovacím procesu mozku.</td></tr>
<tr><td>ERP</td><td>"Event related potencial" - zaznamenaná odpověď mozku na nějakou vnímatelnou událost.</td></tr>
</table>

## Dodatek B: Analytické modely

`bude doplněno po vytvoření návrhu`