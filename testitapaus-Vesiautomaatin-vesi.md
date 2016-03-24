### Testitapaus ID  : W4T3RP00L

  * Testitapauksen suunnittelija: Juuso Jokio
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 24.03.2016 - Tarhytti - annostelijaan tehty muutoksia
* versio 1.0 - 24.03.2016 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - Juuso Jokio - testitapaus luotu

### Testin kuvaus

Tarkistetaan, että vesiautomaatti toimii moitteettomasti

### Testin tavoite

Testin tavoitteena nähdä, että vesi tulee automaatista oikean lailla

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [Ominaisuus Vesiautomaatti](Ominaisuus Vesiautomaatti)

### Alkutilanne (Pre-state): 

 Palvelu saavutettavissa, veden annostelu mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet täytön kuormitusasteilla 30%, 50% ja 80%
 1. aseta vesi täyttöaukkoon
 2. Mittaa veden määrä suhteessa prosentteihin
 

### Huomioitava testin aikana

esim
 * *Huomioi:* täytön määrä
 * *Huomioi:* veden lämpötila
 

### Testin lopputilanne (End-State)

Vesiautomaatin täyttö onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Vettä tuli määrällisesti oikean verran
