Vahearuanne
 
Esimeses iteratsioonis on meie eesmärgiks lisaks mittefunktsionaalsele kasutajaliidesele valmis saada kuulutuse lisamise funktsionaalsus.
 
User story’d:
1. 	Kasutajana tahan ma lisada kuulutust, et rentida/müüa oma tehnikat.
2. 	Lehe külastajana tahan ma näha lehele lisatud kuulutusi, et mul oleks võimalik leida enda vajadustele vastavat tehnikat.
 
Funktsionaalsed nõuded:
Kuulutusele peab saama lisada pealkirja.
Kuulutusele peab saama lisada kirjeldust.
Kuulutusele peab saama lisada pilti.
Kuulutusele peab saama lisada kategooriat (müük/rent) ja alamkategooriat (kõlar/mikrofon…).
Kuulutusele peab saama lisada hinda.
Lisatud kuulutused peavad olema nähtavad pealehel.
Igal lisatud kuulutusel peab olema detailvaatenupp.
Kuulutuse detailvaatenupp viib kuulutuse detailvaatesse, kus kuvatakse kõik kuulutuse lisamisel sisestatud info.
 
Taskid:
-        Andmebaasi üles seadmine. Mahuhinnang:  8 (DL: 5. nädala KOLMAPÄEV, 27.02) Vastutaja: Terve meeskond koos.
 
-        Kuulutuse andmete salvestamine. Mahuhinnang:  5 (DL: 6. nädala TEISIPÄEV, 06.03) Vastutaja: Lepime kokku 27.02 kohtumisel
 
-        Lisatud kuulutuse pealehel kuvamine. Mahuhinnang:  3 (DL: 6. nädala TEISIPÄEV, 06.03) Vastutaja: Lepime kokku 27.02 kohtumisel
 
-        Pealehelt on võimalik liikuda lisatud kuulutuse detailvaatesse. Mahuhinnang:  3 (DL: 6. nädala TEISIPÄEV, 06.03) Vastutaja: Lepime kokku 27.02 kohtumisel
 
Raport meeskonnaliikmete tööst alatest projekti alguses
 
Marian -  olen siis laadinud projekti githubi(sidunud eclipsi githubiga) ning teinud vaate eraisiku ja ettevõtte kasutajaks registeerimise kohta. Lisaks olen teinud neid videosid, mis on antud iga nädalal, olen teinud Aurelia projekti, hetkel proovin seda committida üles git  ehk Aurelia projekti(kuid hetkel on viperused, kuid üritan homse päevaga need ära lahendada) olen uurinud Aurelia kohta, Giti, gradle, npm, jspm ning Spring Booti kohta.  
 
Dianne – Kasutajaliidese jaoks tegin pealehe ja kuulutuse lisamise vaate. Giti ja Eclipsi vaheline suhtlus toimib. Iganädalaselt vaatan ained.ttu.ee keskkonda üles laetud videosid ja uurin paralleelselt seal käsitletud tehnilise stacki tükkide kohta juurde. Igapäevaseks tööks on tehnilise stacki erinevate komponentide olemasolu põhjustest ja vajalikkusest aru saamine (eelnevalt olen kokku puutunud vaid Visual Studioga ja üsna raske on mõista iga erineva tüki vajadust). Lisaks olen lugenud ja loen Java basic asjade kohta.
 
Anni-Brit - Esialgseks kasutajaliideseks tegin kuulutuse detailvaate. Olen läbi vaadanud ained.ttu-sse üles laaditud vided, teinud läbi Aurelia kodulehel pakutud algsed tutorialid ning otsinud lisainfot erinevatest allikatest - W3Schoolsi AngularJS õpetused on pisut selgust loonud Javascripti frameworkide põhimõttelise olemuse kohta. Spring Booti õppimiseks kasutan Youtube-s kättesaadavaid kasutaja JavaBrains õppevideosid. Raskusi valmistab meile antud tehnilise stacki koos toimimise hoomamine, eelkõige varasema kogemuse puudumise tõttu.
 
Lühike ülevaade projekti sisust
Meie projektiks on helitehnika rentimise/müümise portaal. Olemuselt on meie idee sarnane osta.ee’ga, kuid kuulutuste fookus on ühel kindlal valdkonnal. Kuulutuste lisamise jaoks on vaja kasutajaks registreerida. Kuulutusi vaadata saab aga iga lehe külastaja. Kasutaja saab enda lisatud kuulutusi muuta ja kustutada. Kõigi kasutajate lisatud kuulutusi saab muuta ja kustutada admin.
 
Probleemid/küsimused
 
1.     Kui valime Aurelia, siis kas me Reacti ei pea puudutama?
2.     Kas Aurelia porjekti html taga on Java või JavaScript? Aurelia laseb ainult JavaScripti taha kirjutada. 
3.     Abi oleks meil kindlasti vaja andmebaasidega, sedasi nullist ei ole meist keegi kunagi andmebaasidega tegelenud.
4.     Sooviks kõigist tehnilise stacki komponentidest videot, kus on paari lausega öeldud, milleks me neid kasutama peame. See aitaks kõiki neid paremini enda peas kaardistada ja mõista.
