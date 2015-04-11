# Testování použitých/implementovaných algoritmů pro extrakci příznaků a klasifikaci

___
## Obsah
[1. Úvod, členění dokumentu](#1-%C3%9Avod)
___

## 1. Úvod, členění dokumentu

Tento dokument slouží jako protokol pro výsledky testování jednotlivých algoritmů, které byly implementovány během práce na zadaném projektu. Cílem je zjistit **přesnost klasifikace aplikace Guess the Number** při použití zmíněných algoritmů a rozhodnout, které jsou pro daný úkol nejvhodnější. Dělí se na několik kapitol - první (pokud nepočítáme tento úvod) je **popis samotného testování**, co a jak se bude testovat, poté jsou uvedeny výsledky z měření při použití **defaultních metod pro extrakci příznaku a klasifikaci**, následují dvě kapitoly, kde jsou samotné **výsledky z měření přesnosti** při použití algoritmů **extrakce příznaků** a algoritmů **klasifikace** a nakonec je sepsán závěř, který **slovně shrnuje výsledky testování**.

## 2. Schéma testování

Testování algoritmů proběhne ve dvou fázích:

* otestování algoritmů pro extrakci příznaků
* otestování algoritmů pro klasifikaci těchto příznaků

V **první fázi** se otestují všechny tři nové algoritmy pro extrakci - _Waveletová transformace_, _Matching Pursuit_ a _Hilbert-Huangova transformace_ - při použití s defaultně nastaveným klasifikátorem aplikace - _MLPClassifier_ (neuronová síť). Vzhledem k nedeterministické povaze klasifikátoru bude třeba provést testování pro každé nastavení v algoritmech pro extrakci několikrát, resp. je nutné klasifikátor natrénovat vícekrát se stejnými parametry.

Parametry pro trénování klasifikátoru se použijí ty v aplikaci defaultně nastavené a měření bude provedeno alespoň se **3 natrénováními klasifikátoru**.

V **druhé fázi** pak proběhne testování čtyř nových klasifikátorů - _K Nearest Neighbors_, _Linear Discriminant Analysis_, _Support Vector Machines_ a _Korelace_. Extrakční metoda (+ její nastavení) pro tyto klasifikátory bude použita ta, která dosáhla v předchozí fázi při nějakém nastavení lepších výsledků než všechny ostatní.

V obou fázích testování pak platí, že je třeba vyzkoušet různá nastavení testovaných algoritmů podle způsobu jejich použití/implementace. Zvolení konkrétních hodnot je pak na každém testovateli a jeho poznatcích o daném algoritmu.

## 3. Testovací reference - defaultní nastavení aplikace

Zde budou provedeny testy přesnosti při použití defaultně nastavené metody extrakce příznaků - _filtrace a podvzorkování_ - a klasifikátoru - _MLPClassifier_. Výsledky budou sloužit jako vodítko pro testovací proces a jako reference, se kterou se budou nově implementované algoritmy měřit.

## 4. Testy algoritmů pro extrakci příznaků

### 4.1 Waveletová transformace

* Shrnutí:

### 4.2 Matching Pursuit

* Shrnutí:

### 4.3 Hilbert-Huangova tranformace

* Shrnutí:

## 5. Testy algoritmů pro klasifikaci

### 5.1 K Nearest Neighbours

* Shrnutí:

### 5.2 Linear Discriminant Analysis

* Shrnutí:

### 5.3 Support Vector Machines

* Shrnutí:

### 5.4 Korelace

* Shrnutí:

## 6. Závěr