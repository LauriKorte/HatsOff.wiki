# Suunnitelma

Tämä dokumentaatio on virallinen suunnitelma syksyllä 2016 toteutettavaan harjoitustyöhön IIO13200 .NET ohjelmoinnin opintojaksolle.


## Hat Simulator 2000 (tunnetaan myös nimellä HatsOff)

#### Tekijät: Eppu Heilimo, Lauri Korte ja Antti Mäkelä

- Tarkoituksenamme on tehdä eräänlainen monen pelaajan peli (MMORPG), jossa käyttäjät liikuttelevat hattuja (erilaisia sellaisia).
- Applikaatiossa toteutetaan reaaliaikaista tiedonsiirtoa käyttämällä SignalR:ää.

### Käytettävät teknologiat:
- C#, ASP.NET
- Javascript, WebGL, JQuery
- MySql, XML
- SignalR

### Applikaation ominaisuuksia (alustavia)
- Käyttäjät kirjautuvat sisään omilla tunnuksillaan (tai toistensa) tai tekevät uudet tunnukset.
- Käyttäjän näkymä siirtyy reaaliaikasesti päivittyvään pelinäkymään, missä muut pelaajat voidaan nähdä liikkumassa.
- Käyttäjä voi liikuttaa omaa avatariaansa pelimaailmassa ja vuorovaikuttamaan ympäristönsä ja muiden pelaajien kanssa.
- Vaikka pelaajille näytetään graafinen esitys Javascriptillä, suoritetaan ohjelman logiikat ASP.NETin serverin puolella. kyllä
- Highscoret "Top Hatters"-lista, toteutetaan klassisella ASP.NETillä.
- Crud-interface; admin käyttäjät voivat muokata joitain pelin datoja.

Login-näkymä

![](https://github.com/LauriKorte/HatsOff/blob/master/assets/login.png)
***
Hattuja (käyttäjien avatarit)

![](https://github.com/LauriKorte/HatsOff/blob/master/assets/hats.png)
***
Alustavaa applikaationäkymää (siis kaupunkia kuvaava kartta)

![](https://github.com/LauriKorte/HatsOff/blob/master/assets/map.png)