# Ominaisuus Sähköpanta

* Ominaisuuden vastuuhenkilö: Jarmo Luostarinen
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Panta on sähkötoimisen haukkupannan tyylinen laite, jota voidaan ohjata Petcapsule App:in kautta videopuhelun yhteydessä.

### Käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 6](https://github.com/Jusqu123/kaatispaikka/wiki/K%C3%A4ytt%C3%B6tapaus-6-Lis%C3%A4osan-k%C3%A4ytt%C3%B6)
* [Use Case 5](https://github.com/Jusqu123/kaatispaikka/wiki/K%C3%A4ytt%C3%B6tapauskuvaus-5-Lis%C3%A4osan-k%C3%A4ytt%C3%B6%C3%B6notto)


### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan, että voin videopuhelun yhteydessä antaa tarvittaessa sähköpannan avulla pienen sähköiskun, ellei kieltoa totella


### Käyttöliittymänäkymä/mock

![](https://github.com/Jusqu123/kaatispaikka/blob/master/Electric_mock.PNG)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Panta toimii bluetooth-yhteydellä.
* Sähköisku voidaan antaa vain eläimen ollessa näkyvillä näyttöpäätteellä.
* Valinta pitää varmistaa kysymällä "Oletko varma, että haluat käyttää sähköpantaa?"
* Laitteen pitää sammua, jos käyttäjä ei käytä laitetta tuntiin.
* Häiriötilanteessa laitteen tulee sammua.
* Tämän ominaisuuden käynnistäessä käyttäjän henkilöllisyys tulee varmentaa uudelleen.
* Ohjelma ilmoittaa, jos akku on lopussa.


### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Sähkö-impulssi ei saa kestää yli 10ms
* Sähkö-impulssin voi antaa minimissään puolen tunnin välein.
* Laitteen rekisteröijän tulee olla täysi-ikäinen.
* Sähkö-impulssi ei saa olla liian voimakas.
* Akun tulee kestää 8h käytössä

### Ominaisuuteen liittyvät rajaukset

* Sähköiskua ei voi antaa yli 50 metrin etäisyydelle.


### Testauksessa huomioitavaa:

* Sähköisku ei saa olla liian voimakas


### Aikataulu/Roadmap
