# Ominaisuus Musiikin Toisto

* Ominaisuuden vastuuhenkilö: Juuso Jokio
* Status Hyväksytty

### Kuvaus

Omistaja voi soittaa lemmikilleen musiikkia pet capsule sovellukseen linkitetyn puhelimen kautta etänä.
Lemmikille voidaan myös laittaa radio kuulumaan.



### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan, että pystyn ajastamaan musiikin keston ja musiikin äänenvoimakkuuden, koska se tuo minulle turvallisen olon
* Ylläpitäjänä haluan, että musiikkia ei voida soittaa montaa tuntia putkeen

### Käyttöliittymänäkymä/mock

![](https://raw.githubusercontent.com/Jusqu123/kaatispaikka/master/musiccapsule.png)

[Simulointi](https://www.fluidui.com/editor/live/preview/p_Lwae6kTDLBQOiDclUdde9CQmFg40una8.1459419365114)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä näkee jatkuvasti ruudulla "Petcapsule"-logon
* Radio voidaan kytkeä päälle napista
* Musiikki voidaan kytkeä päälle napista
* Kappaleen nimi pitää olla näkyvissä
* Musiikin voimakkuus tulee näkyä näytöllä koko ajan


### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Uuden kappaleen vaihtaminen saa kestää enintään < 5.0 s
* Sovelluksella saa olla 100 000 käyttäjää yhtäaikaa online-tilassa
* Musiikkia voidaan soittaa vaikka Heiluttaja olisi toiminnassa

### Ominaisuuteen liittyvät rajaukset

* Tervehdysviestin muodon on noudatettava standardia ZZZ123.1
* Äänen voimakkuus on rajoitettu 50 dsb
* Radio ja oma musiikki ei voi soida yhtäaikaa


### Testauksessa huomioitavaa:



* [Testitapaus Musiikin voimakkuus](Testitapaus Musiikin voimakkuus)






