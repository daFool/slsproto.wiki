* **globals.php** - sisältää sovelluksen toimintaan vaikuttavat globaalit muuttujat. Täältä löytyvät tietokannan käyttäjätunnus ja salasana, sekä tietokantaan liittyvät parametrit. 
* **helpers/** - hakemisto sisältää koodin, jonka Prototracker jakaa kirjastosovelluksen kanssa
  * **common.php** - sisältää tietokannan avaamisen sekä yleiskäyttöisiä "luokattomia" apufunktioita. Kutsuu myös istunnon hallintaa: session.php, joka sekin on jaettu tiedosto kirjastosovelluksen kanssa.
  * **database.php** - "rajapinta" tietokantaan, sisältää logitus-funktion log, joka kirjoittaa tietokannan logitaullun 
  * **google_auth.php** - Autentikointi Googlea-vastaan
* **session.php** - Istunnon käsittely. Kutsuu tarvittaessa google-kirjautumista: helpers/google_auth.php
* **html_base.html** - Sisältää html-rakenteen alun, latailee jqueryt, bootstrapit, datatablesin, autocompleten, tyylit jne..
* **index.php** - Sovelluksen pääsivu
  * **json_protot.php**  - Datatablesin kutsuma ajax-palvelu, joka lataa protoluettelon kannasta
  * **json_sessiot.php** - Datatablesin kutsuma ajax-palvelu, joka lataa protosessioluettelon kannasta
* **navbar.html** - Sisältää valikkoon liittyvän tekstin
* **footer.html** - Sivujen footer-tiedosto
* **datatables_language.js** - Datatablen lokalisaatiotiedosto
* **classes/** - hakemistossa on luokkia, jotka toteuttavat sovelluksen tietomallia
  * **protot**.php - kaikki mikä liittyy proto-tauluun ja protojen käsittelemiseen

  