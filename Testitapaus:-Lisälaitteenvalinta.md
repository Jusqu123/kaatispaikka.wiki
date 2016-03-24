### Testitapaus ID  : Lisälaitteenvalinta

  * Testitapauksen suunnittelija: Jarmo Luostarinen
  * Testitapauksen hyväksyjä: Sampsa Kautto
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 24.03.2016 - Jarmo Luostarinen - Ennen ohjelmointia tehtävä testaus
* versio 1.0 - 24.03.2016 - Sampsa Kautto - testitapaus hyväksytty


### Testin kuvaus

Tarkastetaan löytyykö alasvetovalikosta rekisteröidyt lisälaitteet

### Testin tavoite

Tarkistetaan, että sovellus vastaanottaa ja tallentaa käyttäjän aktivoimat lisälaitteet.

### Linkit

  * Vaatimus:    
  * Käyttötapaus:[Lisäosan käyttöönotto](https://github.com/Jusqu123/kaatispaikka/wiki/K%C3%A4ytt%C3%B6tapaus-6-Lis%C3%A4osan-k%C3%A4ytt%C3%B6)
 

### Alkutilanne (Pre-state): 

PetCapsule on käynnissä, lisäosia ei ole asennettu.

### Testiaskeleet (Test Steps)


 1. Asenna lisäosa
 2. Asenna toinen lisäosa
 3. Tarkastele tunnistaako sovellus lisäosat

### Huomioitava testin aikana

esim
 * *Huomioi:* Lisäosat tallentuu sovellukseen käyttäjän käytettäväksi
 * *Huomioi:* Lisäosat löytyvät valikosta
 * *Huomioi:* Lisäosat aktivoituvat

### Testin lopputilanne (End-State)

Lisäosat tallentui sovellukseen ja löytyi valikosta, sekä aktivoitui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Lisäosat tallentuu ja löytyy valikosta, sekä on aktivoitavissa
FAIL Lisäosa ei tallennu, löydy ,tai käynnisty 