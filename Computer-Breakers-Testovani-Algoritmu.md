# Testování použitých/implementovaných algoritmů pro extrakci příznaků a klasifikaci

___
## Obsah

[1. Úvod, členění dokumentu](#1-%C3%9Avod-%C4%8Dlen%C4%9Bn%C3%AD-dokumentu)

[2. Schéma testování](#2-sch%C3%A9ma-testov%C3%A1n%C3%AD)

[3. Testovací reference - defaultní nastavení aplikace](#3-testovac%C3%AD-reference---defaultn%C3%AD-nastaven%C3%AD-aplikace)

[4. Testy algoritmů pro extrakci příznaků](#4-testy-algoritm%C5%AF-pro-extrakci-p%C5%99%C3%ADznak%C5%AF)

+ [4.1 Waveletová transformace](#41-waveletov%C3%A1-transformace)

+ [4.2 Matching Pursuit](#42-matching-pursuit)

+ [4.3 Hilbert-Huangova tranformace](#43-hilbert-huangova-tranformace)

[5. Testy algoritmů pro klasifikaci](#5-testy-algoritm%C5%AF-pro-klasifikaci)

+ [5.1 K Nearest Neighbours](#51-k-nearest-neighbours)

+ [5.2 Linear Discriminant Analysis](#52-linear-discriminant-analysis)

+ [5.3 Support Vector Machines](#53-support-vector-machines)

+ [5.4 Korelace](#54-korelace)

[6. Závěr](#6-z%C3%A1v%C4%9Br)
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

Vzhledem k nedeterministické povaze klasifikátoru je zde třeba provést měření několikrát (v tomto případě pětkrát) se stejnými parametry. Jako parametry se zde budou měnit pouze vlastnosti extrakce příznaků, konkrétně se jedná o **počet vzorků** (EPOCH_SIZE), který chceme s epochy získat, **počet vzorků od počátku epochy**, který se bude ignorovat (SKIP_SAMPLES) a **poměr podvzorkování** extrahovaného vektoru s příznaky (DOWN_SMPL_FACTOR). Cílem je zkusit vliv těchto parametrů na přesnost klasifikátoru, přičemž je důležité vzít do úvahy vlastnosti ERP komponenty P300 (od jakého vzorku by se měla vyskytovat, kolik vzorků obsahuje...).

**Výsledky měření:**

1. EPOCH_SIZE=650, SKIP_SAMPLES=0, DOWN_SMPL_FACTOR=2
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>598</td><td>49</td><td>48.03921568627451</td></tr>
<tr><td>2</td><td>651</td><td>55</td><td>53.92156862745098</td></tr>
<tr><td>3</td><td>712</td><td>62</td><td>60.78431372549019</td></tr>
<tr><td>4</td><td>695</td><td>60</td><td>58.82352941176471</td></tr>
<tr><td>5</td><td>472</td><td>38</td><td>37.254901960784316</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=150, DOWN_SMPL_FACTOR=2
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>430</td><td>35</td><td>34.31372549019608</td></tr>
<tr><td>2</td><td>565</td><td>48</td><td>47.05882352941176</td></tr>
<tr><td>3</td><td>580</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>4</td><td>599</td><td>50</td><td>49.01960784313725</td></tr>
<tr><td>5</td><td>623</td><td>54</td><td>52.94117647058824</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=150, DOWN_SMPL_FACTOR=4
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>552</td><td>44</td><td>43.13725490196079</td></tr>
<tr><td>2</td><td>567</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>3</td><td>540</td><td>46</td><td>45.09803921568628</td></tr>
<tr><td>4</td><td>530</td><td>42</td><td>41.17647058823529</td></tr>
<tr><td>5</td><td>445</td><td>31</td><td>30.392156862745097</td></tr>
</table>

1. EPOCH_SIZE=256, SKIP_SAMPLES=300, DOWN_SMPL_FACTOR=2
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>429</td><td>34</td><td>33.33333333333333</td></tr>
<tr><td>2</td><td>509</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>3</td><td>466</td><td>37</td><td>36.27450980392157</td></tr>
<tr><td>4</td><td>595</td><td>53</td><td>51.9607843137255</td></tr>
<tr><td>5</td><td>277</td><td>21</td><td>20.588235294117645</td></tr>
</table>

1. EPOCH_SIZE=256, SKIP_SAMPLES=300, DOWN_SMPL_FACTOR=4
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>408</td><td>30</td><td>29.411764705882355</td></tr>
<tr><td>2</td><td>362</td><td>24</td><td>23.52941176470588</td></tr>
<tr><td>3</td><td>444</td><td>33</td><td>32.35294117647059</td></tr>
<tr><td>4</td><td>501</td><td>40</td><td>39.21568627450981</td></tr>
<tr><td>5</td><td>548</td><td>47</td><td>46.07843137254902</td></tr>
</table>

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