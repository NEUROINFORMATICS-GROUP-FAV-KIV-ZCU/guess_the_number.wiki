# Hromadné centrum moudrosti :-)

_Sem dávejte různé výsledky z vašich analýz a poznatky, co jste objevili během vývoje._

##Rozcestník:

* [Obsah souboru .gitignore](#obsah-souboru-gitignore)

* [Detaily ke struktuře programu a vztahu mezi jednotlivými třídami](#detaily-ke-struktu%C5%99e-programu-a-vztahu-mezi-jednotliv%C3%BDmi-t%C5%99%C3%ADdami)

 * [Třída MainFrame](#t%C5%99%C3%ADda-mainframe)

 * [Třídy klasifikátorů](#t%C5%99%C3%ADdy-klasifik%C3%A1tor%C5%AF)

 * [Třídy pro extrakci příznaku](#t%C5%99%C3%ADdy-pro-extrakci-p%C5%99%C3%ADznaku)

* [Návrh GUI](#n%C3%A1vrh-gui)

___


## Obsah souboru .gitignore

Obsah souboru **.gitignore** by měl být pro náš projekt takový (pokud na něco dalšího narazíme, bude to přidáno):

`/bin`

`/log`

`.classpath`

`.gitignore`

`.project`

`.settings/`

`data/best_class_2_650.txt`

`data/train/set2.eeg`

`data/train/set2.vhdr`

`data/train/set2.vmrk`

Pozn.: soubor by měl být umístěn v kořenovém adresáři projektu.
___

## Detaily ke struktuře programu a vztahu mezi jednotlivými třídami

### Třída _MainFrame_:
Tady budeme řešit **uživatelské rozhraní a obecně použití našich klasifikátorů**. Důležitá je pro nás proměnná _private final IERPClassifier classifier_, do které pak v **konstruktoru** třídy přiřadíme instanci konkrétního klasifikátoru (momentálně je tam instance _MLPClassifier_). Klasifikátoru se pak předá "trénovací soubor", cesta k němu je v proměnné _Const.TRAINING_FILE_NAME_. Dál se založí instance třídy pro **extrakci příznaku** a ta se příslušným **setem** přiřadí instanci klasifikační třídy.

Až budeme vytvářet GUI, kde bude možnost si vybírat kombinaci klasifikátoru a metody pro extrakci příznaku, budeme tyto dvě proměnné přiřazovat dynamicky. Ohledně vytváření GUI - v metodě _private JMenuBar createMenu()_ si pak přidáme vlastní _JMenuItem_, co nám bude otevírat nějaké naše okno s nastavením. Toto okno pak bude mít nějspíš vlastní třídu, ve které se vyřeší veškeré další prvky a interakce s klasifikátory. Tato třída pak bude v balíku _icp.online.gui_.

### Třídy klasifikátorů:
Každý klasifikátor (celkem budou 4) bude reprezentován třídou dědící od _ERPClassifierAdapter_. Pokud bude implementace konkrétního klasifikačního algoritmu vyžadovat větší prostor než jednu metodu, **bude se pro něj vytvářet další extra třída**, jejíž metody se pak budou volat z té zmíněné.

Důležitá je pro nás zejména metoda _public double classify(double[][] epoch)_, která přijme dvourozměrné pole reprezentující **1 epochu** získanou z naměřeného signálu. První index značí **kanál** a na druhém se pak nachází konkrétní **hodnota napětí**. V této metodě se  bude jednak volat metoda ze třídy na **extrahování příznaku** (předá se jí zmíněná epocha), která vrátí **vektor příznaku** (více o něm v rozpisu tříd pro extrakci příznaku) a ten se pak zpracuje příslušným algoritmem pro klasifikaci. Metoda pak bude vracet **1 double** představující skóre pro zpracovaný příznak.

Dále bude zapotřebí metoda _public void train(List<double[][]> epochs, List<Double> targets, int numberOfIter, IFeatureExtraction fe)_, která bude spouštět trénovaní algoritmu. **List s epochami** je asi celkem zřejmý, _List<Double> targets_ pak obsahuje *předpokládané výsledky klasifikace pro každou epochu*, podle kterých trénování algoritmu proběhne, _int numberOfIter_ je pak počet iterací, pro který bude trénování probíhat (čím více iterací, tím lépe natrénovaný algoritmus), a nakonec parametr s *instancí třídy pro extrahování příznaku* je asi také jasný. Trénování jako takové závisí na konkrétním algoritmu, jeho implementace bude popsána časem.

Ostatní metody ve třídě jsou celkem zřejmé a v podstatě je stačí použít z již implementovaných klasifikátorů. Veškeré třídy řešící klasifikaci přidávat normálně do balíku _icp.application.classification_.

### Třídy pro extrakci příznaku:
Pro každou ze 3 metod extrakce příznaku (WT, MP a HHT) bude vytvořena třída implementující rozhraní _IFeatureExtraction_. Důležitá je zde zejména metoda _public double[] extractFeatures(double[][] epoch)_, ve které bude vytvořeno **jednorozměrné pole typu double** představující **vektor příznaku**. Velikost tohoto vektoru bude záviset na parametrech pro konkrétní způsob extrakce, nicméně přinejmenším **pole s počtem kanálů** se asi lišit nebude, takže může být natvrdo umístěno v kódu - _private static final int[] CHANNELS = {1, 2, 3}_.

Způsob zápisu konkrétních hodnot do tohoto vektoru se bude zase lišit podle konkrétního způsobu extrakce, nicméně obecně vzato se jedná o postupné zpracovávání pole _double[][] epoch_, kde se v rámci prvního indexu prochází podle počtu kanálů (pro nás 3) a jednotlivé jeho "řádky" se pak řeší daným algoritmem a jeho metodami. Pro lepší představu se podívejte do již vytvořených tříd pro extrakci.

Poslední metoda - _public int getFeatureDimension()_ - pak slouží k vrácení velikosti vektoru příznaku, který se bude získávat výše zmíněnou metodou. Třídy pro extrakci budou umístěna v balíku _icp.application.classification_ spolu se třídami pro klasifikaci.

___

## Návrh GUI

Ve třídě `MainFrame` se přidělá do `MenuBar` nové `FileMenu` (např. nazvané `Settings`), ve kterém bude `MenuItem` _Feature Extractor_ a _Classifier_. Po kliknutí na jednu z položek se otevře dialogové okno s možnostmi výběru klasifikátoru nebo extraktoru a jeho parametrů. Klasifikátor a / nebo extraktor se nastaví do používaných proměnných ve třídě `MainFrame` a do nové proměnné `boolean changed` se nastaví, zda proběhla nějaká změna a tudíž je potřeba klasifikátor natrénovat.

## Doplnění funkčnosti pro GUI (VL)

Do MainFrame přidat dvě metody: _setCurrentClassifier(IERPClassifier classifier)_ a _setCurrentFeatureExtraction(IFeatureExtraction fe)_. Ty budou přepínat konkrétní algoritmy, jakmile GUI komponenta pro jejich přepínání (prostřednictvím nějaké své metody na tlačítku) pošle příkaz.

Pro nastavování parametrů pro tyto algoritmy bude zapotřebí k příslušné části GUI implementovat část, která bude kontrolovat jejich **správné zadání**. Příklad - chci nastavit rozmezí vzorků, pro které budu provádět extrakci epochy - první index nesmí mít vyšší hodnotu než ten poslední. Pro nastavení parametrů se použije **parametrický konstruktor / settery implementované v jednotlivých třídách obsahující klasifikátory / extraktory**. Při změně parametrů se bude klasifikátor / extraktor zakládat znovu, je třeba jej stejně natrénovat, není tedy nutné mít pro všechno settery, když zmíněné parametry budou v kontruktoru.


## Nastavovací parametry pro GUI

### HHTFeatureExtraction

* _minSample_: přes setter _public void setMinSample(int minSample)_; vrací _IllegalArgumentException_, pokud není v intervalu [ 0, EPOCH_SIZE ]

* _maxSample_: přes setter _public void setMaxSample(int maxSample)_; vrací _IllegalArgumentException_, pokud není v intervalu [ 0, EPOCH_SIZE ]

Pozn.: je třeba zajistit, aby platilo vždy (než se zavolají ty settery) **minSample < maxSample**

* _sampleWindowSize_: přes setter _public void setSampleWindowSize(int sampleWindowSize)_; vrací _IllegalArgumentException_, pokud není v intervalu ( 0, EPOCH_SIZE ]

* _sampleWindowShift_: přes setter _public void setSampleWindowShift(int sampleWindowShift)_; vrací _IllegalArgumentException_, pokud není v intervalu ( 0, EPOCH_SIZE )

Pozn.: je třeba zajistit, aby platilo vždy (než se zavolají ty settery) **sampleWindowShift <= sampleWindowSize**

* _amplitudeThreshold_: přes setter _public void setAmplitudeThreshold(double amplitudeThreshold)_; nevrací žádnou vyjímku

* _minFreq_: přes setter _public void setMinFreq(double minFreq)_; vrací IllegalArgumentException při hodnotě <= 0.0

* _maxFreq_: přes setter _public void setMaxFreq(double minFreq)_; vrací IllegalArgumentException při hodnotě <= 0.0

Pozn.: je třeba zajistit, aby platilo vždy (než se zavolají ty settery) **minFreq <= maxFreq**

Pozn.: dodatečně je třeba zajistit, aby platilo **(maxSample - minSample) <= EPOCH_SIZE**, **sampleWindowSize <= (maxSample - minSample)** a **minSample >= SKIP_SAMPLES**

* _typeOfFeatures_: přes setter _setTypeOfFeatures(int typeOfFeatures)_; jako hodnoty jsou tam na to připraveny **public** konstanty _AMPLITUDE_FEATURES_ a _FREQUENCY_FEATURES_, je třeba zajistit, aby nešly volit jiné (třeba přes výběrový seznam)

### KNNClassifier

* _k_cnt_: přes konstruktor _public KNNClassifier(int k)_; mělo by se vkládat vždycky alespoň 1