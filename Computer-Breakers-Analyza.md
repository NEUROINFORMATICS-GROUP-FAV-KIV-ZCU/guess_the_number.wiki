#OBJEKTOVÝ NÁVRH APLIKACE
___
**Projekt:** Srovnání klasifikační algoritmů pro aplikaci Hádání čísel

**Tým:** Computer Breakers

**Členové:**

Vedoucí - Vladimír Láznička, E-mail - laznic@students.zcu.cz

Člen - Jaroslav Klaus, E-mail - jklaus@students.zcu.cz

Člen - Michal Medek, E-mail - mmedek@students.zcu.cz

Člen - Karel Šilhavý, E-mail - silhavyk@students.zcu.cz
___

## Obsah

[1. Úvod](#1-%C3%9Avod)

+ [1.1 Účel systému](#11-%C3%9A%C4%8Del-syst%C3%A9mu)

+ [1.2 Slovníček definic, pojmů a zkratek](#12-slovn%C3%AD%C4%8Dek-definic-pojm%C5%AF-a-zkratek)

+ [1.3 Odkazy na další dokumenty](#13-odkazy-na-dal%C5%A1%C3%AD-dokumenty)

[2. Kontext a architektura systému](#2-kontext-a-architektura-syst%C3%A9mu)

+ [2.1 Kontext systému](#21-kontext-syst%C3%A9mu)

+ [2.2 Architektura systému, přehled podsystémů](#22-architektura-syst%C3%A9mu-p%C5%99ehled-podsyst%C3%A9m%C5%AF)

+ [2.3 Zvolená technologie, programovací jazyk ad., důvody](23-zvolen%C3%A1-technologie-programovac%C3%AD-jazyk-ad-d%C5%AFvody)

[3. Typy informací zpracovávané systémem](#3-typy-informac%C3%AD-zpracov%C3%A1van%C3%A9-syst%C3%A9mem)

[4. Návrh systému](#4-n%C3%A1vrh-syst%C3%A9mu)

+ [4.1 Přehled tříd](#41-p%C5%99ehled-t%C5%99%C3%ADd)

+ [4.2 Třída xxx](#42-t%C5%99%C3%ADda-xxx)

 + [4.2.1 Konstruktory](#421-konstruktory)

 + [4.2.2 Metody](#422-metody)

 + [4.2.3 Atributy](#423-atributy)

[5. Přiřazení tříd/modulů programátorům](#5-p%C5%99i%C5%99azen%C3%AD-t%C5%99%C3%ADdmodul%C5%AF-program%C3%A1tor%C5%AFm)

___

## 1. Úvod

Tento dokument slouží ke znázornění návrhu systému a analýze jeho částí pro následnou implementaci. Postupně bude popsán účel systému, jeho kontext spolu s přehledem jednotlivých částí a odůvodněním volby jednotlivých technologií a co za data budou systémem zpracovány. Nakonec budou detailněji rozepsány jednotlivé části na úroveň samotných tříd a také rozpis, který programátor z týmu je bude řešit.

### 1.1 Účel systému

Účel systému (resp. cíl projektu) je klasifikace EEG buď z poskytnutých offline dat (soubory) nebo z probíhajícího měření. Měření spočívá v zobrazovaní čísla v rozmezí 1 až 9 testované osobě a ta bude na vjem reagovat stimulem, který je zachycen a odeslán ke zpracování.  Aplikace pak bude schopna zpracovat vstupní data, ty vyhodnotit implementovanými algoritmy, vypočítat skóre pro možná čísla a určit, na které měřená osoba pravděpodobně myslela.

### 1.2 Slovníček definic, pojmů a zkratek

### 1.3 Odkazy na další dokumenty

## 2. Kontext a architektura systému

### 2.1 Kontext systému

Na následujícím digramu je znázorněn kontext systému a jeho využití uživatelem.

![Use-Case diagram](https://cloud.githubusercontent.com/assets/7311292/6747298/7165ff42-ced7-11e4-979d-bac99fb9cb41.png)

### 2.2 Architektura systému, přehled podsystémů

Aktuální systém se obecně skládá z následujících částí / podsystémů:

* Uživatelské rozhraní programu
* Komunikační rozhraní pro vstup dat (TCP protokol)
* Zpracování vstupních dat
* Třídy s algoritmy pro extrakci příznaku ze signálu a následnou klasifikaci
* Rozhraní pro trénování zmíněných algoritmů a jejich testování
* Třídy pro dodatečnou práci s daty (výpočty, konstantní atributy atd.)

Z **uživatelského rozhraní** se vyvolávají jednotlivé požadavky na činnost systému, což typicky bývá výběr zdroje dat, který je pak obsloužen **komunikačním rozhraním**. Přijatá data jsou poté **zpracována** a signál rozdělen na jednotlivé _epochy_, které se předávají třídám pro **extrakci příznaku a klasifikaci** (algoritmy pro klasifikaci také vyžadují vytvoření **trénovacích dat**). Výsledky klasifikace jsou pak zase vráceny na uživatelské rozhraní. Část pro **trénování algoritmů** lze pak spouštět mimo hlavní část programu, přičemž využívá již vytvořených **vstupních souborů pro trénování**, které aplikuje na algoritmy obsažené v části s třídami klasifikace.

Předmětem našeho projektu je pak část **uživatelského rozhraní** a práce se **třídami pro extrakci příznaku a klasifikaci**, tyto části tedy budou popsány v kapitole _Návrh systému_.

### 2.3 Zvolená technologie, programovací jazyk ad., důvody

Systém je dle požadavků specifikace vyvíjen v programovacím jazyce Java s JDK 1.6. Další požadavky na technologie jsou od toho odvíjeny.

## 3. Typy informací zpracovávané systémem

Systém pracuje s několika typy vstupních souborů. Konkrétně se jedná o:

* konfigurační soubory tříd a kinhoven na extrakci příznaku a klasifikaci ve formátu _XML_
* soubory s naměřenými daty (pro offline testování aplikace) označené koncovkami _.avg_, _.vhdr_ a _.vmrk_
* soubor s daty pro trénování klasifikačních algoritmů - _set2_

Mezi výstupní data pak patří **logy aplikace** a výstupy procesu **trénování klasifikačních algoritmů** (typycky mají koncovku _.txt_).

## 4. Návrh systému

### 4.1 Přehled tříd

### 4.2 Třída xxx

#### 4.2.1 Konstruktory

#### 4.2.2 Metody

#### 4.2.3 Atributy

## 5. Přiřazení tříd/modulů programátorům