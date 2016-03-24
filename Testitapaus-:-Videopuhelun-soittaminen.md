## Testitapaus ID : Pallokonnen pallon ampuninen

    Testitapauksen suunnittelija: Sampsa Kautto
    Testitapauksen hyväksyjä: Jarmo Luostarinen
    Luontipvm : 24.03.2016

### Päivityshistoria

    versio 1.0 - 28.10.2016 - Sampsa Kautto - Videopuhelu tehty onnistuneesti
    versio 0.1 - 24.03.2016.2015 - Sampsa Kautto - testitapaus luotu

### Testin kuvaus

Tarkistamme tomiiko videopuhelun soittaminen ongelmitta.

### Testin tavoite

Tavoitteena on soittaa onnistuneesti videopuhelu ja saada kuva tomimaan

### Linkit

* Vaatimus: Videopuhelu suoritettu ongel,mitta ja kuvassa korkeintan 7,2 sekunnin viive 
* Käyttötapaus:[Use case](https://github.com/Jusqu123/kaatispaikka/wiki/K%C3%A4ytt%C3%B6tapaus:-Videopuhelun-soittaminen)
* Ominaisuus:[Videopuhelu](https://github.com/Jusqu123/kaatispaikka/wiki/Ominaisuus-9-Videopuhelu)

### Alkutilanne (Pre-state):

Käyttäjä on kirjautunut sisään palveluun ja on asentanut kameran onnistuneesti.

### Testiaskeleet (Teststeps)
Soita videopuheluja niin monta kertaa, että tämä on onnistunut vaatimusten mukaisesti

    1. Kamera asennettu onnistuneesti
    2. Käyttäjä on kirjautunut sisään
    3. Soittaa videopuhelun

    Huomioitava testin aikana

    Huomioi: Kaikki laitteet ovat asennettu oikein
    Huomioi: Vaati internet yhteyden.
    Huomioi: On hommannut petcapsulen.
   

### Testin lopputilanne (End-State)

 Videopuhelu suoritettu onnistuneesti ja kuvassa oli vain 5 sekunnin viive.

   

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Puhelu soitettu onnistuneesti > Kuvan viive vain 5 sekunttia