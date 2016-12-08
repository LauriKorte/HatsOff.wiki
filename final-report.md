# Loppudokumentaatio

Tämä on virallinen loppudokumentaatio IIO13200 ASP.NET-ohjelmointikurssin harjoitustyölle, joka toteutettiin syksyllä 2016. Harjoitustyö tehtiin kolmen (3) ryhmäläisen voimin.

Tekijät: Eppu Heilimo, Lauri Korte ja Antti Mäkelä.

### Harjoitustyöhön pääsee käsiksi [**hatsoff.trinedy.eu**](http://hatsoff.trinedy.eu) osoitteesta.

# Sisältö

1. [**Tietoa ohjelmasta**](#1-tietoa-ohjelmasta)  
1.1 [Toteutetut toiminnalliset vaatimukset](#11-toteutetut-toiminnalliset-vaatimukset)  
1.2 [Ei-toteutetut toiminnalliset vaatimukset](#12-ei-toteutetut-toiminnalliset-vaatimukset)  
1.3 [Ylimääräiset ominaisuudet](#13-ylimääräiset-ominaisuudet)  
1.4 [Ei-toiminnalliset vaatimukset](#14-ei-toiminnalliset-vaatimukset)
2. [**Asennus**](#2-asennus)  
2.1 [Huomioitavaa asennuksessa](#21-huomioitavaa-asennuksessa)  
2.2 [Tarvittavat kirjastot](#22-tarvittavat-kirjastot)  
2.3 [Konfiguroitavat asiat](#23-konfiguroitavat-asiat)
3. [**Kuvankaappaukset**](#3-kuvankaappaukset)
4. [**Ohjelman tarvitsemat tiedostot**](#4-ohjelman-tarvitsemat-tiedostot)  
4.1 [Tietokanta](#41-tietokanta)  
5. [**Bugit, ongelmat ja jatkokehitys**](#5-bugit-ongelmat-ja-jatkokehitys)
6. [**Yhteenveto**](#6-yhteenveto)  
6.1 [Mitä opimme?](#61-mitä-opimme)  
6.2 [Haasteita](#62-haasteita)  
6.3 [Parannettavaa](#63-parannettavaa)  
7. [**Projekti**](#7-projekti)  
7.1 [Tekijät](#71-tekijät)  
7.2 [Vastuut](#72-vastuut)  
7.3 [Arvosanaehdotukset](#73-arvosanaehdotukset) 

*** 

# 1. Tietoa ohjelmasta
Tämä ohjelma toteutettiin IIO13200 ASP.NET-ohjelmointikurssin harjoitustyönä syksyllä 2016. Ohjelma on eräänlainen "graafinen reaaliaikainen sosiaalinen media", jota eräät voivat myös kutsua "peliksi", vaikkei se sitä varsinaisesti olekaan. Kyseessä on netissä toimiva ohjelma, joka sijoitettu GoDaddy-palveluun. Jokainen, jolla on käytössään tietokone sekä internet yhteys voivat käyttää ohjelmaa.

Palvelinpuolen ohjelmistot ovat kirjoitettu C# ASP.NET teknologiaa käyttäen. Client-side rajapinta on kirjoitettu suureksi osaksi JavaScriptillä sekä TypeScriptillä.

## 1.1 Toteutetut toiminnalliset vaatimukset
Varsinaista vaatimusmäärittelyä ei koskaan toteutettu, mutta joitain ideoita on ollut mukana alusta asti. Nämä voidaan lukea [projektisuunnitelmasta](planning), mutta niitä luetellaan myös seuraavaksi:

Toteutuneet vaatimukset:
* Käyttäjän rekisteröityminen ja kirjautuminen sovellukseen käyttäen MySql-tietokantaa.
* Sovelluksen päänäkymä, jossa muut käyttäjät voidaan nähdä liikkumassa.
* Käyttäjä pystyy keskustelemaan muiden käyttäjien kanssa.

## 1.2 Ei-toteutetut toiminnalliset vaatimukset
Sovellus sisältää myös suunniteltuja ominaisuuksia, joita ei liitetty lopulliseen tuotokseen.

Ei-toteutetut vaatimukset:
* "Top Hatters"-highscore lista, koska sovellukseen ei ole lisättynä taistelumekaniikkaa.
* Crud-interface; sovelluksessa ei ole admin käyttäjää.

## 1.3 Ylimääräiset ominaisuudet
Koska teknologioiden opettelut veivät siivun varatuista resursseistamme, emme voineet lisätä kaikkea mitä olisimme halunneet. 

Ylimääräisiä ominaisuuksia:
* Chat

## 1.4 Ei-toiminnalliset vaatimukset
Tietoturvallisuus:

Käyttäjien kirjautumistiedot salataan SHA512-menetelmällä sekä suolataan, jonka jälkeen ne tallennetaan tietokantaan. Turvallisuutta voidaan käyttäjien kannalta pitää hyvällä tasolla, mutta emme suosittele käyttämään sellaisia tunnuksia, joita käyttäjä saattaa käyttää jossain toisessa palvelussa. Tämä on vain varotoimenpide.

# 2. Asennus

Ohjelman asennus tapahtuu seuraavasti: 
  
1. Kloonaa tämä repositorio  
2. Avaa Visual Studio solution  
3. Jos VS2015 ei lataa vaadittuja paketteja automaattisesti, kirjoita Nuget "Package Manager" konsoliin "nuget restore"  
4. Valitse "build" valikosta "publish hatsoff"  
5. Profile kohdassa luo uusi profiili  
6. Valitse publish method FTP  
7. Syötä palvelin tiedot  
8. Paina "publish"  

Tämän jälkeen odota, kunnes ohjelma ilmoittaa onnistuneesta julkaisusta.

## 2.1 Huomioitavaa asennuksessa
* Ohjelma vaatii .NET 4.5.2 yhteensopivan Windows palvelimen ja MySQL-tietokannan
* Release build kuuluisi toimia sellaisenaan .NET 4.5.2 yhteensopivalla palvelimella

## 2.2 Tarvittavat kirjastot
* Tarvittavat kirjastot löytyvät packages.config tiedostosta ja visual studion kuuluisi ladata ne automaattisesti

## 2.3 Konfiguroitavat asiat
* Web.config tiedostoon täytyy vaihtaa oikea connectionstring MySQL kantaa varten

# 3. Kuvankaappaukset
Nämä kuvankaappaukset ovat esimerkki tapauksia sovelluksesta.

![](https://github.com/LauriKorte/HatsOff/blob/master/assets/beingsocial.png)
![](https://github.com/LauriKorte/HatsOff/blob/master/assets/getready.png)

# 4. Ohjelman tarvitsemat tiedostot

Ohjelma tarvitsee useita tiedostoja sekä asiakkaan että palvelimen puolella, mistä useat näistä on jaettu. Päädyttiin käyttämään JSON formaattia sen helpon JavaScript integraation vuoksi.

## 4.1 Tietokanta

Ohjelma käyttää MySQL-tietokantaa. Resurssien loppumisen vuoksi tietokannan alkuperäinen kokonaisuus ei toteutunut. .NET ohjelmointikurssin aikana toteutettiin vain kirjautuminen ja rekisteröityminen ohjelman puolella. Tietokanta itsessään on suunniteltu ja toteutettu sisältämään enemmän tietoa pelaajasta/käyttäjästä. Ohjelma käyttää Json-formaattia staattisen tiedon tallentamiseen (Esim. Pelikartan tiedot, mahdolliset hatut).
Suuri osa hattu- tietokannan tiedoista on tarkoitettu jatkokehitykseen.

Kuvan tietokannan rakenteesta löydät alta. Kyseessä on Labranetin MySql-kanta, joka on hieman vanhempi versio nykyisin käytössä olevasta, mikä vuorostaan sijaitsee GoDaddy-palvelimella.
  
![database_ermodel](https://github.com/LauriKorte/HatsOff/blob/master/assets/database.PNG)

GoDaddy-palvelimella on esimerkiksi Inventory_has_Items- välitaulu, jota on tarkoitus käyttää tulevaisuudessa, jos ohjelmaan implementoidaan käyttäjien inventaario ja taistelumekaniikka.

# 5. Bugit, ongelmat ja jatkokehitys

Ohjelmiston kilpailullinen kaksintaisteluominaisuus poistettiin käytöstä sen bugien ja ongelmien vuoksi. Resurssien loppumisen vuoksi se siirrettiin jatkokehitykseen.

Server - Client yhteys ei ole täysin aukoton: käyttäjä voi kokea yhteyden katkonaisuuksia palvelimesta riippuen.

Palvelin ei ole mikään tehomylly, sen huomattiin kaatuvan jo seminaariesittelyssä. Tästä ei kuitenkaan ole täyttä varmuutta; kyseessä on saattanut myös olla palvelimesta riippumaton muuttuja.

# 6. Yhteenveto
Tässä luvussa käsittelemme, mitä opimme, mitä haasteita meillä työhön liittyen oli sekä mitä olisi voinut tehdä toisin.

## 6.1 Mitä opimme?

* Client server yhteys tulisi suunnitella perusteellisemmin.
* Opimme tehokasta TypeScript ohjelmointikieltä.
* NuGet pakettien käsittely.
* Ei kannata toivoa liikaa Linuxin ja ASP.NET:in yhteensopivuudesta.
* Monisäikeinen ohjelmointi ja säikeiden kontrollointi.
* Karttojen luontia varten käytettävä Tiled-ohjelma.
* SignalR:n käyttö ei oikeastaan ollut tarkoituksenmukaista.

## 6.2 Haasteita

 * Aika - Loppui kesken   
 * SignalR - Kuuluisi helpottaa TCP-yhteyksien luomista, mutta opettelu vaati yllättävän paljon aikaa
 * Palvelimen ja clientin synkronointi - Pelin logiikka on sidottu ns. "Frames per second" lukuun (Kuinka monta kertaa sekunnissa WebGL piirtää pelin selaimeen), joten palvelimen päivitys/broadcast taajuus oli vaikea synkronoida clientin kanssa.

## 6.3 Parannettavaa

Projektin alkuperäisestä suunnitelmasta sekä toteutuksen aikana tulleista ideoista suuri osa meni jatkokehitykseen. Projekti vaatisi valtavasti lisää aikaa. Muutama ohjelman komponentti tulisi suunnitella ja toteuttaa uusiksi.
Kommentointi voisi olla tarkempaa, mutta koodi on melko itseään kommentoivaa.

# 7. Projekti

## 7.1 Tekijät
Projekti tuotettiin kolmen (3) hengen ryhmässä, johon kuuluivat Eppu Heilimo, Lauri Korte ja Antti Mäkelä.

## 7.2 Vastuut

 * Eppu Heilimo - SignalR / Palvelimen ja clientin synkronointi
 * Lauri Korte - Tietokanta ja sen käsittely / Html interface / Grafiikka
 * Antti Mäkelä - Client puolen moottori / Grafiikka ohjelmointi

Huom. Vastuut eivät tarkoita, että henkilö olisi toteuttanut vastuualueen yksin, vaan jokainen ryhmän jäsen oli tekemisissä jokaisen alueen kanssa. 

## 7.3 Arvosanaehdotukset
Ryhmään kuului kolme (3) henkeä. Tällöin maksimi pistemäärä harjoitustyöstämme on **90 pistettä**, eli jokainen ryhmäläinen saisi maksimissaan **30 pistettä**.

Ehdotus kokonaispisteistä: **84/90**

Pisteiden jakautuminen ryhmäläisten kesken: **Pisteet on katsottu jakautuvan tasan (28 & 28 & 28), eli 28/30 jokaiselle**