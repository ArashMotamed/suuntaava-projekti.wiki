Welcome to the suuntaava-projekti wiki!

📄 Suuntaava-projekti – Dokumentaatio

🟢 1. Johdanto

Tämä projekti on osa automaatiotekniikan harjoitustyötä, jossa rakennetaan IoT-tietovirta anturidatan vastaanottamiseksi, käsittelemiseksi ja tallentamiseksi pilvipalveluun.

Projektin tarkoitus:
- Vastaanottaa sensoreiden dataa MQTT:n avulla
- Tallentaa data MongoDB Atlas -pilvipalveluun
- Ajaa koodi Heroku-taustapalvelussa (worker)

Käytetyt teknologiat:
- Node.js (JavaScript)
- MQTT (Mosquitto)
- MongoDB Atlas
- Heroku (dyno, worker-prosessi)
- Git + GitHub


🟢 2. Järjestelmän rakenne

Tietovirta:

Sensorit → MQTT (Mosquitto) → Node.js-sovellus → MongoDB Atlas

Sovellus käyttää Mosquitton julkista välityspalvelinta `test.mosquitto.org`. Kaikki `automaatio/#` -topicin viestit vastaanotetaan ja tallennetaan `sensordata2`-kokoelmaan MongoDB:ssä.


🟢 3. Asennusohjeet (paikallisesti)

bash
git clone https://github.com/ArashMotamed/suuntaava-projekti.git
cd suuntaava-projekti
npm install
node index.js


Varmista myös:
- MongoDB Atlas -yhteys (`uri` määritelty koodissa)
- MQTT toimii (voit testata Mosquitton debug-klientillä)



🟢 4. Heroku-julkaisu

Projektissa käytetään `Procfile`-tiedostoa, jossa määritellään worker-prosessi:


worker: node index.js


Julkaisun vaiheet:

1. Repo yhdistetty Herokuun Deploy-välilehdellä
2. Paina “Deploy Branch”
3. Käynnistä prosessi komentorivillä:

bash
heroku ps:scale worker=1 --app suuntaava-projekti-arash



🟢 5. Haasteet ja ratkaisut


| `.git` kansio upotettu vahingossa | Poistettiin välimuistista ja aloitettiin alusta |
| `npm start` virhe | Lisättiin `"start": "node index.js"` package.jsoniin |
| MongoDB-yhteys ei näkynyt | Varmistettiin oikea URI ja tietokannan nimi |
| Heroku-prosessi kaatui | Lisättiin oikea `Procfile`, käytettiin `worker`-tyyppiä |


🟢 6. CICD.bat

⚙️ cicd.bat: Projektin lopuksi testattiin `cicd.bat`-komentosarjaa, jonka tarkoituksena on automatisoida sovelluksen julkaisu Herokuun. Skripti sisältää vaiheet tiedostojen lisäämisestä Git-versiohallintaan, commitin tekemisestä Herokuun julkaisuun, dynojen skaalaamiseen sekä Heroku-lokien tarkasteluun.

Kehitin skriptistä myös laajennetun version, joka:
- tarkistaa onko muutoksia ennen commitia
- suorittaa automaattisen päivityksen Herokuun
- tallentaa Herokun lokit tiedostoon `heroku_logs.txt`

Skripti nopeuttaa ja helpottaa toistuvaa julkaisuprosessia, ja auttaa samalla seuraamaan mahdollisia virheitä ilman manuaalisia vaiheita.

git add .
git commit -m "new commit"
git push heroku master
heroku scale worker=1 web=0
heroku logs


🟢 7. Lopputulos ja opit

- MQTT-yhteys toimii ja viestit saadaan Node-sovellukseen
- Data tallentuu onnistuneesti MongoDB Atlas -tietokantaan
- Sovellus toimii Herokun taustapalvelimella ilman manuaalista käynnistystä

Opin:
- Kuinka MQTT toimii Node.js:ssä
- Miten MongoDB yhdistetään pilveen
- Herokun deploy-prosessi ja `Procfile`n merkitys
- Miten virheilmoituksia tulkitaan ja ratkaistaan käytännössä
- Kokeilin cicd.bat


🟩 Päivitetty: 16.4.2025  
🧑‍💻 Tekijä: Arash Motamedi  
🔗 GitHub: [[ArashMotamed/suuntaava-projekti](https://github.com/ArashMotamed/suuntaava-projekti)]

