## Testitapaus ID : Pallokonnen pallon ampuninen

    Testitapauksen suunnittelija: Sampsa Kautto
    Testitapauksen hyväksyjä: Jarmo Luostarinen
    Luontipvm : 24.03.2016

### Päivityshistoria

  
    versio 0.1 - 24.03.2016.2015 - Sampsa Kautto - testitapaus luotu

### Testin kuvaus

Tarkistamme toimiiko pallokoneen toiminto pallon ampuminen.

### Testin tavoite

Testaamme että pallo lähtee koneesta ja se kestää enimmäkseen 5 sekunttia toimninnon annosta.

### Linkit

    * Vaatimus: Pallo lähtee koneesta ja ei kestä kauempaa kuin 5 sekunttia.
    * Käyttötapaus: [Use case](https://github.com/Jusqu123/kaatispaikka/wiki/K%C3%A4ytt%C3%B6tapaus-Pallokone)
    * Ominaisuus:[pallokone](https://github.com/Jusqu123/kaatispaikka/wiki/Ominaisuus-7-:-Pallokone)

### Alkutilanne (Pre-state):

Palvelu saavutettavissa, Lisälaite pallokone on asennettu oikein ja käyttäjä on kirjautunut sisään Petcapsulepalveluun.

### Testiaskeleet (Teststeps)
Toista toiminto niin että kaikki pallot ovat lähteneet koneesta onnistuneesti.

    1. Lisälaite Pallokone on asennettu
    2. Pallot on ladattu koneeseen
    3. Ammu pallot onnistuneesti

    Huomioitava testin aikana

    Huomioi: Kaikki laitteet ovat asennettu oikein
    Huomioi: Videopuhelu ominaisuus on käytössä (jos käyttäjä haluaa)
   

### Testin lopputilanne (End-State)

 Pallot lähtivät koneesta onnistuneesti ja ajallaan (5s max)

   

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Pallot lähtivät koneesta > Aikaa kului noin 5 sekunttia