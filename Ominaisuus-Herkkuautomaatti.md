# Ominaisuus Herkkuautomaatti

* Ominaisuuden vastuuhenkilö: Jarmo Luostarinen
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Herkkuautomaatti antaa herkun lemmikille käyttäjän halutessa

### Käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 4](https://github.com/Jusqu123/kaatispaikka/wiki/K%C3%A4ytt%C3%B6tapaus-6-Lis%C3%A4osan-k%C3%A4ytt%C3%B6)
* [Use Case 6](https://github.com/Jusqu123/kaatispaikka/wiki/K%C3%A4ytt%C3%B6tapaus-6-Lis%C3%A4osan-k%C3%A4ytt%C3%B6)


### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan, että voin palkita lemmikkini hyvästä käytöksestä herkuilla.


### Käyttöliittymänäkymä/mock

![](https://github.com/Jusqu123/kaatispaikka/blob/master/Treat_mock.PNG)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Laite saa syöttää vain yhden herkun kerrallaan
* Käyttäjältä pitää kysyä varmistus käskystä.
* Laitteen pitää sammua virhetilanteessa.
* Laitteen pitää sammua, jos on käyttämättä 1h
* Laitteen tulee ilmoittaa herkkujen loppuessa.

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Uuden herkun saa antaa aikaisintaan viiden minuutin päästä.
* Laitteeseen pitää mahtua vähintään 20 herkkua
* Laitteen pitää sammua, jos on käyttämättä 1h

### Ominaisuuteen liittyvät rajaukset

* Herkun koko max 5*5cm


### Testauksessa huomioitavaa:

* Laite ei saa jumiutua toiminnassa.


### Aikataulu/Roadmap