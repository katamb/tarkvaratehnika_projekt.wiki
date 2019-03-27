Funktsionaalsed nõuded:
* Üles lubatakse laadida vaid teatud failitüüpe - Lae üles .txt laiendiga faili ja kõik peaks toimima kenasti. Lae üles .exe laiendiga faili ja tagastatakse BadRequestException.
* Kui faili üles laadimine ebaõnnestub, siis postitust andmebaasi ei salvestata. - Täida vorm korrektselt ja lisa lubamata laiendiga fail. Postitust ega faili ei tohi andmebaasis ega failide kataloogis eksisteerida.
* Oma postitusi/vastuseid saab muuta/kustutada, teiste kasutajate omasid mitte. - Saada sisselogituna Postman'i kaudu request kellegi teise postituse/vastuse modifitseerimiseks. Peaks tagastatama 401 Unauthorized.
* Otsing tagastab tõstutundetult kõik postitused, mille pealkirjas või kirjelduses esineb otsitud fraasi. - Sisesta erinevaid postitusi, milles on ebatavaline alamsõne (kord alguses, kord keskel, kord lõpus). Otsing peaks kõik sellised postitused üles leidma.
* Kui keegi püüab üles laadida andmeid, mida front-end üles laadida ei luba (näiteks tühja sõne postituse pealkirjana), siis neid andmeid ei salvesata, ehk ka back-end valideerib andmeid. - Laadides üles Postmani kaudu lubamatuid andmeid, tagastatakse error.
* Failide suurus on piiratud 20MB peale, et keegi back-endi suurte failidega üle koormata ei saaks. - Proovi üles laadida faili, mille suurus on üle 20MB, see ei tohiks õnnestuda.

Mittefunktsionaalsed nõuded:
* Front-end ja back-end on eraldiseisvad, s.t. et back-end on realiseeritud API'na.
* Faile hoitakse andmebaasist eraldi, failide jaoks on eraldi kaitstud kaust.
* Front-end disain peab olema kasutatav ka mobiilis.
* Kõik salasõnad peavad olema salvestatud räsitud+soolatud kujul.
* Rakendus peab olema tõlgitav teistesse keeltesse, see tähendab, et character encoding on seatud 'UTF-8' ja kirjelduste muutumisel lühemaks või pikemaks peab rakendus olema kasutatav.