## Teiste kasutajate infole ligipääs ja selle muutmine:
Kasutame Spring Security @PreAuthorize meetodit, kus anname andmetele ligipääsu vaid kasutajale endale ja andminile. Proovisime Postmanis teise kasutaja alt muuta esimese kasutaja postitust ja see andis 403 - Unauthorized errori.

## Failide üleslaadimine:
Praegu lubatakse üles laadida igat tüüpi faile - piirata failide võimalike failitüüpe.

## SQL-injection:
SQL'i päringutele ei liideta Stringe otsa, vaid kasutatakse JPA'd, seega SQL injection ei toimi. Proovisime küsida päringus saada ka teiste inimeste infot ja saime vastuseks 403 - Access Forbidden.