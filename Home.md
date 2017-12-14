# TTMS0400 Harjoitustyö / Miikka Mäkelä K2038

## Suunnittelu

<img width="800px" src="https://i.imgur.com/yzlpLL3.png">

***

Lähdin liikkeelle suunnittelemalla pääsivun Photoshopissa (yläpuolinen kuva), jonka avulla muut sivut tulivatkin sitten helposti samankaltaisiksi. Halusin luoda jotain yksinkertaista mutta silti tarpeeksi näyttävää. Pidin tietenkin myös mobiilin mielessä, enkä halunnut menettää tunnelmaa sinne puolelle siirryttäessä. Valitsin punaisen pääväriksi koska se kuvaa mielestäni luonnettani ja luo tietynlaisen fiiliksen vierailijalle. Suunnittelussa ei kulunut kauhean pitkään.

Logo on omankäden tuotos, joka on ollut olemassa jonkun aikaa. SVG muotoon en sitä kuitenkaan vielä taikonut.


## Toteutus

### Kansiorakenteet
<img src="https://i.imgur.com/PQeOKqM.png">

<img src="https://i.imgur.com/M2aDqdk.png">

Valitsin Bootstrapin koska halusin oppia sitä ja siitä on olemassa kiva dokumentaatio. Sillä on myös näppärä saada paljon aikaan, kunhan alkukankeudesta pääsee eteenpäin. Google Fontseja käytin koska niitä on helppo ottaa käyttöön ja vaihdella nopeasti, eivätkä ne hidasta sivua liikaa. Plussaa myös se ettei tarvitse miettiä oikeuksien kanssa liikaa. 

Itse koodauspuolella eniten hankaluuksia toivat media queryt ja navigaation saaminen haluamani kaltaiseksi etenkin mobiilipuolella. Myös ”karuselli” systeemin optimointi omanlaiseksi tuotti jonkin verran harmaita hiuksia. **Bootstrappia** itsessään on helppo käyttää, vaikka välillä on vaikea päästä käsiksi jo ennalta määrättyihin tyyleihin. Olin jo aiemmin päättänyt, että haluan käyttää glyphiconeita. Ne eivät kuitenkaan ilmeisesti ole enää osa kokonaisuutta Bootstrap 4:ssä, joten en päivittänyt toteutusta siihen. Teen sen varmaan myöhemmin ja otan kuvakkeet käyttöön FontAwesomen kautta. Sivun alalaitaan ilmestyvän nuolen toiminnallisuus, kun scrollataan sivun loppuun, on itse tehty JavaScriptilla (jQuery kirjasto).

Olin jo aloittanut sivuja perus CSS menetelmin ennen kuin älysin tosissaan mitä **SASS** ja preprosessorit ovat. Huomasin nopeasti helppouden, vaikka en ihan kaikkiin ominaisuuksiin päässyt vielä käsiksi. CSS tiedosto itsessään oli onneksi melko saumaton muuttaa SASSiksi, mutta harjoitusta tuli riittämiin. SASSin valitsin LESSin yli, koska se kirjoitusmuoto vaikutti erittäin yksinkertaiselta ja SASS tulee varmasti olemaan myös tulevaisuudessa erittäin tärkeä ja käytetty työkalu. Bootstrapista käytin versiota 3.3.7 (CSS paketti).

`Minimoimaton css saatavilla:` https://www.simplymgr.com/css/minimoimaton.css

Sisältöä sivulla ei vielä paljoakaan ole, mutta kokonaisuus toimii siitä huolimatta tarpeeksi. Olen melko itsekriittinen, joten on ollut vaikea valita kaikesta mitä olen työstänyt. Kaikki sivulla oleva materiaali on itse tehtyä tai manipuloitu käyttämällä erilaisia osia. Esports joukkueiden logoja en tietenkään omista tai ole tehny. Oman domainin halusin, jotta opin myös sen puolen ja saan aloitettua itseni brandaamista. **SSL** suojauksen sain kaverin ohjeilla melko mutkattomasti, kuitenkaan ei ehkä niin helposti kuin piti. Virtuaalikoneen kanssa työskentely on aina mielenkiintoinen elämys.

Kaiken kaikkiaan sivut valmistuivat nopeasti, kunhan Bootstrapin sai opiskeltua tarpeellisten osioiden kannalta läpi. Suurimmat tuntimäärät kuluivat jo edellämainittuihin media queryihin, sekä eri näyttökoiden yleiseen toimivuuteen. Navigointi oli myös työstössä kauan.


## Itsearvio
Olen tyytyväinen ensimmäiseen Bootstrap sivuuni, mutta mitään suurempia oivalluksia se ei sisällä. Tämä mielessä pitäen en voi arvioida työtä kovin haastavaksi. Sain toteutettua suurinpiirtein sellaisen sivun kuin olin suunnittellutkin. Tämä oli kiva nähdä. SASSsin sain kuitenkin myös toimimaan, joten mielestäni arvosana **3** kuvastaa osaamistani tässä vaiheessa melko hyvin.
