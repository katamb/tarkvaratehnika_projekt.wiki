## Teiste kasutajate infole ligipääs ja selle muutmine:
Kasutame Spring Security @PreAuthorize meetodit, kus anname andmetele ligipääsu vaid kasutajale endale ja andminile. Proovisime Postmanis teise kasutaja alt muuta esimese kasutaja postitust ja see andis 403 - Unauthorized errori.

## Failide üleslaadimine:
Praegu lubatakse üles laadida igat tüüpi faile - edaspidi tuleks piirata lubatud failitüüpe ja faile kontrollida. 
Kõik saavad ligi kõigi teiste poolt postitatud failidele - nii see mõeldud ongi.

## SQL-injection:
SQL'i päringutele ei liideta Stringe otsa, vaid kasutatakse JPA'd, seega SQL injection ei toimi. Proovisime küsida päringus saada ka teiste inimeste infot ja saime vastuseks 403 - Access Forbidden.

## Javascript-injection:
Pole ise spetsiaalset lahendust JavaScript injectioni vastu teinud, kuid proovides postitada näiteks '<script>alert("katki");</script>' postituse pealkirjana. See kuvati aga tekstina, mis tähendab, et ilmselt teeb selle töö Javascript injectioni vastu meie eest Vue ära.