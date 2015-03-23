# OBJEKTOVÝ NÁVRH APLIKACE

## Předzpracování a klasifikace signálu pro aplikaci Hádání čísel

###Tým:  _Ztraceni_
___

###Členové:

Šéf - **Jitka Fürbacherová**, E-mail - jitka@students.zcu.cz

Člen - **Anežka Jáchymová**, E-mail - anezka@students.zcu.cz

Člen - **Jan Vampol**, E-mail -  vampolj@students.zcu.cz

Člen - **Michal Veverka**, E-mail - mveverka@students.zcu.cz
___
**Verze:** 1.0
___

###Obsah

[1. Úvod](#1-%C3%9Avod)

+ [1.1 Účel systému](#11-%C3%9A%C4%8Del-syst%C3%A9mu)

+ [1.2 Slovníček definic, pojmů a zkratek](#12-slovn%C3%AD%C4%8Dek-definic-pojm%C5%AF-a-zkratek)

+ [1.3 Odkazy na další dokumenty](#13-odkazy-na-dal%C5%A1%C3%AD-dokumenty)

[2. Kontext a architektura systému](#2-kontext-a-architektura-syst%C3%A9mu)

+ [2.1 Kontext systému](#21-kontext-syst%C3%A9mu)

+ [2.2 Architektura systému, přehled podsystémů](#22-architektura-syst%C3%A9mu-p%C5%99ehled-podsyst%C3%A9m%C5%AF)

+ [2.2.1 icp](#221-icp)

+ [2.2.2 icp.algorithm.math](#222-icp.algorithm.math)

+ [2.2.3 icp.application.classfication](#223-icp.application.classfication)

+ [2.2.4 icp.application.classfication.test](#224-icp.application.classfication.test)

+ [2.2.5 icp.online.app](#225-icp.online.app)

+ [2.2.6 icp.online.app.dataobjects](#226-icp.online.app.dataobjects)

+ [2.2.7 icp.online.gui](#227-icp.online.gui)

+ [2.2.8 icp.online.tcip](#228-icp.online.tcip)

+ [2.2.9 icp.online.tcip.objects](#229-icp.online.tcip.objects)

+ [2.3 Zvolená technologie, programovací jazyk ad., důvody](23-zvolen%C3%A1-technologie-programovac%C3%AD-jazyk-ad-d%C5%AFvody)

[3. Typy informací zpracovávané systémem](#3-typy-informac%C3%AD-zpracov%C3%A1van%C3%A9-syst%C3%A9mem)

[4. Návrh systému](#4-n%C3%A1vrh-syst%C3%A9mu)

+ [4.1 Přehled tříd](#41-p%C5%99ehled-t%C5%99%C3%ADd)

+ [4.2 ROZHRANÍ IARTIFACTDETECTION](#42-ROZHRANI-IARTIFACTDETECTION)

 + [4.2.1 Metody](#421-metody)

+ [4.3 Třída AMPLITUDEARTIFACTDET](#43-t%C5%99%C3%ADda-AMPLITUDEARTIFACTDET)

 + [4.3.1 Konstruktory](#431-konstruktory)

+ [4.4 Třída GRADIENTARTIFACTDET](#44-t%C5%99%C3%ADda-GRADIENTARTIFACTDET)

 + [4.4.1 Konstruktory](#441-konstruktory)

+ [4.5 Třída KCORRELATIONARTIFACTDET](#45-t%C5%99%C3%ADda-CORRELATIONARTIFACTDET)

 + [4.5.1 Konstruktory](#451-konstruktory)

+ [4.6 Třída FREQUENCEFILTER](#46-t%C5%99%C3%ADda-FREQUENCEFILTER)

 + [4.6.1 Konstruktory](#461-konstruktory)

 + [4.6.2 Metody](#462-metody)

[5. Přiřazení tříd/modulů programátorům](#5-p%C5%99i%C5%99azen%C3%AD-t%C5%99%C3%ADdmodul%C5%AF-program%C3%A1tor%C5%AFm)
___



## 1. Úvod

Tento dokument popisuje návrh softwarového systému, který je cílem našeho projektu. Jedná se o doplnění funkčnosti do programu Hádání čísel, který nám poskytl zadavatel projektu. V dokumentu je popsán základní účel programu a našeho zadání, možné případy užití programu, návrh implementace a připojení našeho řešení do celého systému.

### 1.1 Účel systému

Program Hádání čísel je jednoduchá aplikace pro demonstraci rozhraní mozek-počítač (BCI). Testovaná osoba sedí ve zvukotěsné komoře, kde je jí snímán elektroencefalografický (EEG) signál. Osoba si myslí číslo v rozmezí 1 – 9 a na monitoru se tato čísla zobrazují v náhodném pořadí. Úkolem aplikace je uhodnout myšlené číslo z naměřeného EEG signálu.

Naším úkolem je implementace algoritmů pro zlepšení detekce a odstranění artefaktů z EEG signálu za účelem možného zvýšení přesnosti odhadu myšleného čísla a integrace algoritmů do aplikace Hádání čísel. Posledním úkolem je testování aplikace na reálných offline a online datech a sjednocení těchto dat.

Celý projekt je vyvíjen zaměstnanci a studenty katedry informatiky Západočeské univerzity pro akademické účely. Žádná část projektu tedy nemá komerční charakter.

### 1.2 Slovníček definic, pojmů a zkratek

**artefakt** - naměřený EEG signál nepocházející z mozkové aktivity (způsobený fyzickou aktivitou např. mrkáním, nebo technickou příčinou)

**EEG signál** - elektrická aktivita centrálního nervového systému

**epocha** - část EEG signálu v pevně daném okolí stimulu

**marker** - označuje dobu, ve které byl vyslán stimul

### 1.3 Odkazy na další dokumenty

[[1] VisionRecorder manual](http://campus.uni-muenster.de/fileadmin/einrichtung/biomag/EEG-Labor/VisionRecorderManual.doc)

## 2. Kontext a architektura systému

### 2.1 Kontext systému

Program Hádání čísel je vyvíjen především pro akademické účely. Jeho úkolem je zpracování EEG dat a uhodnutí myšleného čísla. Na následujícím obrázku jsou vidět možné případy užití programu (obr. 1):

[[images/Use_case_diagram.jpg]] **Obrázek 1. Use case diagram programu Hádání čísel**


### 2.2 Architektura systému, přehled podsystémů

Jelikož celý náš projekt bude součástí programu Hádání čísel, popisuje tato část objektového návrhu právě program, dodaný zadavatelem projektu. Celý program obsahuje následující balíky a podbalíky:

### 2.2.1 icp

Obsahuje třídu s konstantami a hlavní třídu s metodou `main()`.

### 2.2.2 icp.algorithm.math

Obsahuje matematické algoritmy nutné pro prácí se signálem a klasifikátory.

### 2.2.3 icp.application.classification

Obsahuje jednotlivé klasifikátory. Každý klasifikátor má vlastní třídu.

### 2.2.4 icp.application.classification.test

Obsahuje třídy pro testování a správnou konfiguraci klasifikátorů.

### 2.2.5 icp.online.app

Zde se nachází třídy, které spravují práci s daty a k tomu využívají třídy z balíku _icp.online.tcpip_.

### 2.2.6 icp.online.app.DataObjects

Obsahuje pouze dvě pomocné třídy pro komunikaci s _observery_.

### 2.2.7 icp.online.gui

Zde se nachází třídy zajišťující grafické uživatelské rozhraní programu.

### 2.2.8 icp.online.tcpip

Obsahuje třídy pro příjem a práci s online daty. Pro jejich příjem je použita třída `Socket`.

### 2.2.9 icp.online.tcpip.objects

Obsahuje entitní třídy pro reprezentaci online dat. Více v sekci 3.2 Online data.
	
Zjednodušený UML diagram tříd je vidět na následujícím obrázku (obr. 2):

[[images/UML.jpg]] 
**Obrázek 2. UML diagram tříd programu Hádání čísel (v diagramu chybí z důvodu nepřehlednosti některé třídy)**

### 2.3 Zvolená technologie, programovací jazyk, důvody

Zadavatel výslovně vyžaduje Javu JDK 1.6. Toto omezení je dáno tím, že program Hádání čísel musí běžet na počítači v laboratoři, na kterém je nainstalován JRE 1.6. Dalším požadavkem je psaní javadoc komentářů v anglickém jazyce a dodržování základních programovacích syntaktických konvencí jako je například odsazování a volení vhodného pojmenování pro proměnné.

Program využívá data naměřená pomocí programu VisionRecorder. Jeho manuál můžete nalézt zde [1].

Pro vývoj celého projektu je vyžadován verzovací systém Git.

## 3. Typy informací zpracovávané systémem

Program pracuje pouze se vstupními soubory, žádné výstupní soubory generovány nejsou. Vstupní soubory mají dvě formy v závislosti na použitých vstupních datech, jelikož program umožňuje práci s offline i online daty.

### 3.1 Offline data

Při práci s offline daty jsou EEG data uložena ve třech souborech: hlavičkový soubor s příponou `.vhdr`, soubor s markery s příponou `.vmrk` a soubor s EEG daty s příponou `.eeg`.

Hlavičkový soubor je ASCII soubor formátu Windows INI. Popisuje daný EEG signál, jak byl měřen a jakým způsobem je uložen. Soubor obsahuje klíčová slova a k nim přiřazené hodnoty. Tento soubor může vypadat následovně:

`Brain Vision Data Exchange Header File Version 1.0`

`; Data created by the Vision Recorder`


`[Common Infos]`

`Codepage=UTF-8`

`DataFile=blastnice_20141023_21.eeg`

`MarkerFile=blastnice_20141023_21.vmrk`

`DataFormat=BINARY`

`; Data orientation: MULTIPLEXED=ch1,pt1, ch2,pt1 ...`

`DataOrientation=MULTIPLEXED`

`NumberOfChannels=3`

`; Sampling interval in microseconds`

`SamplingInterval=1000`


`[Binary Infos]`

`BinaryFormat=IEEE_FLOAT_32`


`[Channel Infos]`

`; Each entry: Ch<Channel number>=<Name>,<Reference channel name>,`

`; <Resolution in "Unit">,<Unit>, Future extensions..`

`; Fields are delimited by commas, some fields might be omitted (empty).`

`; Commas in channel names are coded as "\1".`

`Ch1=Fz,,0.0488281,ÂµV`

`Ch2=Cz,,0.0488281,ÂµV`

`Ch3=Pz,,0.0488281,ÂµV`


`[Comment]`


`A m p l i f i e r  S e t u p`

`============================`

`Number of channels: 3`

`Sampling Rate [Hz]: 1000`

`Sampling Interval [ÂµS]: 1000`


`Channels`
--------
`#     Name      Phys. Chn.    Resolution / Unit   Low Cutoff [s]   High Cutoff [Hz]   Notch [Hz]    Gradient  `       

`Offset`

`1     Fz          14         0.0488281 ÂµV             DC                0              Off`

`2     Cz          15         0.0488281 ÂµV             DC                0              Off`

`3     Pz          16         0.0488281 ÂµV             DC                0              Off`


`S o f t w a r e  F i l t e r s`
==============================

`#     Low Cutoff [s]   High Cutoff [Hz]   Notch [Hz]`

`1      Off              45                 Off`

`2      Off              45                 Off`

`3      Off              45                 Off`


`Data / Ref / Gnd Electrodes Selected Impedance Measurement Range: 0 - 5 kOhm`

`Impedance [kOhm] at 12:07:50 :`

`Fz:           0`

`Cz:           0`

`Pz:           1`

`Ref:          1`

`Gnd:          1 `

První řádka identifikuje hlavičkový soubor a je povinná. Další řádky obsahují jednotlivá klíčová slova a k nim přiřazené hodnoty. 

Soubor s markery obsahuje informace o jednotlivých markerech a má stejnou podobu jako hlavičkový soubor. Může vypadat například takto:

Brain Vision Data Exchange Marker File, Version 1.0

`[Common Infos]`

`Codepage=UTF-8`

`DataFile=blastnice_20141023_21.eeg`


`[Marker Infos]`

`; Each entry: Mk<Marker number>=<Type>,<Description>,<Position in data points>,`

`; <Size in data points>, <Channel number (0 = marker is related to all channels)>`

`; Fields are delimited by commas, some fields might be omitted (empty).`

`; Commas in type or description text are coded as "\1".`

`Mk1=New Segment,,1,1,0,20141023120813809292`

`Mk2=Stimulus,S  8,9877,0,0`

`Mk3=Stimulus,S  7,11390,0,0`

`Mk4=Stimulus,S  9,12903,0,0`

`Mk5=Stimulus,S  8,14416,0,0`

`Mk6=Stimulus,S  7,15929,0,0`

`Mk7=Stimulus,S  3,17443,0,0`

`Mk8=Stimulus,S  3,18956,0,0`

`Mk9=Stimulus,S  7,20469,0,0`

`Mk10=Stimulus,S  8,21982,0,0`

### 3.2 Online data

Program Hádání čísel dokáže vyhodnocovat i online data přijímaná z programu VisionRecorder pomocí vzdáleného přístupu (Remote data access - RDA). Tato data jsou předávána pomocí TCP/IP. Je možné použít data 16-bitová (port 51234) nebo 32-bitová (port 51244), podle použitého portu. Náš program využívá data 32-bitová.
VisionRecorder posílá jednotlivé datové bloky s EEG daty, přičemž každý takový blok obsahuje zprávu RDA_MessageHeader a jeden ze 4 dalších typů zpráv. RDA_MessageHeader obsahuje následující hodnoty:

**uid** - 128-bitová konstanta, označující začátek bloku

**nSize** - délka bloku

**nType** - typ zprávy

Existují čtyři různé typy zpráv.

### 3.2.1 RDA_MessageStart (nType = 1)

Odeslána na začátku vysílání. Kromě _RDA\_MessageHeader_ podává ještě další informace o příchozích datech:

_nChannels_ - počet kanálů

_dSamplingInterval_ - sběrný interval v µS

_dResolution_ - pole obsahující sensitivitu jednotlivých kanálů v µV

_sChannelNames_ - jména kanálů jako jeden řetězec, jednotlivá jména jsou oddělena pomocí null

### 3.2.2 RDA\_MessageData (nType = 2)

Tato zpráva je vyslána pouze při použití portu 51234 pro 16-bitová data. Program Hádání čísel však k připojení používá port 51244 a 32-bitová data, která budou popsána dále.

### 3.2.3 RDA\_MessageStop (nType = 3)

Zpráva RDA_MessageStop se zkládá pouze z _RDA\_MessageHeader_ a oznamuje ukončení vysílání.

### 3.2.4 RDA\_MessageData32 (nType = 4)

Tato zpráva přenáší samotná EEG data, v tomto případě 32-bitová a markery _(RDA\_Marker)_. Tato zpráva obsahuje následující hodnoty:

_nBlock_ - obsahuje číslo tohoto bloku od začátku vysílání

nPoints_ - udává počet dat v tomto bloku

_nMarkers_ - udává počet markerů v tomto bloku

_fData[]_ - samotná EEG data v 32-bitovém IEEE floating point formátu. Počet hodnot odpovídá násobku _nPoints * 
RDA\_MessageStart.nChannels_


Tato zpráva dále obsahuje pole markerů typu _RDA\_Marker_. Tento objekt obsahuje následující informace:

_nSize_ - velikost markeru v bytech

_nPosition_ - relativní pozice markeru v bloku dat

_nPoints_ - počet bodů pokrytých tímto markerem

_nChannel_ - číslo kanálu, ke kterému tento marker patří

_sTypeDesc_ - typ a popis markeru jako text zakončený null


Více se můžete dozvědět v manuálu k programu _VisionRecorder_ [1].

## 4. Návrh systému

### 4.1 Přehled tříd

-IArtifactDetection

-AmplitudeArtifactDet

-GradientArtifactDet

-CorrelationArtifactDet

-FrequenceFilter

### 4.2 Rozhrani IArtifactDetection

Rozhraní, které implementují třídy pro detekci artefaktů. Detekce artefaktů probíhá před klasifikací. Každá třída implementující toto rozhraní má metodu pro detekci artefaktu v poli hodnot.

### 4.2.1 Metody

-public double[] detectArtifact(double[][] epoch)

### 4.3 Třída AmplitudeArtifactDet

Třída detekce artefaktů pomocí amplitudové metody. Tato metoda hledá artefakty na základě nadměrné výchylky amplitudy. Maximální výchylka se zadá v kontruktoru třídy. Implementuje rozhraní IArtifactDetection.

### 4.3.1 Kontruktory

-public AmplitudeArtifactDet() - defaultní konstruktor

-public AmplitudeArtifactDet(double maxDiff) - parametrizovaný konst.

### 4.4 Třída GradientArtifactDet

Třída pro detekci artefaktů pomocí gradientní metody. Při té dochází k průměrování několika po sobě jdoucích záznamů. Implementuje rozhraní IArtifactDetection.

### 4.4.1 Konstruktory

-public GradientArtifactDet() - defaultní konstruktor

-public GradientArtifactDet(int count) - parametrizovaný konst. 

### 4.5 Třída CorrelationArtifactDet

Třída pro detekci artefaktů pomocí metody korelace. Při této metodě se vygeneruje gaussova křivka a zadá se maximální možná výchylka od této křivky. Následně se projdou všechny hodnoty zda splňují zadanou podmínku. Implementuje rozhraní IArtifactDetection.

### 4.5.1 Konstruktory

-public CorrelationArtifactDet() - defaultní kontruktor
-public CorrelationArtifactDet(double maxDiff) - parametrizovaný konst.

### 4.6 Třída FrequenceFilter

Třída pro vytváření filtrů na základě zadané frekvence. Umožňuje nastavení pro filtrování pomocí horní propusti, dolní propusti, nebo pásmové propusti. Implementuje rozhraní IFilter.

### 4.6.1 Konstruktory

-public FrequenceFilter(int freq)

### 4.6.2 Metody

-public double getOutputSample(double inputSample)

### 5. Přiřazení tříd/modulů programátorům

Jan Vampol - **IArtifactDetection, AmplitudeArtifactDet, FrequenceFilter**

Michal Veverka - **GradientArtifactDet, CorrelationArtifactDet**