### Testitapaus ID  : G3TR3KT

  * Testitapauksen suunnittelija: Juuso Jokio
  * Testitapauksen hyväksyjä: Juuso Jokio
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 24.04.2016 - Juuso Jokio - testitapaus luotu

### Testin kuvaus
Musiikin voimakkuuden testaus

### Testin tavoite

Tarkistetaan, ettei musiikin voimakkuus ylitä 50 desibeliä.

### Linkit

  * Vaatimus: [REQID10202]() Musiikin voimakkuus rajoitettu 50 desibeliin  
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [Musiikin Toisto](Ominaisuus 4 Musiikin Toisto)

### Alkutilanne (Pre-state): 

 Palvelu saavutettavissa, musiikintoisto asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)


Toista seuraavat voimakkuudet palvelun kuormitusasteilla 30%, 50%, 80% ja 100%
 1. Aseta musiikin voimakkuus
 2. Mittaa äänenvoimakkuus desibelimittarilla
 3. Nosta musiikin voimakkuutta asteittain
 4. Sammuta musiikki ja sulje sovellus

### Huomioitava testin aikana


 * *Huomioi:* toiston aikana puhelimen näyttö sammuu
 * *Huomioi:* musiikin voimakkuus niin, että 2% = 1db
 

### Testin lopputilanne (End-State)

Musiikin voimakkuuden vaihto onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS musiikkin voimakkuutta pystyi säätelemään onnistuneesti
