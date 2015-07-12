* **globals.php** - sisältää sovelluksen toimintaan vaikuttavat globaalit muuttujat. Täältä löytyvät tietokannan käyttäjätunnus ja salasana, sekä tietokantaan liittyvät parametrit. 
* **helpers/** - hakemisto sisältää koodin, jonka Prototracker jakaa kirjastosovelluksen kanssa
  * **common.php** - sisältää tietokannan avaamisen sekä yleiskäyttöisiä "luokattomia" apufunktioita. Kutsuu myös istunnon hallintaa: session.php, joka sekin on jaettu tiedosto kirjastosovelluksen kanssa.
  * **database.php** - "rajapinta" tietokantaan, sisältää logitus-funktion log, joka kirjoittaa tietokannan logitaullun 
  * **google_auth.php** - Autentikointi Googlea-vastaan
* **session.php** - Istunnon käsittely. Kutsuu tarvittaessa google-kirjautumista: helpers/google_auth.php

  