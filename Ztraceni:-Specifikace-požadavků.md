#SPECIFIKACE POŽADAVKŮ
___
**Projekt:** Předzpracování a klasifikace signálu pro aplikaci Hádání čísel

**Tým:** Ztraceni

**Členové:**

Šéf - Jitka Fürbacherová, E-mail - jitka@students.zcu.cz

Člen - Anežka Jáchymová, E-mail - anezka@students.zcu.cz

Člen - Jan Vampol, E-mail -  vampolj@students.zcu.cz

Člen - Michal Veverka, E-mail - mveverka@students.zcu.cz
___
**Verze:** 1.0
___

**Obsah**

[**1. Úvod**](#1-%C3%9Avod)

- [  1.1 Předmět specifikace](#11-p%C5%99edm%C4%9Bt-specifikace)

- [  1.2 Typografické konvence](#12-typografick%C3%A9-konvence)

- [  1.3 Cílové publikum, návod ke čtení](#13-c%C3%ADlov%C3%A9-publikum-n%C3%A1vod-ke-%C4%8Dten%C3%AD)

- [  1.4 Rozsah projektu](#14-rozsah-projektu)

- [  1.5 Odkazy](#15-odkazy)

[**2. Obecný popis**](#2-obecn%C3%BD-popis)

- [2.1 Kontext systému](#21-kontext-syst%C3%A9mu)

- [2.2 Funkce produktu](#22-funkce-produktu)

- [2.3 Třídy uživatelů](#23-t%C5%99%C3%ADdy-u%C5%BEivatel%C5%AF)

- [2.4 Provozní prostředí](#24-provozn%C3%AD-prost%C5%99ed%C3%AD)

- [2.5 Omezení návrhu a implementace](#25-omezen%C3%AD-n%C3%A1vrhu-a-implementace)

- [2.6 Uživatelská dokumentace](#26-u%C5%BEivatelsk%C3%A1-dokumentace)

- [2.7 Předpoklady a závislosti](#27-p%C5%99edpoklady-a-z%C3%A1vislosti)

[**3. Funkce systému**](#3-funkce-syst%C3%A9mu)

- [3.1 Funkční požadavky](#31-funk%C4%8Dn%C3%AD-po%C5%BEadavky)

- [3.2 Popis](#32-popis)

[**4. Požadavky na vnější rozhraní**](#4-po%C5%BEadavky-na-vn%C4%9Bj%C5%A1%C3%AD-rozhran%C3%AD)

- [4.1 Uživatelská rozhraní](#41-u%C5%BEivatelsk%C3%A1-rozhran%C3%AD)

- [4.2 Hardwarová rozhraní](#42-hardwarov%C3%A1-rozhran%C3%AD)

- [4.3 Softwarová rozhraní](#43-softwarov%C3%A1-rozhran%C3%AD)

[**5. Další parametrické (mimofunkční) požadavky**](#5-dal%C5%A1%C3%AD-parametrick%C3%A9-mimofunk%C4%8Dn%C3%AD-po%C5%BEadavky)

- [5.1 Výkonnostní požadavky](#51-v%C3%BDkonnostn%C3%AD-po%C5%BEadavky)

- [5.2 Bezpečnostní požadavky](#52-bezpe%C4%8Dnostn%C3%AD-po%C5%BEadavky)

- [5.3 Kvalitativní parametry](#53-kvalitativn%C3%AD-parametry)

[Dodatek A: Slovníček](#dodatek-a-slovn%C3%AD%C4%8Dek)
___

##1. Úvod

###1.1 Předmět specifikace

Úkolem této specifikace je jasně vymezit jaké rozšíření existující aplikace je po nás vyžadováno a zároveň stručně definovat cíle celého projektu Hádání čísel.

Program Hádání čísel je jednoduchou aplikací pro demonstraci rozhraní mozek-počítač (BCI). Testovaná osoba sedí ve zvukotěsné komoře, kde je jí snímán elektroencefalografický (EEG) signál. Osoba si myslí číslo v rozmezí 1 – 9 a na monitoru se tato čísla zobrazují v náhodném pořadí. Úkolem aplikace je uhodnout myšlené číslo z naměřeného EEG signálu. 

Naším úkolem je implementace algoritmů pro zlepšení detekce a odstranění artefaktů z EEG signálu a klasifikace mozkových odpovědí za účelem uhodnutí myšleného čísla a integrace algoritmů do aplikace Hádání čísel. Posledním úkolem je testování aplikace na reálných off-line a on-line datech.

Celý projekt je vyvíjen zaměstnanci a studenty katedry informatiky Západočeské univerzity pro akademické účely. Žádná část projektu tedy nemá komerční charakter.


###1.2 Typografická konvence

###1.3 Cílové publikum, návod ke čtení

###1.4 Rozsah projektu

###1.5 Odkazy


##2. Obecný popis

###2.1 Kontext systému

###2.2 Funkce produktu

###2.3 Třídy uživatelů

###2.4 Provozní prostředí

###2.5 Omezení návrhu a implementace

###2.6 Uživatelská dokumentace

###2.7 Předpoklady a závislosti

##3. Funkce systému

###3.1 Funkční požadavky

###3.2 Priority

##4.  Požadavky na vnější rozhraní

###4.1 Uživatelská rozhraní

###4.2 Hardwarová rozhraní

###4.3 Softwarová rozhraní

##5.  Další parametrické (mimofunkční) požadavky

###5.1 Výkonnostní požadavky

###5.2 Bezpečnostní požadavky

###5.3 Kvalitativní parametry

## Dodatek: Slovníček