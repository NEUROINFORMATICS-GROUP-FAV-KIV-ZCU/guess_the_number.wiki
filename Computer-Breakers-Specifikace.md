#DOKUMENT SPECIFIKACE POŽADAVKŮ
___
**Projekt:** Srovnání klasifikační algoritmů pro aplikaci Hádání čísel

**Tým:** Computer Breakers

**Členové:**

Vedoucí - Vladimír Láznička, E-mail - laznic@students.zcu.cz

Člen - Jaroslav Klaus, E-mail - jklaus@students.zcu.cz

Člen - Michal Medek, E-mail - mmedek@students.zcu.cz

Člen - Karel Šilhavý, E-mail -
___
**Verze:** 1.0 (WIP)

###Historie dokumentu

<table>
  <thead>
    <tr><td>Datum</td><td>Verze</td><td>Popis</td><td>Autor</td></tr>
  </thead>
  <tbody>
    <tr><td>     </td><td>     </td><td>     </td><td>     </td></tr>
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

+ [3.1 Klasifikace signálu](#31-klasifikace-sign%C3%A1lu)

 + [3.1.1 Popis a priorita](#311-popis-a-priorita)

 + [3.1.2 Události a odpovědi](#312-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.1.3 Funkční požadavky](#313-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

+ [3.2 Testování implementovaných klasifikačních algoritmů](#32-testov%C3%A1n%C3%AD-implementovan%C3%BDch-klasifika%C4%8Dn%C3%ADch-algoritm%C5%AF)

 + [3.2.1 Popis a priorita](#321-popis-a-priorita)

 + [3.2.2 Události a odpovědi](#322-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.2.3 Funkční požadavky](#323-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

+ [3.3 Uživatelské rozhraní](#33-u%C5%BEivatelsk%C3%A9-rozhran%C3%AD)

 + [3.3.1 Popis a priorita](#331-popis-a-priorita)

 + [3.3.2 Události a odpovědi](#332-ud%C3%A1losti-a-odpov%C4%9Bdi)

 + [3.3.3 Funkční požadavky](#333-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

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

Tento dokument má za úkol popsat specifikaci rozšíření aplikace Hádání čísel (Guess the Number). Aplikace je nasazena v prostředí vývoje katedry KIV na ZČU a cílem projektu popsaného touto specifikací je její doplnění o nové algoritmy klasifikace předzpracovaného EEG signálu, testy a porovnání těchto algoritmů a vypracovaní uživatelského rozhraní.

### 1.2 Typografické konvence

_doplnit po sepsání většiny dokumentu :-)_

### 1.3 Cílové publikum, návod ke čtení

* Zadavatel projektu - Ing. Lukáš Vařeka
* Cvičící předmětu KIV/ZSWI - Ing. Jan Štěbeták

_doplnit návod po sepsání většiny dokumentu :-)_

### 1.4 Rozsah projektu

Projekt je zaměřen na rozšíření aplikace Hádání čísel, což je vyhodnocovací software pro signál přijatý z měření EEG signálu. Jednoduše popsáno – měření probíhá na osobě, které se zobrazují na obrazovce číslice a signály generované mozkem se pak jako data o signálu zpracují a vyhodnotí aplikací. Data jsou přijímána on-line během měření z příslušných přístrojů nebo jsou již uložena v souborech, se kterými aplikace pracuje. Nejedná se o kompletní vytvoření aplikace, ale pouze přidání nové funkcionality.

Cílem projektu je implementace algoritmů pro klasifikaci signálu – tedy výsledné určení, na jaké číslo by se měla osoba dívat. Tyto algoritmy se následně budou testovat na základě přesnosti klasifikace v kombinaci s různými metodami předzpracování signálu (ty jsou již v aplikaci naimplementovány). Nakonec bude vytvořeno uživatelské rozhraní pro snadný přístup k funkčnosti těchto algoritmů.

### 1.5 Odkazy

* https://docs.google.com/document/d/1gimpqBbgiPabslO3duygEv6Q5XNT2SdJE5AbaxqCkUI/edit?invite=CMu5uIMM – odkaz na dokument s popisem algoritmů pro extrakci příznaku signálu a jeho klasifikaci. Obsahuje odkazy na další dokumenty nebo internetové zdroje.

## 2. Obecný popis

### 2.1 Kontext systému

Cílem aplikace Hádání čísel je vyhodnocování naměřených EEG signálů a určení, jaké číslo vidí (myslí si) účastník měření. Signál je v podobě vstupních dat segmentován na jednotlivé epochy - část signálu obsahující naměřený stimul. Tyto epochy jsou pak předzpracovány příslušnými algoritmy a z nich je extrahován příznak. Následně proběhne klasifikace částí signálu, přičemž pro každou se vyhodnocuje, zda obsahuje příznak P300 (resp. jaká je pravděpodobnost).

Cílem projektu je pak příprava algoritmů pro klasifikaci signálu z příznaků v jednotlivých epochách upravených pomocí algoritmů na předzpracování signálu (jsou již implementovány). Tyto algoritmy se pak následně budou testovat na jejich efektivitu - jak často dokáže správně klasifikovat osobou myšlené číslo.

_doplnit o diagram relací mezi částmi systému_

### 2.2 Funkce produktu

Funkce výsledného produktu spočívá v rozhraní, které umožní využití několika daných klasifikačních algoritmů a jejich snadné porovnání na základě jejich efektivity. Uživatel by měl být schopen pomocí uživatelského rozhraní zvolit kombinaci metod pro předzpracování signálu (Waveletová transformace, Matching Pursuit nebo Hilbert-Huangova transformace) a metod pro klasifikaci signálu (K Nearest Neighbours, Linear Discriminant Analysis, Support Vector Machines nebo Korelace) a provést jejich porovnání. Rozhraní by mělo zároveň umožnit nastavit potřebné parametry jako vstup souboru s daty nebo další informace potřebné prochod algoritmů.

### 2.3 Třídy uživatelů

Aplikace bude využívána technickými pracovníky katedry KIV, výsledek práce předpokládá poučeného uživatele.

### 2.4 Provozní prostředí

Upravovaný software bude přijímat data ze specializovaného vybavení BrainVision. Část aplikace, která je předmětem této specifikace, však nebude provozní prostředí přímo využívat. Vstupní data ve specifickém formátu popisující signál, který se bude  zpracovávat, jsou uložena v adresářích projektu.

### 2.5 Omezení návrhu a implementace

* Vzhledem ke stávající implementaci aplikace v jazyce Java bude zapotřebí vyvíjet v tomto jazyce. Konkrétní verze SDK používaná v aplikaci je verze 7. 
* Pro vývoj projektu je také již využíván verzovací systém Git.

### 2.6 Uživatelská dokumentace

_doplnit časem_

### 2.7 Předpoklady a závislosti

* Projekt je závislý na knihovnách obsahujících algoritmy pro předzpracování signálu. Tyto knihovny jsou v projektu uloženy ve složce /lib.

* Část aplikace předcházející předmět této specifikace bude upravována a doplňována jiným týmem. Pokud by došlo k nějaké úpravě s negativním dopadem na funkci některých částí aplikace, mohlo by dojít ke komplikaci při práci našeho týmu.

## 3. Funkce systému

### 3.1 Klasifikace signálu

#### 3.1.1 Popis a priorita

Jedná se o čtyři algoritmy, které mají za úkol provést klasifikaci signálu ze získaných epoch a podle specifického příznaku určit pravděpodobnost jednotlivých číslic, které si myslí testovaná osoba.

Vybrané klasifikační algoritmy jsou následující:

* K Nearest Neighbours
* Linear Discriminant Analysis
* Support Vector Machines
* Korelace mezi signály

Tato část programu má nejvyšší prioritu, neboť bez ní nemají ostatní části smysl.

#### 3.1.2 Události a odpovědi

Klasifikace signálu bude probíhat po všech předchozích akcích, přičemž uživatelským vstupem bude výběr konkrétního algoritmu (metoda klasifikace signálu) a předání vstupních dat. Výsledkem by měla být odpověď, která číslice má nejvyšší pravděpodobnost.

#### 3.1.3 Funkční požadavky

* Požadavek 1: Prostudovat možnosti implementace zmíněných algoritmů.
* Požadavek 2: Vytvoření Java třídy pro každý z algoritmů, které budou řešit jejich obsluhu a využití již implementovaných metod pro předzpracování signálu.
* Požadavek 3: Propojení zmíněných tříd s již stávajícími částmi systému tak, aby šli využívat stejným způsobem, jako již některé implementované metody klasifikace.

### 3.2 Testování implementovaných klasifikačních algoritmů

#### 3.2.1 Popis a priorita

Další důležitou částí programu je rozhraní pro otestování implementovaných algoritmů. Důležité je zjistit, který z algoritmů se v jakých situacích jeví jako nejpřesnější v odhadování myšleného čísla. Zároveň se nejedná pouze o výběr klasifikačního algoritmu, ale také o jeho kombinaci s metodou předzpracování signálu a hledání příznaku.

Tato část programu má vysokou prioritu po implementaci zmíněných algoritmů klasifikace a je v podstatě konečným cílem projektu.

#### 3.2.2 Události a odpovědi

Uživatel by měl určit kombinaci algoritmu pro klasifikaci signálu a algoritmu pro jeho předzpracování a výstup by mu měl oznámit, která kombinace dosáhla nejlepších výsledků.

#### 3.2.3 Funkční požadavky

* Požadavek 1: Implementovat způsob ručního výběru klasifikačního algoritmu z předchozí části a algoritmu předzpracování signálu, metodu pro jejich postupné spuštění na testovacích datech a porovnání výsledků.
* Požadavek 2: Ověřit, který z algoritmů poskytuje nejlepší výsledky.

### 3.3 Uživatelské rozhraní

#### 3.3.1 Popis a priorita

Návrh a implementace uživatelského rozhraní, které umožní pohodlněji testovat algoritmy z předchozí části. Rozhraní by mělo být poměrně jednoduché, přehledné a mělo by umožňovat nastavit všechny důležité parametry pro testování.

Tato část programu má střední prioritu, jedná se v podstatě o nadstavbu toho, co je již implementováno v předchozí části, ale samozřejmě se jedná o poměrně důležitou součást, byť funkcionálně ne až tak kritickou.

#### 3.3.2 Události a odpovědi

Uživatel by měl být schopen pomocí rozhraní nastavit všechny potřebné parametry pro otestování algoritmů a po dokončení testů by se z něj měl dozvědět všechny důležité výsledky.

#### 3.3.3 Funkční požadavky

* Požadavek 1: Navrhnou přijatelné uživatelské rozhraní pro testování klasifikačních algoritmů.
* Požadavek 2: Implementovat toto rozhraní a zajistit výše popsanou funkčnost.

## 4. Požadavky na vnější rozhraní

### 4.1 Uživatelská rozhraní

GUI systému bude využívat rozhraní Java Swing a jeho specifikované prvky. Využívány budou prvky jako radio-button pro výběr způsobů klasifikace, rozbalovací menu s položkami pro nastavení vstupních parametrů pro nastavení a případné další. Podoba uživatelského rozhraní bude dále upřesněna v průběhu projektu.

### 4.2 Hardwarová rozhraní

Pro tento projekt není specifikováno.

### 4.3 Softwarová rozhraní

### 4.4 Komunikační rozhraní

Pro tento projekt není specifikováno.

## 5. Další parametrické (mimofunkční) požadavky

### 5.1 Výkonnostní požadavky

Základní požadavky na efektivní kód - nepsat struktury, které by zbytečně zpomalovaly chod algoritmu. Žádné další požadavky nebyly dosud specifikovány.

### 5.2 Bezpečnostní požadavky

Žádné nebyly specifikovány.

### 5.3 Kvalitativní parametry

* Přehledné a funkční uživatelské rozhraní bez zbytečných prvků.
* Dodržení struktury a konvencí stávající programové struktury.
* Programátorská dokumentace použitelná pro případné další rozšíření jiným týmem.

## 6. Ostatní požadavky

* Názvy tříd, metod, atributů apod. stejně jako programátorské dokumentace budou uvedeny v anglickém jazyce.

## Dodatek A: Slovníček

## Dodatek B: Analytické modely