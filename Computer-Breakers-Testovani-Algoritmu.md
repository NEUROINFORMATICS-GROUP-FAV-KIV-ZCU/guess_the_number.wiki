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

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=0, Wavelet=Coiflet 6**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>459</td><td>36</td><td>35.294117647058826</td></tr>
<tr><td>2</td><td>295</td><td>21</td><td>20.588235294117645</td></tr>
<tr><td>3</td><td>408</td><td>32</td><td>31.372549019607842</td></tr>
<tr><td>4</td><td>490</td><td>39</td><td>38.23529411764706</td></tr>
<tr><td>5</td><td>167</td><td>11</td><td>10.784313725490197</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=1, Wavelet=Coiflet 12**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>677</td><td>57</td><td>55.88235294117647</td></tr>
<tr><td>2</td><td>498</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>3</td><td>340</td><td>24</td><td>23.52941176470588</td></tr>
<tr><td>4</td><td>513</td><td>42</td><td>41.17647058823529</td></tr>
<tr><td>5</td><td>428</td><td>36</td><td>35.294117647058826</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=2, Wavelet=Coiflet 18**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>595</td><td>49</td><td>48.03921568627451</td></tr>
<tr><td>2</td><td>673</td><td>59</td><td>57.84313725490197</td></tr>
<tr><td>3</td><td>614</td><td>51</td><td>50.0</td></tr>
<tr><td>4</td><td>449</td><td>37</td><td>36.27450980392157</td></tr>
<tr><td>5</td><td>651</td><td>56</td><td>54.90196078431373</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=3, Wavelet=Coiflet 24**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>520</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>2</td><td>553</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>3</td><td>313</td><td>26</td><td>25.49019607843137</td></tr>
<tr><td>4</td><td>567</td><td>49</td><td>48.03921568627451</td></tr>
<tr><td>5</td><td>701</td><td>60</td><td>58.82352941176471</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=4, Wavelet=Coiflet 30**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>644</td><td>53</td><td>51.9607843137255</td></tr>
<tr><td>2</td><td>344</td><td>28</td><td>27.450980392156865</td></tr>
<tr><td>3</td><td>481</td><td>37</td><td>36.27450980392157</td></tr>
<tr><td>4</td><td>446</td><td>34</td><td>33.33333333333333</td></tr>
<tr><td>5</td><td>564</td><td>41</td><td>40.19607843137255</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=5, Wavelet=Daubechies 4**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>165</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>2</td><td>437</td><td>36</td><td>35.294117647058826</td></tr>
<tr><td>3</td><td>464</td><td>37</td><td>36.27450980392157</td></tr>
<tr><td>4</td><td>385</td><td>29</td><td>28.431372549019606</td></tr>
<tr><td>5</td><td>744</td><td>68</td><td>66.66666666666666</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=6, Wavelet=Daubechies 6**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>335</td><td>23</td><td>22.54901960784314</td></tr>
<tr><td>2</td><td>339</td><td>25</td><td>24.509803921568626</td></tr>
<tr><td>3</td><td>198</td><td>13</td><td>12.745098039215685</td></tr>
<tr><td>4</td><td>300</td><td>22</td><td>21.568627450980394</td></tr>
<tr><td>5</td><td>366</td><td>28</td><td>27.450980392156865</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=7, Wavelet=Daubechies 8**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>550</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>2</td><td>505</td><td>42</td><td>41.17647058823529</td></tr>
<tr><td>3</td><td>232</td><td>16</td><td>15.686274509803921</td></tr>
<tr><td>4</td><td>315</td><td>22</td><td>21.568627450980394</td></tr>
<tr><td>5</td><td>248</td><td>14</td><td>13.725490196078432</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=8, Wavelet=Daubechies 10**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>469</td><td>39</td><td>38.23529411764706</td></tr>
<tr><td>2</td><td>488</td><td>37</td><td>36.27450980392157</td></tr>
<tr><td>3</td><td>437</td><td>34</td><td>33.33333333333333</td></tr>
<tr><td>4</td><td>359</td><td>27</td><td>26.47058823529412</td></tr>
<tr><td>5</td><td>209</td><td>14</td><td>13.725490196078432</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=9, Wavelet=Daubechies 12**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>323</td><td>23</td><td>22.54901960784314</td></tr>
<tr><td>2</td><td>588</td><td>50</td><td>49.01960784313725</td></tr>
<tr><td>3</td><td>311</td><td>22</td><td>21.568627450980394</td></tr>
<tr><td>4</td><td>414</td><td>30</td><td>29.411764705882355</td></tr>
<tr><td>5</td><td>602</td><td>48</td><td>47.05882352941176</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=10, Wavelet=Daubechies 14**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>364</td><td>25</td><td>24.509803921568626</td></tr>
<tr><td>2</td><td>534</td><td>45</td><td>44.11764705882353</td></tr>
<tr><td>3</td><td>429</td><td>35</td><td>34.31372549019608</td></tr>
<tr><td>4</td><td>419</td><td>35</td><td>34.31372549019608</td></tr>
<tr><td>5</td><td>321</td><td>24</td><td>23.52941176470588</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=11, Wavelet=Daubechies 16**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>402</td><td>32</td><td>31.372549019607842</td></tr>
<tr><td>2</td><td>377</td><td>31</td><td>30.392156862745097</td></tr>
<tr><td>3</td><td>566</td><td>48</td><td>47.05882352941176</td></tr>
<tr><td>4</td><td>378</td><td>29</td><td>28.431372549019606</td></tr>
<tr><td>5</td><td>404</td><td>29</td><td>28.431372549019606</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=12, Wavelet=Daubechies 18**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>605</td><td>51</td><td>50.0</td></tr>
<tr><td>2</td><td>662</td><td>58</td><td>56.86274509803921</td></tr>
<tr><td>3</td><td>265</td><td>17</td><td>16.666666666666664</td></tr>
<tr><td>4</td><td>153</td><td>9</td><td>8.823529411764707</td></tr>
<tr><td>5</td><td>307</td><td>23</td><td>22.54901960784314</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=13, Wavelet=Daubechies 20**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>402</td><td>29</td><td>28.431372549019606</td></tr>
<tr><td>2</td><td>403</td><td>33</td><td>32.35294117647059</td></tr>
<tr><td>3</td><td>590</td><td>49</td><td>48.03921568627451</td></tr>
<tr><td>4</td><td>487</td><td>39</td><td>38.23529411764706</td></tr>
<tr><td>5</td><td>483</td><td>40</td><td>39.21568627450981</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=14**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>646</td><td>58</td><td>56.86274509803921</td></tr>
<tr><td>2</td><td>354</td><td>27</td><td>26.47058823529412</td></tr>
<tr><td>3</td><td>586</td><td>52</td><td>50.98039215686274</td></tr>
<tr><td>4</td><td>489</td><td>40</td><td>39.21568627450981</td></tr>
<tr><td>5</td><td>528</td><td>47</td><td>46.07843137254902</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=15**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>330</td><td>24</td><td>23.52941176470588</td></tr>
<tr><td>2</td><td>430</td><td>34</td><td>33.33333333333333</td></tr>
<tr><td>3</td><td>367</td><td>31</td><td>30.392156862745097</td></tr>
<tr><td>4</td><td>248</td><td>17</td><td>16.666666666666664</td></tr>
<tr><td>5</td><td>448</td><td>35</td><td>34.31372549019608</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=16**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>333</td><td>23</td><td>22.54901960784314</td></tr>
<tr><td>2</td><td>403</td><td>30</td><td>29.411764705882355</td></tr>
<tr><td>3</td><td>439</td><td>38</td><td>37.254901960784316</td></tr>
<tr><td>4</td><td>375</td><td>27</td><td>26.47058823529412</td></tr>
<tr><td>5</td><td>219</td><td>12</td><td>11.76470588235294</td></tr>
</table>

1. EPOCH_SIZE=512, SKIP_SAMPLES=200, DOWN_SMPL_FACTOR=1, FEATURE_SIZE = 32, **NAME=17**
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>344</td><td>27</td><td>26.47058823529412</td></tr>
<tr><td>2</td><td>581</td><td>51</td><td>50.0</td></tr>
<tr><td>3</td><td>513</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>4</td><td>245</td><td>15</td><td>14.705882352941178</td></tr>
<tr><td>5</td><td>464</td><td>37</td><td>36.27450980392157</td></tr>
</table>

* __Shrnutí:__ Nejlépe se jeví použití waveletu **Coiflet 24**. Tento wavelet se nadále testuje s různým podvzorkováním, vynecháním prvních vzorků a množství vzorků.

**Podvzorkování**

2. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 2, SKIP_SAMPLES = 0
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>454</td><td>34</td><td>33.33333333333333</td></tr>
<tr><td>2</td><td>447</td><td>36</td><td>35.294117647058826</td></tr>
<tr><td>3</td><td>446</td><td>35</td><td>34.31372549019608</td></tr>
</table>

2. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 8, SKIP_SAMPLES = 0
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>658</td><td>57</td><td>55.88235294117647</td></tr>
<tr><td>2</td><td>610</td><td>52</td><td>50.98039215686274</td></tr>
<tr><td>3</td><td>524</td><td>41</td><td>40.19607843137255</td></tr>
</table>

2. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 16, SKIP_SAMPLES = 0
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>695</td><td>59</td><td>57.84313725490197</td></tr>
<tr><td>2</td><td>506</td><td>42</td><td>41.17647058823529</td></tr>
<tr><td>3</td><td>600</td><td>50</td><td>49.01960784313725</td></tr>
</table>

2. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 32, SKIP_SAMPLES = 0
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>619</td><td>51</td><td>50.0</td></tr>
<tr><td>2</td><td>509</td><td>41</td><td>40.19607843137255</td></tr>
<tr><td>3</td><td>734</td><td>66</td><td>64.70588235294117</td></tr>
</table>

2. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 64, SKIP_SAMPLES = 0
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>646</td><td>54</td><td>52.94117647058824</td></tr>
<tr><td>2</td><td>596</td><td>50</td><td>49.01960784313725</td></tr>
<tr><td>3</td><td>672</td><td>58</td><td>56.86274509803921</td></tr>
</table>

2. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 128, SKIP_SAMPLES = 0
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>692</td><td>60</td><td>58.82352941176471</td></tr>
<tr><td>2</td><td>653</td><td>60</td><td>58.82352941176471</td></tr>
<tr><td>3</td><td>637</td><td>58</td><td>56.86274509803921</td></tr>
</table>

2. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 256, SKIP_SAMPLES = 0
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>613</td><td>51</td><td>50.0</td></tr>
<tr><td>2</td><td>665</td><td>59</td><td>57.84313725490197</td></tr>
<tr><td>3</td><td>662</td><td>59</td><td>57.84313725490197</td></tr>
</table>

* __Shrnutí:__ Nejlépe vycházelo podvzorkování 32 a 128

**Vynechání prvních vzorků**

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 2, SKIP_SAMPLES = 100
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>178</td><td>13</td><td>12.745098039215685</td></tr>
<tr><td>2</td><td>152</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>3</td><td>136</td><td>9</td><td>8.823529411764707</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 4, SKIP_SAMPLES = 100
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>269</td><td>19</td><td>18.627450980392158</td></tr>
<tr><td>2</td><td>290</td><td>18</td><td>17.647058823529413</td></tr>
<tr><td>3</td><td>278</td><td>20</td><td>19.607843137254903</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 32, SKIP_SAMPLES = 100
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>181</td><td>9</td><td>8.823529411764707</td></tr>
<tr><td>2</td><td>151</td><td>11</td><td>10.784313725490197</td></tr>
<tr><td>3</td><td>372</td><td>26</td><td>25.49019607843137</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 128, SKIP_SAMPLES = 100
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>95</td><td>4</td><td>3.9215686274509802</td></tr>
<tr><td>2</td><td>100</td><td>7</td><td>6.862745098039216</td></tr>
<tr><td>3</td><td>139</td><td>8</td><td>7.8431372549019605</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 2, SKIP_SAMPLES = 150
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>85</td><td>4</td><td>3.9215686274509802</td></tr>
<tr><td>2</td><td>82</td><td>3</td><td>2.941176470588235</td></tr>
<tr><td>3</td><td>96</td><td>4</td><td>3.9215686274509802</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 4, SKIP_SAMPLES = 150
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>54</td><td>2</td><td>1.9607843137254901</td></tr>
<tr><td>2</td><td>134</td><td>8</td><td>7.8431372549019605</td></tr>
<tr><td>3</td><td>109</td><td>9</td><td>8.823529411764707</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 32, SKIP_SAMPLES = 150
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>178</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>2</td><td>193</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>3</td><td>170</td><td>11</td><td>10.784313725490197</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 128, SKIP_SAMPLES = 150
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>204</td><td>15</td><td>14.705882352941178</td></tr>
<tr><td>2</td><td>129</td><td>6</td><td>5.88235294117647</td></tr>
<tr><td>3</td><td>156</td><td>9</td><td>8.823529411764707</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 2, SKIP_SAMPLES = 200
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>64</td><td>4</td><td>3.9215686274509802</td></tr>
<tr><td>2</td><td>61</td><td>3</td><td>2.941176470588235</td></tr>
<tr><td>3</td><td>68</td><td>4</td><td>3.9215686274509802</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 4, SKIP_SAMPLES = 200
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>208</td><td>14</td><td>13.725490196078432</td></tr>
<tr><td>2</td><td>237</td><td>19</td><td>18.627450980392158</td></tr>
<tr><td>3</td><td>246</td><td>18</td><td>17.647058823529413</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 32, SKIP_SAMPLES = 200
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>151</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>2</td><td>214</td><td>14</td><td>13.725490196078432</td></tr>
<tr><td>3</td><td>168</td><td>12</td><td>11.76470588235294</td></tr>
</table>

1. EPOCH_SIZE = 512, DOWN_SMPL_FACTOR = 128, SKIP_SAMPLES = 200
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>236</td><td>16</td><td>15.686274509803921</td></tr>
<tr><td>2</td><td>209</td><td>14</td><td>13.725490196078432</td></tr>
<tr><td>3</td><td>218</td><td>16</td><td>15.686274509803921</td></tr>
</table>

* __Shrnutí:__ Nejlépe vycházelo vynechání 100 prvních vzorků a podvzorkování 128, ale výsledky nedosahovaly hodnot, jako předchozí měření.

**Vynechání prvních 300 vzorků a poloviční velikost epochy**

1. EPOCH_SIZE = 256, DOWN_SMPL_FACTOR = 2, SKIP_SAMPLES = 300
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>86</td><td>6</td><td>5.88235294117647</td></tr>
<tr><td>2</td><td>156</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>3</td><td>145</td><td>9</td><td>8.823529411764707</td></tr>
</table>

1. EPOCH_SIZE = 256, DOWN_SMPL_FACTOR = 4, SKIP_SAMPLES = 300
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>191</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>2</td><td>179</td><td>12</td><td>11.76470588235294</td></tr>
<tr><td>3</td><td>175</td><td>8</td><td>7.8431372549019605</td></tr>
</table>

1. EPOCH_SIZE = 256, DOWN_SMPL_FACTOR = 16, SKIP_SAMPLES = 300
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>201</td><td>13</td><td>12.745098039215685</td></tr>
<tr><td>2</td><td>158</td><td>10</td><td>9.803921568627452</td></tr>
<tr><td>3</td><td>157</td><td>10</td><td>9.803921568627452</td></tr>
</table>

1. EPOCH_SIZE = 256, DOWN_SMPL_FACTOR = 64, SKIP_SAMPLES = 300
<table>
<thead><td>Training number</td><td>Total points (of 1020)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>153</td><td>7</td><td>6.862745098039216</td></tr>
<tr><td>2</td><td>136</td><td>8</td><td>7.8431372549019605</td></tr>
<tr><td>3</td><td>208</td><td>13</td><td>12.745098039215685</td></tr>
</table>

* __Shrnutí:__ Nejlépe vycházelo nastavení na poloviční epochu, podvzorkování 16 a vynechání 300 prvních vzorků, ale výsledky nedosahovaly hodnot, jako předchozí měření.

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