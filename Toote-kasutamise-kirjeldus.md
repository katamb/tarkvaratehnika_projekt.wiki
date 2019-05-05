**# Back-end**

## Entity

Kuna veebilehe peamine eesmärk on and inimestele võimalust esitada küsimusi ja saada nendele vastuseid, siis kolm põhilist olendid ongi AppUser (kasutaja), Post (postitus) ja Reply (vastus). Igal olendil on olemas kindlad atribuutid, mis seovad kõik kolm kokku. AppUser'il on olemas primaar võti 'id', mis on unikaalne ja seob kasutaja objekti koos postituse ja vastuse läbi 'postedBy' atribuuti. Post ja Reply on seotud omavahel postituse 'id' ja vastuse 'post' atribuutiga ehk siis vastusel peab olema postitus määratud, millele ta kuulub. Lisaks postitusel on 'bestReplyId', mis on vastuse primaar võti 'id'.

## API päringud ja nendega tegustevad kontrollerid

Kokku on 20 päringut ja 4 kontrollerit, mille kaudu toimub andmete edastamine ja ka kontrollimine. Iga kontroller tegeleb kindla olendiga. Kontrollerid kutsuvad endas päringu järgi seda päringu täituvad funktsioone, mis omakorda kasutab 
andmete saamiseks repositoris olevaid funktsioone, kus sql lausete kaudu võetakse andmestikust kindlaid asju.
UserCotroller tegeleb ainult kasutaja andmetega seotud päringutega nagu sisse logimine või registreerimine ja salasõna taastamisega. 
Reply ja Post kontrollerite kaudu saab leida, muuta ja ka kustutada teatud postitust/vastust. Post kontrolleris saab kätte nii kõik postitused kui ka üksikuid, mida otsingu kaudu taheti saada. 
Lisaks on olemas FileStorageController, mis tegeleb ainult failide üles/alla laadimisega.

Antud joonistel saab näha, andmestiku kasutamise diagrammi.
![59157486_356002891698708_5413341750125133824_n](https://user-images.githubusercontent.com/47386600/57191357-3da5d380-6f2d-11e9-9815-eecb945f8a86.png)

![59679707_1241715015988539_713420039532838912_n](https://user-images.githubusercontent.com/47386600/57191364-4b5b5900-6f2d-11e9-8219-990329d91c7c.png)

**# Front-end**

Meie veebilehe saab kasutada ilma sisselogimiseta, kuid aga koos mõnede piirangutega. Näiteks uudistaja saab vaadata postitusi/vastsuseid ja otsida ka mõnda kidlat ka, kuid aga ta ei saa ilma sisse logimist teha enda probleemi jaoks postituse või kirjutada oma poolt vastuse.
Kui inimesel pole oma profiili, siis saab ta ennast registreerida ja selle järgi ka edaspidi lehte kasutada. Juhul, kui kasutaja unustab oma salasõna, on võimalik ka seda taastada. Kui profiil on juba olemas, siis saab enda poolt teha postitusi/vastuseid ja ka kustutada omalt poolt tehtud asju. Enda töid võib kasutaja leida 'My Activities' all. Kui kasutaja poolt tegevus õnnestus või ebaõnnestus, siis tuleb Vue.swal pop uppina teade.
Kasutaja saab ka otsida postitusi, kui teab kas sõna või numbrit, mis võiks tema otsitava postitusele viita. On võimalik ka sorteerimine, mille järgi saaksnäiteks kõige uuema postituse kätte.


<img width="944" alt="koduleht" src="https://user-images.githubusercontent.com/47386600/57191387-a1300100-6f2d-11e9-83de-bbdf00b9065f.PNG">

Antud pildil on meie veebilehe disain.





