# Back-end

## Andmed

Kuna veebilehe peamine eesmärk on and inimestele võimalust esitada küsimusi ja saada nendele vastuseid, siis kolm põhilist olendit on AppUser (kasutaja), Post (postitus) ja Reply (vastus). Iga kasutaja on seotud nulli või rohkema postituse ja vastusega ja iga postitus on seotud nulli või rohkema vastusega. Iga postituse juures on võimalik määrata üks temaga seotud vastus parimaks vastuseks. Failid salvestatakse eraldi kausta 'uploads', mis on avalik, ja faili allalaadimiseks vajalik link salvestatakse andmebaasi kas postituse või vastuse juurde.

Andebaas:

![59157486_356002891698708_5413341750125133824_n](https://user-images.githubusercontent.com/47386600/57191357-3da5d380-6f2d-11e9-9815-eecb945f8a86.png)

## API struktuur

Kasutuses on 20 endpoint'i ja 4 kontrollerit. Iga kontroller kasutab vastavat service'it, kontroller ise vastutab esmase andmete valideerimise ja vajaliku info saamisele päringust. Äriloogika eest vastutavad service'id, mille meetodeid kutsub välja kontroller. Äriloogika osad, mida potentsiaalselt on vaja kasutada mitmel service'il, on tõstetud eraldi, praegusel juhul on selline ainult EmailService.

API struktuur:

![59679707_1241715015988539_713420039532838912_n](https://user-images.githubusercontent.com/47386600/57191364-4b5b5900-6f2d-11e9-8219-990329d91c7c.png)

# Front-end

Veebilehte on võimalik kasutada ilma sisselogimiseta, kuid mõnede piirangutega. Näiteks uudistaja saab vaadata postitusi/vastuseid ja otsida mõnda kindlat postitust ka, aga ta ei saa sisse logimata teha ise postitusi või kirjutada vastuseid.
Kasutaja loomiseks on vaja täita vaid üks vorm ja anda unikaalne kasutajanimi ja email. Juhul, kui kasutaja unustab oma salasõna, on võimalik ka seda taastada, juhul kui registreerimisel antud email on õige. Kui profiil on juba olemas, siis saab enda poolt tehtud postitusi/vastuseid ka kustutada ja muuta. 

Toote esileht:

<img width="944" alt="koduleht" src="https://user-images.githubusercontent.com/47386600/57191387-a1300100-6f2d-11e9-83de-bbdf00b9065f.PNG">
