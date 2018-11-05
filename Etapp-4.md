# Mis on varem arvestamata jäänud?

* Tegelikult valmisid juba teiseks etapiks võtted Andmebaasi andmete esitamine (sh. JOIN lause) ja Agregeeritud andmete esitamine. Ligi pääseb neile andmebaasi testi lehelt.

# Mida tegime?

* Võte: Veebilehel sisu esitamine kaardil. Implementeeritud "about" lehele, API võti töötab ainult heroku testkeskkonnas et välistada privaatvõtme vargust.

* Võte: Mitmekeelne kasutajaliides. Töötab igal lehel, kui lisada URLi parameetriks "lang". Nt "?lang=et" URLi lõpus kuvaks saidi sisu eesti keeles. Hetkel on toetatud eesti ja inglise keeled.

* Võte: JavaScriptiga lehel muudatuste tegemine vastusena kasutaja tegevustele: kasutaja hetkel külastatava lehe link päises muudetakse rasvaseks.