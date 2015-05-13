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

+ [4.2 Třída HilbertHuangTransformFeatureExtraction](#42-t%C5%99%C3%ADda-hilberthuangtransformfeatureextraction)

 + [4.2.1 Konstruktory](#421-konstruktory)

 + [4.2.2 Metody](#422-metody)

+ [4.3 Třída WaveletTransformFeatureExtraction](#43-t%C5%99%C3%ADda-wavelettransformfeatureextraction)

 + [4.3.1 Konstruktory](#431-konstruktory)

 + [4.3.2 Metody](#432-metody)

+ [4.4 Třída MatchingPursuitFeatureExtraction](#44-t%C5%99%C3%ADda-matchingpursuitfeatureextraction)

 + [4.4.1 Konstruktory](#441-konstruktory)

 + [4.4.2 Metody](#442-metody)

+ [4.5 Třída KNearestNeighboursClassifier](#45-t%C5%99%C3%ADda-knearestneighboursclassifier)

 + [4.5.1 Konstruktory](#451-konstruktory)

 + [4.5.2 Metody](#452-metody)

+ [4.6 Třída LinearDiscriminantAnalysisClassifier](#46-t%C5%99%C3%ADda-lineardiscriminantanalysisclassifier)

 + [4.6.1 Konstruktory](#461-konstruktory)

 + [4.6.2 Metody](#462-metody)

+ [4.7 Třída SupportVectorMachonesClassifier](#47-t%C5%99%C3%ADda-svmclassifier)

 + [4.7.1 Konstruktory](#471-konstruktory)

 + [4.7.2 Metody](#472-metody)

+ [4.8 Třída CorrelationClassifier](#48-t%C5%99%C3%ADda-correlationclassifier)

 + [4.8.1 Konstruktory](#481-konstruktory)

 + [4.8.2 Metody](#482-metody)

+ [4.9 Třída KNearestNeighborsLocal](#49-t%C5%99%C3%ADda-knearestneighborslocal)

 + [4.9.1 Konstruktory](#491-konstruktory)

 + [4.9.2 Metody](#492-metody)

+ [4.10 Třída LinearDiscriminantAnalysisAlgorithms](#410-t%C5%99%C3%ADda-lineardiscriminantanalysisalgorithms)

 + [4.10.1 Konstruktory](#4101-konstruktory)

 + [4.10.2 Metody](#4102-metody)

+ [4.11 Třída SupportVectorMachinesAlgorithms](#411-t%C5%99%C3%ADda-supportvectormachinesalgorithms)

 + [4.11.1 Konstruktory](#4111-konstruktory)

 + [4.11.2 Metody](#4112-metody)

+ [4.12 Třída CorrelationAlgorithms](#412-t%C5%99%C3%ADda-correlationalgorithms)

 + [4.12.1 Konstruktory](#4121-konstruktory)

 + [4.12.2 Metody](#4122-metody)

+ [4.13 Třída MainFrame](#413-t%C5%99%C3%ADda-mainframe)

 + [4.13.1 Konstruktory](#4131-konstruktory)

 + [4.13.2 Metody](#4132-metody)

+ [4.14 Třída ClassificationSelector](#414-t%C5%99%C3%ADda-classificationselector)

 + [4.14.1 Konstruktory](#4141-konstruktory)

 + [4.14.2 Metody](#4142-metody)

[5. Přiřazení tříd/modulů programátorům](#5-p%C5%99i%C5%99azen%C3%AD-t%C5%99%C3%ADdmodul%C5%AF-program%C3%A1tor%C5%AFm)
___

## 1. Úvod

Tento dokument slouží ke znázornění návrhu systému a analýze jeho částí pro následnou implementaci. Postupně bude popsán účel systému, jeho kontext spolu s přehledem jednotlivých částí a odůvodněním volby jednotlivých technologií a co za data budou systémem zpracovány. Nakonec budou detailněji rozepsány jednotlivé části na úroveň samotných tříd a také rozpis, který programátor z týmu je bude řešit.

### 1.1 Účel systému

Účel systému (resp. cíl projektu) je klasifikace EEG buď z poskytnutých offline dat (soubory) nebo z probíhajícího měření. Měření spočívá v zobrazovaní čísla v rozmezí 1 až 9 testované osobě a ta bude na vjem reagovat stimulem, který je zachycen a odeslán ke zpracování.  Aplikace pak bude schopna zpracovat vstupní data, ty vyhodnotit implementovanými algoritmy, vypočítat skóre pro možná čísla a určit, na které měřená osoba pravděpodobně myslela.

### 1.2 Slovníček definic, pojmů a zkratek

<table>
<thead><td>Zkratka / Výraz</td><td>Popis</td></thead>
<tr><td>EEG</td><td>"Electroencephalography" - proces měření elektrické aktivity na povrchu hlavy.</td></tr>
<tr><td>Epocha</td><td>Pevně dané okolí stimulu v měřeném signálu.</td></tr>
<tr><td>Komponenta P300</td><td>Typ ERP komponenty vznikající při rozhodovacím procesu mozku.</td></tr>
<tr><td>ERP</td><td>"Event related potencial" - zaznamenaná odpověď mozku na nějakou vnímatelnou událost.</td></tr>
</table>

### 1.3 Odkazy na další dokumenty

 * https://docs.google.com/document/d/1gimpqBbgiPabslO3duygEv6Q5XNT2SdJE5AbaxqCkUI/edit?invite=CMu5uIMM – odkaz na dokument s popisem algoritmů pro extrakci příznaku signálu a jeho klasifikaci. Obsahuje odkazy na další dokumenty nebo internetové zdroje.

## 2. Kontext a architektura systému

### 2.1 Kontext systému

Na následujícím digramu je znázorněn kontext systému a jeho využití uživatelem.

![Use-Case diagram](https://cloud.githubusercontent.com/assets/7311292/6747298/7165ff42-ced7-11e4-979d-bac99fb9cb41.png)

### 2.2 Architektura systému, přehled podsystémů

Aktuální systém se obecně skládá z následujících částí:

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

* konfigurační soubory tříd a knihoven na extrakci příznaku a klasifikaci ve formátu _XML_
* soubory s naměřenými daty (pro offline testování aplikace) označené koncovkami _.avg_, _.vhdr_ a _.vmrk_
* soubor s daty pro trénování klasifikačních algoritmů - _set2_

Mezi výstupní data pak patří **logy aplikace** a výstupy procesu **trénování klasifikačních algoritmů** (typycky mají koncovku _.txt_).

## 4. Návrh systému

Systém vyvíjený v rámci tohoto projektu má za úkol zprostředkovat postup pro **extrakci příznaku** ze získaných epoch a následnou **klasifikaci vektoru příznaku**. Úprava stávající aplikace proběhne v balíku _icp.application.classification_, kam budou přidány třídy zajišťující výše zmíněnou funkčnost. Tyto třídy budou sloužit jako **samostatné moduly**, nemělo by být zapotřebí provádět úpravy na okolních již implementovaných třídách. Uživatelské rozhraní poté bude upraveno přidáním potřebné funkčnosti do třídy _MainFrame_ v balíku _icp.online.gui_ a vytvořením nové třídy řešící vytvořené nových ovládacích prvků.

Schéma systému je znázorněno na následujícím diagramu:

![Class diagram](https://cloud.githubusercontent.com/assets/7311292/6771507/0df4ac6e-d0e0-11e4-8dde-e80abffe24d9.png)

### 4.1 Přehled tříd

**Balík _icp.application.classification_:**
* HilbertHuangTransformationFeatureExtraction
* WaveletTransformFeatureExtraction
* MatchingPursuitFeatureExtraction
* KNearestNeighborsClassifier
* LinearDiscriminantAnalysisClassifier
* SVMClassifier
* CorrelationClassifier
* KNearestNeighboursLocal
* LinearDiscriminantAnalysisAlgorithms
* SupportVectorMachines
* Correlation

**Balík _icp.online.gui_:**
* MainFrame
* ClassificationSelector

### 4.2 Třída HilbertHuangTransformFeatureExtraction

Třída implementující již připravené rozhraní _IFeatureExtraction_. Slouží k přípravě vektoru příznaku pomocí algoritmu *Hilbert-Huangovi transformace* z poskytnuté knihovny. Rozhraní stanovuje metody, které bude třída obsahovat.

#### 4.2.1 Konstruktory

Žádný není specifikován (zděděný od třídy _Object_).

#### 4.2.2 Metody

* public double[] extractFeatures(double[][] epoch)

Metoda přejme epochu, kterou po *jednotlivých kanálech (řádkách dvourozměrného pole) předá příslušné metodě z knihovny zajišťující potřebné algoritmy*. Do proměnné typu _double[]_ si pak uloží *vektor extrahovaného příznaku* a tuto hodnotu pak vrátí.

* public int getFeatureDimension()

Metoda vracející *velikost vektoru extrahovaného příznaku*.

### 4.3 Třída WaveletTransformFeatureExtraction

Třída implementující již připravené rozhraní _IFeatureExtraction_. **Slouží k extrakci příznaků** pomocí algoritmu *Diskrétní waveletové transformace* z poskytnuté knihovny. Rozhraní stanovuje metody, které bude třída obsahovat.

#### 4.3.1 Konstruktory

* public WaveletTransformFeatureExtraction()

   Konstruktor, který **nastaví defaultní jméno waveletu**.

* public WaveletTransformFeatureExtraction(int name)

   **Nastaví jméno waveletu získané jako parametr**.

#### 4.3.2 Metody

* public double[] extractFeatures(double[][] epoch)

   Metoda přejme epochu, kterou po *jednotlivých kanálech (řádkách dvourozměrného pole) předá příslušné metodě z knihovny zajišťující potřebné algoritmy*. Do proměnné typu _double[]_ si pak uloží *příznakový vektor* a tuto hodnotu pak vrátí.

* public int getFeatureDimension()

   Metoda vracející **velikost příznakového vektoru**.

* public void setWaveletName(int name)

   Metoda **nastavující jméno waveletu**.

### 4.4 Třída MatchingPursuitFeatureExtraction

Třída implementující již připravené rozhraní _IFeatureExtraction_. Slouží k přípravě vektoru příznaku pomocí algoritmu *MatchingPursuit* z poskytnuté knihovny. Rozhraní stanovuje metody, které bude třída obsahovat.

#### 4.4.1 Konstruktory

* public MatchingPursuitFeatureExtraction()

Bezparametrický konstruktor nastavující počet iterací na výchozí hodnotu(4).

* public MatchingPursuitFeatureExtraction(int numberOfIterations)

Kontruktor umožňující nastavit počet iterací. V každé iteraci je přidán jeden Gaborův atom.

#### 4.4.2 Metody

* public double[] extractFeatures(double[][] epoch)

Metoda přejme epochu, kterou po *jednotlivých kanálech (řádkách dvourozměrného pole) předá příslušné metodě z knihovny zajišťující potřebné algoritmy*. Do proměnné typu _double[]_ si pak uloží *příznakový vektor* a tuto hodnotu pak vrátí.

* public int getFeatureDimension()

Metoda vracející **velikost příznakového vektoru**.

* public int setIterationCount(int iterationCount)

Metoda nastavující počet iterací. V každé iteraci je přidán jeden Gaborův atom.


### 4.5 Třída KNearestNeighboursClassifier

Tato třída bude dědit od _ERPClassifierAdapter_ (programová struktura typu adaptér implementující rozhraní _IERPClassifier_) a řešit konkrétní implementaci jednotlivých metod. Samotný účel třídy je **zprostředkovat algoritmus a metody třídy** _KNearestNeighboursAlgorithms_ pro klasifikaci extrahovaného příznaku.

#### 4.5.1 Konstruktory

* public KNearestNeighboursClassifier()

Bezparametrický konstruktor volající ten parametrický, kterému předá **defaultní počet nejbližších sousedních prvků** (uložený jako konstantní hodnota mezi atributy třídy).

* public KNearestNeighboursClassifier(int k)

Konstruktor, který bude přejímat počet nejbližších sousedních prvků pro klasifikaci příznaku. Bude vytvářet instanci třídy _KNearestNeighboursAlgorithms_ s tím, že jí předá počet nejbližších sousedních prvků.

#### 4.5.2 Metody

* public void setFeatureExtraction(IFeatureExtraction fe)

Metoda pro nastavení **instance třídy pro extrakci příznaku** tomuto klasifikátoru.

* public double classify(double[][] epoch)

Metoda zajišťující klasifikaci vektoru příznaku extrahovaného s předávané epochy. Nejprve je zavolána metoda pro samotnou extrakci, jejíž výsledek je uložen do pole typu _double[]_. S tímto polem se pak dále pracuje pomocí metod třídy _KNearestNeighboursAlgorithms_, která nakonec vrátí výsledek představující **skóre daného příznaku**. Tento výsledek je pak vrácen i touto metodou.

* public void train(List<double[][]> epochs, List<Double> targets, int numberOfiter, IFeatureExtraction fe)

Metoda zajišťující **natrénování algoritmu K Nearest Neighbours** a vytvoření souboru, podle kterého bude probíhat klasifikace.

* public ClassificationStatistics test(List<double[][]> epochs, List<Double> targets)

Metoda zpřístupňující **testovací rozhraní pro tento klasifikátor**. Vrací objekt typu _ClassificationStatistics_ obsahující potřebné výsledky.

* public void save(String file)

Metoda pro uložení výsledku trénování klasifikátoru do souboru.

* public void load(String file)

Metoda pro načtení natrénovaných dat ze souboru pro klasifikaci.

### 4.6 Třída LinearDiscriminantAnalysisClassifier

Tato třída bude dědit od _ERPClassifierAdapter_ (programová struktura typu adaptér implementující rozhraní _IERPClassifier_) a řešit konkrétní implementaci jednotlivých metod. Samotný účel třídy je **zprostředkovat algoritmus a metody třídy** _LinearDiscriminantAnalysisAlgorithms_ pro klasifikaci extrahovaného příznaku.


#### 4.6.1 Konstruktory

* public LinearDiscriminantAnalysisClassifier()

   Bezparamterický konstruktor, který **vytvoří novou instanci třídy _LinearDiscriminantAnalysisAlgorithms_**.

#### 4.6.2 Metody

* public void setFeatureExtraction(IFeatureExtraction fe)

   **Nastavuje klasifikátoru metodu pro extrakci příznaku**, kterou dostane jako parametr.

* public double classify(double[][] epoch)

   Metoda zajišťující **klasifikaci příznakového vektoru** extrahovaného z předávané epochy. Nejprve je zavolána metoda pro samotnou extrakci, jejíž výsledek je uložen do pole typu _double[]_. S tímto polem se pak dále pracuje pomocí metod třídy _LinearDiscriminantAnalysisAlgorithms_, která nakonec vrátí výsledek představující **skóre daného příznaku**. Tento výsledek je pak vrácen i touto metodou.

* public void train(List<double[][]> epochs, List<Double> targets, int numberOfiter, IFeatureExtraction fe)

   Metoda zajišťující **natrénování algoritmu Linear Discriminant Analysis** a vytvoření souboru, podle kterého bude probíhat klasifikace.

* public ClassificationStatistics test(List<double[][]> epochs, List<Double> targets)

   Metoda zpřístupňující **testovací rozhraní pro tento klasifikátor**. Vrací objekt typu _ClassificationStatistics_ obsahující potřebné výsledky.

* public void save(String file)

   Metoda, která volá metodu třídy _LinearDiscriminantAnalysisAlgorithms_ pro **uložení natrénovaného klasifikátoru do souboru**.

* public void load(String file)

   Metoda, která volá metodu třídy _LinearDiscriminantAnalysisAlgorithms_ pro **načtení dat ze souboru pro klasifikaci**.

* public void load(InputStream is)

   Metoda, která volá metodu třídy _LinearDiscriminantAnalysisAlgorithms_ pro **načtení dat v případě on-line použití aplikace**.

### 4.7 Třída SVMClassifier

Tato třída bude dědit od _ERPClassifierAdapter_ (programová struktura typu adaptér implementující rozhraní _IERPClassifier_) a řešit konkrétní implementaci jednotlivých metod. Samotný účel třídy je **zprostředkovat algoritmus a metody třídy** _SupportVectorMachinesAlgorithms_ pro klasifikaci extrahovaného příznaku. Bude využívat knihovny _libsvm_.

#### 4.7.1 Konstruktory

* Doplní se po dalším prozkoumání

#### 4.6.2 Metody

* public double classify(double[][] epoch)

Metoda zajišťující klasifikaci vektoru příznaku extrahovaného s předávané epochy. Nejprve je zavolána metoda pro samotnou extrakci, jejíž výsledek je uložen do pole typu _double[]_. S tímto polem se pak dále pracuje pomocí metod třídy _SupportVectorMachinesAlgorithms_, která nakonec vrátí výsledek představující **skóre daného příznaku**. Tento výsledek je pak vrácen i touto metodou.

* public void train(List<double[][]> epochs, List<Double> targets, int numberOfiter, IFeatureExtraction fe)

Metoda zajišťující **natrénování algoritmu Support Vector Machines** a vytvoření souboru, podle kterého bude probíhat klasifikace.

* public ClassificationStatistics test(List<double[][]> epochs, List<Double> targets)

Metoda zpřístupňující **testovací rozhraní pro tento klasifikátor**. Vrací objekt typu _ClassificationStatistics_ obsahující potřebné výsledky.

* public void save(String file)

Metoda pro uložení výsledku klasifikace do souboru.

* public void load(String file)

Metoda pro načtení dat ze souboru pro klasifikaci.

* public void load(InputStream is)

Metoda pro načtení dat v případě on-line použití aplikace.

### 4.8 Třída CorrelationClassifier

Tato třída bude dědit od _ERPClassifierAdapter_ (programová struktura typu adaptér implementující rozhraní _IERPClassifier_) a řešit konkrétní implementaci jednotlivých metod. Samotný účel třídy je zprostředkovat algoritmus a metody třídy _CorrelationAlgorithms_ pro klasifikaci extrahovaného příznaku.

#### 4.8.1 Konstruktory

* public CorrelationClassifier()

Bezparamterický konstruktor, který vytvoří **novou instanci třídy _CorrelationAlgorithm_**.

#### 4.8.2 Metody

* public void setFeatureExtraction(IFeatureExtraction fe)

**Nastavuje klasifikátoru metodu pro extrakci příznaku**, kterou dostane jako parametr.

* public void train()

Metoda volající metodu _**public void loadP300()**_ ze třídy _CorrelationAlgorithm_.

* public void train(List<double[][]> epochs, List<Double> targets, int numberOfiter, IFeatureExtraction fe)

Přetížená metoda volající metodu **_public void train()_**.

* public double classify(double[][] epoch)

Metoda zajišťující **klasifikaci příznakového vektoru** extrahovaného z předávané epochy. Nejprve je zavolána metoda pro samotnou extrakci, jejíž výsledek je uložen do pole typu _double[]_. Toto pole je pak předáno metodě _public double getScore(double[] feature)_ třídy _CorrelationAlgorithms_, která nakonec vrátí výsledek představující skóre daného příznaku. Tento výsledek je pak vrácen i touto metodou.

* public void load(String file)

Metoda pro načtení natrénovaných dat ze souboru pro klasifikaci.

* public void save(String file)

Metoda pro uložení výsledku trénování klasifikátoru do souboru.


### 4.9 Třída KNearestNeighborsLocal

Tato třída bude obsahovat implementaci algoritmu _K Nearest Neighbours_ a bude poskytovat své metody příslušnému klasifikátoru.

#### 4.9.1 Konstruktory

* public KNearestNeighboursAlgorithms(int k)

Kontruktor přejme počet nejbližších sousedních prvků, podle kterých bude probíhat klasifikace, a inicializuje kolekci pro uložení jednotlivých trénovacích prvků (instance třídy Neighbor).

#### 4.9.2 Metody

* public void addNeighbor(double[] vector, double classValue)

Metoda pro vkládání trénovacích prvků (instance třídy Neighbor), bude volána během trénování klasifikátoru. Přejímá vektor s příznaky a jeho příslušnou klasifikační třídu (target).

* public double getScore(double[] featureVector)

Metoda zajišťující samotnou klasifikaci předávaného vektoru s příznaky. Nejprve si zavolá soukromé metody třídy na vypočtení euklidovských vzdáleností mezi předaným vektorem a vektry v kolekci natrénovaných dat a seřazení těchto trénovacích vektorů podle vypočtené vzdálenosti. Následně provede vyhodnocení podle nastaveného počtu nejbližších sousedů a určí výsledné skóre jako poměr mezi target a non-target sousedy.

* Gettery a settery pro soukromé atributy pro případnou práci s objektem klasifikátoru.
 
### 4.10 Třída LinearDiscriminantAnalysisAlgorithms

Tato třída bude obsahovat implementaci algoritmu _Linear Discriminant Analysis_ a bude **poskytovat své metody příslušnému klasifikátoru**.

#### 4.10.1 Konstruktory

* public LinearDiscriminantAnalysisAlgorithms()

   Bezparametrický konstruktor pro **vytvoření instance této třídy**.

#### 4.10.2 Metody

* public void train(List<double[][]> input, List<Double> targets, IFeatureExtraction fe)

   Metoda, která volá další metody potřebné pro **natrénování klasifikátoru**.

* public double classify(double[] featureVector)

   Metoda pro **klasifikaci _příznakového vektoru_**, která **vrací _double_ pravděpodobnost, s jakou je daný vektor *target* nebo _non-target_**.

* public void save(String file)

   Metoda pro **uložení natrénovaných dat klasifikátoru** potřebných pro klasifikaci do souboru.

* public void load(String file)

   Metoda pro **načtení natrénovaných dat klasifikátoru** potřebných pro klasifikaci ze souboru.

* private void init()

   Metoda volaná metodou _train_, která **inicializuje privátní proměnné třídy** potřebné pro natrénování klasifikátoru.

* private int[] determineSizeOfInput()

   Metoda, která **zjistí velikost matice s trénovacími daty**.

* private void createInputAndTargetMatrix(List<double[][]> input, List<Double> targets, IFeatureExtraction fe)

   Metoda, která **z předaných parametrů vytvoří struktury potřebné k natrénování klasifikátoru**.

* private double[] determineClasses()

   Metoda, která **ze struktury *targets* zjistí, jaké jsou různé cíle**.

* private int determineClassCount()

   Metoda, která **zjistí, kolik je různých cílů**.

* private void calculateW()

   Metoda pro **vytvoření pomocných struktur a vytvoření matice _W_**, která obsahuje koeficienty _Lineární diskriminační analýzy_.

* private double calculateMean(Matrix group, int i, int j)

   Metoda, která **spočte průměr pro jeden sloupec matice**, ale pouze pro ty řádky, které odpovídají právě zpracovávané třídě.

* private double calculateCovariance(Matrix group, int i, int j)

   Metoda, která **vypočítá kovarianci pro jeden sloupec matice**, ale pouze pro ty řádky, které odpovídají právě zpracovávané třídě.

* private Matrix calculateGroup(Matrix group, int i)

   Metoda **zjistí, které řádky odpovídají právě zpracovávané třídě**.

* private void calculateNGroup(Matrix group, int i)

   Metoda **spočítá, kolik řádků patří zpracovávané třídě**.

* private void createW(int i)

   Metoda, která **pro zpracovávanou třídu vytvoří část matice _W_**.

* private Matrix multiplyVectorWithMatrix(Matrix v, Matrix m)

   Metoda pro **násobení matice vektorem**.

* private void calculateL()

   Metoda, která **spočítá matici _L_ pro právě klasifikovaný vektor**.

* private void calculateP()

   Metoda, která **spočítá pravděpodobnostní matici _P_ pro právě klasifikovaný vektor**.

* private Matrix createExpL()

   Metoda, která **vytvoří matici _expL_**, která **má prvkek (i, j) s hodnotou _e^L(i, j)_**.

* private void createSumL(Matrix expL, Matrix sumL)

   **Vytvoří matici, která má prvky rovny součtům jednotlivých řádků matice _L_**.

* private void createRepmatL(Matrix repmatL, Matrix sumL)

   **Vytvoří matici, která bude mít vedle sebe dvě matice _sumL_**.

### 4.11 Třída SupportVectorMachinesAlgorithms
Třída, která bude obsahovat implementaci algoritmu _Support Vector Machines_ a bude poskytovat své metody příslušnému klasifikátoru.

#### 4.11.1 Konstruktory

* Doplní se po dalším prozkoumání

#### 4.11.2 Metody

* Doplní se po dalším prozkoumání

### 4.12 Třída CorrelationAlgorithms

Třída, která bude implementovat algoritmus pro korelaci signálů a bude poskytovat své metody příslušnému klasifikátoru.

#### 4.12.1 Konstruktory

* public CorrelationAlgorithms()

Prázdný bezparametrický konstruktor.

#### 4.12.2 Metody

* public double getScore(double[] feature)

Metoda zajišťující samotnou klasifikaci předávaného vektoru s příznaky. Nejprve zkontroluje, jestli signál uložený v privátním atributu _double[] signal1_ je kratší než signál v _double[] signal2_, pokud ne, signály prohodí pomocí privátní metody _void switchSignals()_. Potom _signal1_ posouvá po _signal2_ a pro každý posun vypočítává skalární součin. Podíl největšího skalárního součinu a cílového (tedy skalární součit _signal1_ se sebou samým) je vrácen touto metodou jako skóre daného příznakového vektoru.

* private void switchSignals()

Metoda prohazující obsah proměnné _signal1_ a _signal2_. Pro možnost posouvání signálu je předpoklad, že kratší signál je v proměnné _signal1_.

* public void loadP300()

Načítá vzorovou vlnu P300 ze souboru do proměnné _double[] signal1_.

* private double countGoalRating(double[] signal)

Vypočítá a vrátí skalární součin předaného signálu se sebou samým.

### 4.13 Třída MainFrame

Třída _MainFrame_ je již stávající aplikací implementována, naším cílem bude **přidat odkaz a vytvořit instanci pro naší vlastní část GUI** (třída _GUIForParameters_)

#### 4.13.1 Konstruktory

* public MainFrame()

Již implementovaný kontruktor, nemělo by být zapotřebí do něj zasahovat.

#### 4.13.2 Metody

* public void setClassifier(IERPClassifier classifier)

Metoda pro **nastavení konkrétního klasifikátoru**, bude volána v rámci nějaké akce na novém GUI. Zároveň bude zapotřebí zrušit parametr _final_ u atributu pro uchování klasifikátoru. 

Pozn.: v konstruktoru je aktuálně přiřazen jeden z již implementovaných klasifikátorů... ten bude nastaven defaultně pro případ, že uživatel pomocí GUI, žádný nezvolí.

* public void setFeatureExtraction(IFeatureExtraction fe)

Metoda pro **nastavení konkrétní instance třídy pro extrakci příznaku danému klasifikátoru**. Bude z ní zavolána metoda _public void setFeatureExtraction(IFeatureExtraction fe)_ z daného klasifikátoru.

Pozn.: podobně jako u klasifikátoru je i u extrakce příznaku jedna z jichž implementovaných tříd přiřazena defaultně v konstruktoru.

### 4.14 Třída GUIForParameters

Bude doplněno po zpracování návrhu GUI.

#### 4.14.1 Konstruktory

#### 4.14.2 Metody

## 5. Přiřazení tříd/modulů programátorům

<table>
<thead><td>Třída</td><td>Programátor</td></thead>
<tr><td>HilbertHuangTransformationFeatureExtraction</td><td>Michal Medek / Vladimír Láznička</td></tr>
<tr><td>WaveletTransformFeatureExtraction</td><td>Jaroslav Klaus</td></tr>
<tr><td>MatchingPursuitFeatureExtraction</td><td>Karel Šilhavý</td></tr>
<tr><td>KNNClassifier</td><td>Vladimír Láznička</td></tr>
<tr><td>LinearDiscriminantAnalysisClassifier</td><td>Jaroslav Klaus</td></tr>
<tr><td>SVMClassifier</td><td>Michal Medek</td></tr>
<tr><td>CorrelationClassifier</td><td>Karel Šilhavý</td></tr>
<tr><td>KNearestNeighbours</td><td>Vladimír Láznička</td></tr>
<tr><td>LinearDiscriminantAnalysisAlgorithms</td><td>Jaroslav Klaus</td></tr>
<tr><td>SupportVectorMachines</td><td>Michal Medek</td></tr>
<tr><td>Correlation</td><td>Karel Šilhavý</td></tr>
<tr><td>MainFrame</td><td>Vladimír Láznička</td></tr>
<tr><td>ClassificationSelector</td><td>Michal Medek</td></tr>
</table>