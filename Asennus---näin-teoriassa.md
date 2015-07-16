1. Hae slskirjaston kamat gitistä - oho, hupsis, ei toistaiseksi onnistu
2. Kloonaa tämä samalle tasolle kuin mitä kloonasit slskirjaston
3. Luo tietokanta:
  1. createuser slsproto
  2. createdb slsproto -O slsproto
  3. Aseta salasana: 
    1. psql slsproto
    2. alter user slsproto with password 'ja tähän se joku himmee stringeli'
    3. \q
  4. psql -U slsproto -h 127.0.0.1 slsproto
  5. \i kanta.sql
  6. \q
4. Kopioi private_default.php private.php ja täydennä.
5. Korjaa globals.php:on oikea kantakone ja -polku
6. Mukiloi web-palvelimen konfiguraatio niin, että jokin osuu kloonaamaasi hakemistoon
7. Testaa. Muista, että virheen sattuessa oksennetaan kantakäyttäjä ja tämän salasana naamalle.

