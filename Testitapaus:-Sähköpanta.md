### Testitapaus ID  : Sähköpannan käyttö

  * Testitapauksen suunnittelija: Jarmo Luostarinen
  * Testitapauksen hyväksyjä: Sampsa Kautto
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 24.03.2016 - Jarmo Luostarinen - Ennen ohjelmointia tehtävä testaus
* versio 1.0 - 24.03.2016 - Sampsa Kautto - testitapaus hyväksytty


### Testin kuvaus

Tarkastetaan sähköpannan turvallisuus ja toiminnallisuus

### Testin tavoite

Tarkistetaan, ettei panta ole haitallinen ja toimii käskystä.

### Linkit

  * Vaatimus:    
  * Käyttötapaus:[Sähköpanta](https://github.com/Jusqu123/kaatispaikka/wiki/Ominaisuus-S%C3%A4hk%C3%B6panta)
 

### Alkutilanne (Pre-state): 

PetCapsule on käynnissä, sähköpanta asennettu sovellukseen.

### Testiaskeleet (Test Steps)


 1. käynnistä lisäosa: sähköpanta
 2. Paina nappia, joka antaa käskyn sähköiskulle
 3. Tarkastele ettei sähköisku ole liian voimakas

### Huomioitava testin aikana

esim
 * *Huomioi:* Sähköpanta käynnistyy
 * *Huomioi:* Sähköpanta antaa sähköiskun
 * *Huomioi:* Sähköisku ei ole liian voimakas

### Testin lopputilanne (End-State)

Sähköpanta aktivoitui, eikä aiheuta eläimelle vahinkoa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Sähköpanta käynnistyy, eikä anna vaarallista määrää sähköä
FAIL Sähköpanta ei käynnisty, tai grillaa lemmikin