Dette prosjektet krever at følgende teknologier er installert:
* Git (installer fra https://git-scm.com/downloads)
* Python 3 og pip (installer fra https://www.python.org/downloads)

Utfør så disse trinnene:
1. Åpne CMD/terminalen, naviger til en ønsket mappe og klon prosjektet med `git clone https://gitlab.stud.idi.ntnu.no/programvareutvikling-v19/gruppe-15.git`
2. Naviger så til det klonede prosjektet med å skrive `cd gruppe-15` i terminalen
3. **(Valgfritt)** Lag en virtuelt miljø og aktiver det før trinn *5.*<br>
*(Tips for PyCharm-brukere):* Åpne denne mappen i PyCharm. Så File -> Settings -> Project interpreter -> add... -> velg python3
5. Skriv `pip install -r requirements.txt` i terminalen (med det virtuelle miljøet aktivert `source envname/bin/activate`)
6. Skriv `python manage.py makemigrations` i terminalen
7. Skriv `python manage.py migrate` i terminalen
8. Skriv `python manage.py createsuperuser` i terminalen
9. Skriv `python manage.py runserver` i terminalen
10. Nettsiden kan nå besøkes med å skrive `http://localhost:8000` i nettleseren din 