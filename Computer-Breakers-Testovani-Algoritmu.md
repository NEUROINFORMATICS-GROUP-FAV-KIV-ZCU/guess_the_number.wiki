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

**Výsledky měření:**

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=0, Wavelet=Coiflet 6**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>506</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>2</td><td>464</td><td>40</td><td>39.21568627450981</td></tr>
<tr><td>3</td><td>487</td><td>42</td><td>41.17647058823529</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=1, Wavelet=Coiflet 12**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>534</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>2</td><td>577</td><td>50</td><td>49.01960784313725</td></tr>
<tr><td>3</td><td>511</td><td>42</td><td>41.17647058823529</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=2, Wavelet=Coiflet 18**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>444</td><td>36</td><td>35.294117647058826</td></tr>
<tr><td>2</td><td>571</td><td>49</td><td>48.03921568627451</td></tr>
<tr><td>3</td><td>575</td><td>48</td><td>47.05882352941176</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=3, Wavelet=Coiflet 24**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>363</td><td>28</td><td>27.450980392156865</td></tr>
<tr><td>2</td><td>448</td><td>33</td><td>32.35294117647059</td></tr>
<tr><td>3</td><td>307</td><td>22</td><td>21.568627450980394</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=4, Wavelet=Coiflet 30**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>569</td><td>46</td><td>45.09803921568628</td></tr>
<tr><td>2</td><td>522</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>3</td><td>401</td><td>31</td><td>30.392156862745097</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=5, Wavelet=Daubechies 4**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>579</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>2</td><td>577</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>3</td><td>527</td><td>41</td><td>40.19607843137255</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=6, Wavelet=Daubechies 6**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>664</td><td>57</td><td>55.88235294117647</td></tr>
<tr><td>2</td><td>587</td><td>52</td><td>50.98039215686274</td></tr>
<tr><td>3</td><td>545</td><td>46</td><td>45.09803921568628</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=7, Wavelet=Daubechies 8**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>562</td><td>46</td><td>45.09803921568628</td></tr>
<tr><td>2</td><td>462</td><td>35</td><td>34.31372549019608</td></tr>
<tr><td>3</td><td>622</td><td>56</td><td>54.90196078431373</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=8, Wavelet=Daubechies 10**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>712</td><td>67</td><td>65.68627450980392</td></tr>
<tr><td>2</td><td>696</td><td>58</td><td>56.86274509803921</td></tr>
<tr><td>3</td><td>499</td><td>40</td><td>58.82352941176471</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=9, Wavelet=Daubechies 12**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>460</td><td>36</td><td>35.294117647058826</td></tr>
<tr><td>2</td><td>651</td><td>58</td><td>49.01960784313725</td></tr>
<tr><td>3</td><td>311</td><td>22</td><td>56.86274509803921</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=10, Wavelet=Daubechies 14**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>511</td><td>39</td><td>38.23529411764706</td></tr>
<tr><td>2</td><td>532</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>3</td><td>567</td><td>47</td><td>46.07843137254902</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=11, Wavelet=Daubechies 16**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>249</td><td>16</td><td>15.686274509803921</td></tr>
<tr><td>2</td><td>297</td><td>23</td><td>22.54901960784314</td></tr>
<tr><td>3</td><td>382</td><td>27</td><td>26.47058823529412</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=12, Wavelet=Daubechies 18**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>617</td><td>55</td><td>53.92156862745098</td></tr>
<tr><td>2</td><td>361</td><td>25</td><td>24.509803921568626</td></tr>
<tr><td>3</td><td>363</td><td>26</td><td>25.49019607843137</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=13, Wavelet=Daubechies 20**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>548</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>2</td><td>588</td><td>51</td><td>50.0</td></tr>
<tr><td>3</td><td>658</td><td>59</td><td>57.84313725490197</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=14, Wavelet=Haar**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>402</td><td>27</td><td>26.47058823529412</td></tr>
<tr><td>2</td><td>549</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>3</td><td>535</td><td>40</td><td>39.21568627450981</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=15, Wavelet=Symmlet 4**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>563</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>2</td><td>507</td><td>36</td><td>35.294117647058826</td></tr>
<tr><td>3</td><td>574</td><td>45</td><td>44.11764705882353</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=16, Wavelet=Symmlet 6**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>633</td><td>55</td><td>53.92156862745098</td></tr>
<tr><td>2</td><td>475</td><td>38</td><td>37.254901960784316</td></tr>
<tr><td>3</td><td>624</td><td>52</td><td>50.98039215686274</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, **NAME=17, Wavelet=Symmlet 8**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>517</td><td>42</td><td>41.17647058823529</td></tr>
<tr><td>2</td><td>703</td><td>61</td><td>59.80392156862745</td></tr>
<tr><td>3</td><td>651</td><td>56</td><td>54.90196078431373</td></tr>
</table>

 * __Shrnutí:__ Nejlépe se jeví použití waveletu **Daubechies 10**. Tento wavelet se nadále testuje s různými hodnotami vynechání prvních vzorků a různým množstvím použitých koeficientů.

**Množství použitých koeficientů a velikost epochy**

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE=16
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>566</td><td>48</td><td>47.05882352941176</td></tr>
<tr><td>2</td><td>689</td><td>59</td><td>57.84313725490197</td></tr>
<tr><td>3</td><td>724</td><td>65</td><td>63.725490196078425</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE=8
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>425</td><td>33</td><td>32.35294117647059</td></tr>
<tr><td>2</td><td>375</td><td>29</td><td>28.431372549019606</td></tr>
<tr><td>3</td><td>400</td><td>32</td><td>31.372549019607842</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE=64
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>588</td><td>48</td><td>47.05882352941176</td></tr>
<tr><td>2</td><td>524</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>3</td><td>584</td><td>46</td><td>45.09803921568628</td></tr>
</table>

1. EPOCH_SIZE=256, SKIP_SAMPLES=200, FEATURE_SIZE=32
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>367</td><td>27</td><td>26.47058823529412</td></tr>
<tr><td>2</td><td>400</td><td>32</td><td>31.372549019607842</td></tr>
<tr><td>3</td><td>468</td><td>35</td><td>34.31372549019608</td></tr>
</table>

 * __Shrnutí:__ Pokud se množství použitých koeficientů dostalo pod hodnotu 16 nebo nad hodnotu 32, nedosahovalo se dříve dosažených výsledků. Podobně tomu bylo s velikostí použité epochy, po zmenšení na polovinu se nedosahovalo dříve dosažených výsledků.

**Vynechání prvních X vzorků a poloviční velikost epochy**

1. EPOCH_SIZE=256, SKIP_SAMPLES=300, FEATURE_SIZE=32
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>538</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>2</td><td>479</td><td>40</td><td>39.21568627450981</td></tr>
<tr><td>3</td><td>652</td><td>56</td><td>54.90196078431373</td></tr>
</table>

1. EPOCH_SIZE=256, SKIP_SAMPLES=400, FEATURE_SIZE=32
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>407</td><td>29</td><td>28.431372549019606</td></tr>
<tr><td>2</td><td>521</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>3</td><td>393</td><td>31</td><td>30.392156862745097</td></tr>
</table>


 * __Shrnutí:__ Pokud se více než 200 prvních vzorků epochy přeskočilo, nedosahovalo se dříve naměřených hodnot.

* __Celkové shrnutí:__ Nejlépe se jeví toto nastavení: EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32, NAME=8, Wavelet=Daubechies 10

### 4.2 Matching Pursuit
1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR = 8, iterationCount = 4
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>690</td><td>62</td><td>60.78431372549019</td></tr>
<tr><td>2</td><td>275</td><td>20</td><td>19.607843137254903</td></tr>
<tr><td>3</td><td>167</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>4</td><td>511</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>5</td><td>777</td><td>72</td><td>70.58823529411765</td></tr>
</table>

2. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR = 4, iterationCount = 4
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>413</td><td>36</td><td>35.294117647058826</td></tr>
<tr><td>2</td><td>627</td><td>56</td><td>54.90196078431373</td></tr>
<tr><td>3</td><td>419</td><td>35</td><td>34.31372549019608</td></tr>
<tr><td>4</td><td>315</td><td>22</td><td>21.568627450980394</td></tr>
<tr><td>5</td><td>613</td><td>52</td><td>50.98039215686274</td></tr>
</table>

3. EPOCH_SIZE=512, SKIP_SAMPLES=150, DOWN_SMPL_FACTOR = 4, iterationCount = 4
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>656</td><td>54</td><td>52.94117647058824</td></tr>
<tr><td>2</td><td>286</td><td>18</td><td>17.647058823529413</td></tr>
<tr><td>3</td><td>227</td><td>14</td><td>13.725490196078432</td></tr>
<tr><td>4</td><td>85</td><td>5</td><td>4.901960784313726 </td></tr>
<tr><td>5</td><td>578</td><td>49</td><td>48.03921568627451</td></tr>
</table>

4. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR = 2, iterationCount = 4
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>558</td><td>48</td><td>47.05882352941176</td></tr>
<tr><td>2</td><td>585</td><td>49</td><td>48.03921568627451</td></tr>
<tr><td>3</td><td>75</td><td>3</td><td>2.941176470588235</td></tr>
<tr><td>4</td><td>373</td><td>29</td><td>28.431372549019606</td></tr>
<tr><td>5</td><td>115</td><td>8</td><td>7.8431372549019605</td></tr>
</table>

5. EPOCH_SIZE=256, SKIP_SAMPLES=300, DOWN_SMPL_FACTOR = 4, iterationCount = 4
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>171</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>2</td><td>511</td><td>43</td><td>42.15686274509804</td></tr>
<tr><td>3</td><td>175</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>4</td><td>591</td><td>52</td><td>50.98039215686274</td></tr>
<tr><td>5</td><td>521</td><td>41</td><td>40.19607843137255</td></tr>
</table>

6. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR = 4, iterationCount = 8
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>120</td><td>7</td><td>6.862745098039216</td></tr>
<tr><td>2</td><td>545</td><td>49</td><td>48.03921568627451</td></tr>
<tr><td>3</td><td>536</td><td>44</td><td>43.13725490196079</td></tr>
<tr><td>4</td><td>285</td><td>21</td><td>20.588235294117645</td></tr>
<tr><td>5</td><td>93</td><td>3</td><td>2.941176470588235</td></tr>
</table>

* Shrnutí: Jako nejlepší nastavení pro **Matching Pursuit** se jeví nastavení **EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR = 8, iterationCount = 4**.

### 4.3 Hilbert-Huangova tranformace

Pro porovnání s výsledky Waveletové transformace bylo standardní nasatvení pro zpracovávanou epochu nastaveno takto: **SKIP_SAMPLES=200 ; EPOCH_SIZE=512 ; DOWN_SMPL_FACTOR=2**

Jako příznaky byly použity **okamžité amplitudy** z Hilbertovy transformace. Nastavení **okna pro průměrování hodnot** bylo na polovině velikosti epochy (256 vzorků) a jeho **posun** byl nastaven na 8 vzorků.

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>188</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>2</td><td>212</td><td>13</td><td>12.745098039215685</td></tr>
<tr><td>3</td><td>183</td><td>12</td><td>11.76470588235294</td></tr>
</table>

Následovalo postupně zvyšování **podvzorkování** výsledného vektoru příznaků:

+ SKIP_SAMPLES=200 ; EPOCH_SIZE=512 ; **DOWN_SMPL_FACTOR=4**

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>259</td><td>17</td><td>16.666666666666664</td></tr>
<tr><td>2</td><td>193</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>3</td><td>210</td><td>13</td><td>12.745098039215685</td></tr>
</table>

+ SKIP_SAMPLES=200 ; EPOCH_SIZE=512 ; **DOWN_SMPL_FACTOR=8**

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>197</td><td>13</td><td>12.745098039215685</td></tr>
<tr><td>2</td><td>191</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>3</td><td>155</td><td>7</td><td>6.862745098039216</td></tr>
</table>

Jako další nastavení byl upraven posun počáteční epochy, přičemž byl použit **faktor podvzorkování 4**, neboť se nejevil, že by měl negativní dopady na výsledek trénování:

+ **SKIP_SAMPLES=100** ; EPOCH_SIZE=512 ; DOWN_SMPL_FACTOR=4

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>220</td><td>17</td><td>16.666666666666664</td></tr>
<tr><td>2</td><td>207</td><td>14</td><td>13.725490196078432</td></tr>
<tr><td>3</td><td>266</td><td>17</td><td>16.666666666666664</td></tr>
</table>

+ **SKIP_SAMPLES=0** ; EPOCH_SIZE=512 ; DOWN_SMPL_FACTOR=4

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>266</td><td>18</td><td>17.647058823529413</td></tr>
<tr><td>2</td><td>243</td><td>13</td><td>12.745098039215685</td></tr>
<tr><td>3</td><td>234</td><td>14</td><td>13.725490196078432</td></tr>
</table>

Následuje nastavení **poloviční velikosti epochy** (256 vzorků) s **různým posunem**. Faktor podvzorkování byl nastaven na **2**, což zajistilo stejnou velikost vektoru příznaků jako v předchozím nastavení. Velikost okna na průměrování vzorků je opět **poloviční vůči epoše** (128 vzorků) a jeho posun je nastaven na **4 vzorky**.

+ **SKIP_SAMPLES=200** ; EPOCH_SIZE=256 ; DOWN_SMPL_FACTOR=2

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>198</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>2</td><td>215</td><td>14</td><td>13.725490196078432</td></tr>
<tr><td>3</td><td>167</td><td>10</td><td>9.803921568627452</td></tr>
</table>

+ **SKIP_SAMPLES=300** ; EPOCH_SIZE=256 ; DOWN_SMPL_FACTOR=2

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>199</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>2</td><td>207</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>3</td><td>219</td><td>13</td><td>12.745098039215685</td></tr>
</table>

+ **SKIP_SAMPLES=400** ; EPOCH_SIZE=256 ; DOWN_SMPL_FACTOR=2

<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>173</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>2</td><td>173</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>3</td><td>178</td><td>10</td><td>9.803921568627452</td></tr>
</table>

**_Shrnutí_**:

Výsledky měření při použití Hilbert-Huangovy transformace dopadly silně pod očekávání v zásadě **okolo úrovně náhody**. To může být způsobeno **nevhodností vytvářených příznaků pro následný způsob klasifikace** nebo **nevhodným použitím poskytnuté knihovny** (navzdory předpokladům a odhadům). Změny v parametrech vstupní epochy tedy neměly zásadní dopad.

## 5. Testy algoritmů pro klasifikaci

### 5.1 K Nearest Neighbours

Vzhledem k deterministické povaze této klasifikační techniky není třeba provádět opakované trénovaní, pro každé nastavení je tedy **pouze jeden výsledek měření**.

Zde je vyzkoušeno různé nastavení počtu nejbližších sousedů pro nejlepší naměřené nastavení Waveletové transformace: **EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE=32, NAME=8, Wavelet=Daubechies 10**.

<table>
<thead><td>Number of nearest neighbors</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>178</td><td>13</td><td>12.745098039215685</td></tr>
<tr><td>3</td><td>172</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>5</td><td>138</td><td>6</td><td>5.88235294117647</td></tr>
<tr><td>11</td><td>143</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>21</td><td>157</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>31</td><td>175</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>41</td><td>189</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>51</td><td>211</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>75</td><td>149</td><td>10</td><td>9.803921568627452</td></tr>
</table>

Vzhledem k výsledků pohybujícím se okolo úrovně náhody bylo vyzkoušeno i jiné nastavení pro Waveletovou transformaci. Z těch mírně lepších se jevilo nastavení u waveletu typu **Coiflet** a nastavení **SKIP_SAMPLES=0**, stejně jako **poloviční hodnota u FEATURE_SIZE**. Počet nejbližších sousedů pro klasifikaci byl nastaven na **5**, protože nabízel o něco lepší výsledky než vyšší počty sousedů (na rozdíl od prvotního měření).

+ Wavelet=Coiflet 12 (NAME=1)

Total points: 269 of 1020;
Perfect guess: 19;
Accuracy: 18.627450980392158 %

+ Wavelet=Coiflet 18 (NAME=2)

Total points: 256 of 1020;
Perfect guess: 16;
Accuracy: 15.686274509803921 %

+ Wavelet=Coiflet 24 (NAME=3)

Total points: 250 of 1020;
Perfect guess: 17;
Accuracy: 16.666666666666664 %

**_Shrnutí_**:

Z měření bohužel vyplývá, že K Nearest Neighbors algoritmus nevyhodnocuje dobře ve spojení s příznaky, které vrací Waveletová transformace. Výsledky byly mírně lepší při použití **odlišného typu waveletu (Coiflet)** a **snížení počtu odebíraných příznaků**, ale i tak se jedná o velice malou přesnost.

### 5.2 Linear Discriminant Analysis

Vzhledem k deterministické povaze této klasifikační techniky není třeba provádět opakované trénovaní, pro každé nastavení je tedy **pouze jeden výsledek měření**.

Klasifikátor se testuje s **různou délkou příznakového vektoru**

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=512**, NAME=8, Wavelet=Daubechies 10

   Total points: 207 of 1020; 
   Perfect guess: 11; 
   Accuracy: 10.784313725490197 %

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=256**, NAME=8, Wavelet=Daubechies 10

   Total points: 197 of 1020; 
   Perfect guess: 10; 
   Accuracy: 9.803921568627452 %

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=128**, NAME=8, Wavelet=Daubechies 10

   Total points: 407 of 1020; 
   Perfect guess: 29; 
   Accuracy: 28.431372549019606 %

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=64**, NAME=8, Wavelet=Daubechies 10

   Total points: 503 of 1020; 
   Perfect guess: 39; 
   Accuracy: 38.23529411764706 %

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=32**, NAME=8, Wavelet=Daubechies 10

   Total points: 483 of 1020; 
   Perfect guess: 38; 
   Accuracy: 37.254901960784316 %

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=16**, NAME=8, Wavelet=Daubechies 10

   Total points: 592 of 1020; 
   Perfect guess: 50; 
   Accuracy: 49.01960784313725 %

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=8**, NAME=8, Wavelet=Daubechies 10

   **Total points: 612 of 1020;
   Perfect guess: 50;
   Accuracy: 49.01960784313725 %**

* EPOCH_SIZE=512, SKIP_SAMPLES=200, **FEATURE_SIZE=4**, NAME=8, Wavelet=Daubechies 10

   Total points: 533 of 1020; 
   Perfect guess: 43; 
   Accuracy: 42.15686274509804 %

* Shrnutí: **Nejlepšího výsledku** se dosáhlo při **velikosti příznakového vektoru 4**, pokud se velikost zvětšovala, přesnost klesala.

### 5.3 Support Vector Machines
Jedná se o deterministický algoritmus, vždy je tedy uveden **pouze jeden výsledek měření**.

Zde je vyzkoušeno různé nastavení hyper-atributu cost pro nejlepší naměřené nastavení Waveletové transformace: **EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE=32, NAME=8, Wavelet=Daubechies 10**.

K tomuto typu problému je nastavení následující:
* SVM typ: C-SVC
* Kernel: lineární

Měření probíhalo na základě doporučených nastavení v příručce ke knihovně LibSVM ([Příručka k použití knihovny LibSVM](http://www.csie.ntu.edu.tw/~cjlin/papers/guide/guide.pdf)). 

<table>
<thead><td>Cost atribute</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>2^(-5)</td><td>259</td><td>19</td><td>18.627450980392158</td></tr>
<tr><td>2^(-3)</td><td>259</td><td>19</td><td>18.627450980392158</td></tr>
<tr><td>2^(-1)</td><td>485</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>2</td><td>505</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>8</td><td>519</td><td>42</td><td>41.17647058823529</td></tr>
<tr><td>64</td><td>541</td><td>44</td><td>43.13725490196079</td></tr>
<tr><td>256</td><td>703</td><td>61</td><td>59.80392156862745</td></tr>
<tr><td>1024</td><td>491</td><td>40</td><td>39.21568627450981</td></tr>
<tr><td>4096</td><td>510</td><td>43</td><td>42.15686274509804</td></tr>
</table>

Vzhledem k tomu, že nejlepší výsledky se pohybovali okolo hodnoty **256** provedli jsme ještě několik měření poblíž.

<table>
<thead><td>Cost atribute</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>224</td><td>691</td><td>59</td><td>57.84313725490197</td></tr>
<tr><td>242</td><td>712</td><td>62</td><td>60.78431372549019</td></tr>
<tr><td>256</td><td>703</td><td>61</td><td>59.80392156862745</td></tr>
</table>

* Shrnutí: Výsledky zhruba odpovídají naší představě, nutno, ale říct, že bychom ještě mohli dosáhnout větší procentuální úspěšnosti za předpokladu, že bychom měli více času. Testování je totiž časově náročné a tak nemůžeme zaručit, že tato hodnota atributu je ideální. Rozhodně je však lepší než většina doporučených nastavení. **Nejlepší hodnota hyper-atributu cost je tedy 242**.

### 5.4 Korelace

Jedná se o deterministický algoritmus, vždy je tedy uveden **pouze jeden výsledek měření**. Při měření je jako vzorový signál použit průběh vlny P300 uložený v _Functions/P3_cut.txt_. Jako extraktor příznakového vektoru je použita _Waveletová transformace_.

**Výsledky měření:**
Nastavení _Waveletová transformace_ EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 32

<table>
<thead><td>Wavelet</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>NAME=0, Coiflet 6</td><td>532</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>NAME=1, Coiflet 12</td><td>550</td><td>46</td><td>45.09803921568628</td></tr>
<tr><td>NAME=2, Coiflet 18</td><td>557</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>NAME=3, Coiflet 24</td><td>557</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>NAME=4, Coiflet 30</td><td>548</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>NAME=5, Daubechies 4</td><td>591</td><td>51</td><td>50.0</td></tr>
<tr><td>NAME=6, Daubechies 6</td><td>556</td><td>46</td><td>45.09803921568628</td></tr>
<tr><td>NAME=7, Daubechies 8</td><td>509</td><td>40</td><td>39.21568627450981</td></tr>
<tr><td>NAME=8, Daubechies 10</td><td>533</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>NAME=9, Daubechies 12</td><td>535</td><td>44</td><td>43.13725490196079</td></tr>
<tr><td>NAME=10, Daubechies 14</td><td>558</td><td>47</td><td>46.07843137254902</td></tr>
<tr><td>NAME=11, Daubechies 16</td><td>538</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>NAME=12, Daubechies 18</td><td>548</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>NAME=13, Daubechies 20</td><td>540</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>NAME=14, Haar</td><td>652</td><td>58</td><td>56.86274509803921</td></tr>
<tr><td>NAME=15, Symmlet 4</td><td>591</td><td>51</td><td>50.0</td></tr>
<tr><td>NAME=16, Symmlet 6</td><td>556</td><td>46</td><td>45.09803921568628</td></tr>
<tr><td>NAME=17, Symmlet 8</td><td>531</td><td>45</td><td>44.11764705882353</td></tr>
</table>

Následují testy **NAME=14, Wavelet=Haar** při různém nastavení ostatních parametrů:

* EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 64

Total points: 645 of 1020; Perfect guess: 56; Accuracy: 54.90196078431373 %

* EPOCH_SIZE=512, SKIP_SAMPLES=200, FEATURE_SIZE = 16

Total points: 407 of 1020, Perfect guess: 30, Accuracy: 29.411764705882355 %

* EPOCH_SIZE=256, SKIP_SAMPLES=200, FEATURE_SIZE = 32

Total points: 717 of 1020, Perfect guess: 66, Accuracy: 64.70588235294117 %

* EPOCH_SIZE=512, SKIP_SAMPLES=0, FEATURE_SIZE = 32

Total points: 612 of 1020, Perfect guess: 54, Accuracy: 52.94117647058824 %

* EPOCH_SIZE=512, SKIP_SAMPLES=100, FEATURE_SIZE = 32

Total points: 669 of 1020, Perfect guess: 59, Accuracy: 57.84313725490197 %

* EPOCH_SIZE=256, SKIP_SAMPLES=300, FEATURE_SIZE = 32

Total points: 727 of 1020, Perfect guess: 64, Accuracy: 62.745098039215684 %


**_Shrnutí:_** Jako nejlepší nastavení _Waveletové transformace_ pro klasifikační algoritmus _korelace_ se jeví 
**EPOCH_SIZE=256, SKIP_SAMPLES=200, FEATURE_SIZE = 32, NAME=14, Wavelet=Haar**.

## 6. Závěr

Na základě naměřených výsledků si lze o použitých algoritmech vyvodit několik informací. **Ne všechny jsou zřejmě vhodné** pro konkrétní použití ve stávajícím systému aplikace Guess the Number nebo alespoň jejich standardní implementace. Ostatní mohou silně záviset na **vybrané kombinaci vstupních parametrů** včetně kombinace extrakce-klasifikace.

Z použitých algoritmů pro extrakci příznaků se nejlépe jevila _Waveletová transformace_, kde jsme zaznamenali ve spojení s defaultně nastaveným způsobem klasifikace (neuronová síť) přes **60% správně klasifikovaných případů**. _Matching Pursuit_ dosahuje podobné výsledky. _Hilbert-Huangova Transformace_ se pak projevila jako buď nevhodná k použití nebo nebyla využita vhodně vzhledem k podmínkám, což způsobilo její slabé výsledky.

Měření algoritmů pro klasifikaci získaných příznaků dopadlo dobře pro _Korelaci_ a _Support Vector Machines_.
U prvního zmíněného algoritmu se povedlo získat výsledek okolo **65% správně klasifikovaných případů**, u toho druhého bylo možno najít nastavení poskytující zhruba **60% přesnost**. _K Nearest Neighbors_ není pravděpodobně vhodné při použití se získanými příznaky, jeho výsledky se většinou pohybovaly okolo úrovně náhody. Naproti předpokladům, _Linear Discriminant Analysis_ poskytla rovněž slabé výsledky, které nicméně poukazují spíše na **chybu v implementaci**.

Celkově vzato lze patrně najít kombinaci nastavení nebo provést úpravy takové, aby i metody jevící se jako nevhodné, poskytovaly přinejmenším uspokojivé výsledky. Stejně tak další testování na jiných kombinacích by mohlo ještě vylepšit výsledky stávajících "dobrých" algoritmů. Ovšem při možném množství nastavení a jejich kombinací, je prakticky nemožné otestovat je všechny v rozsahu tohoto projektu. Na druhou stranu v případě algoritmů _Matchin Pursuit_ a _Linear Discriminant Analysis_ se jedná zřejmě o nějakou chybu v kódu, kterou by neměl být problém odstranit a provést opětovné měření.