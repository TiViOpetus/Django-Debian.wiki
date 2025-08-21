# Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikeaa sovelluskehityksen aikaisesta ympäristöstä, jossa ei ole riittävää suojausta vihamielistä käyttäjää ajatellen. Seuraavass kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista:

![Tuontantoympäsitön periaatekaavio](https://github.com/TiViOpetus/Django-Debian/blob/main/docs/Pictures/periaatekaavio.png)

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille että lähiverkon ja langattoman lähiverkon verkon käyttäjille. Django-sovelluksen tietokantana on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietoja. **Gunicorn** on web-palvelu, joka luo yhteyden Django-sovellukseen.