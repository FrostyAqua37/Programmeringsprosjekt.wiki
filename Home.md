Wiki for IS202 - Nøsted Prosjekt

**Tester for ServiceOrderController:**

- Edit_Post_UpdatesServiceOrderAndRedirects:
Hensikten med denne testen er å sjekke om redigeringsfunksjonen i applikasjonen fungerer som den skal, siden vi har hatt problemer med denne. Den skal oppdatere en serviceordre og omdirigere brukeren til index. Testen gir det forventete resultatet. 

**Tester for ChecklistController:**

- SaveNewChecklist_SavesDataAndRedirects:
Hensikten med denne testen er å sjekke om sjekklisten blir lagret på riktig måte og om bruker blir omdirigert til index, vi har problemer med at lagringen av sjekkliste ikke skjer på riktig måte. Testen gir det forventete resultatet. 

- CreateChecklist_ReturnsView:
Hensikten med denne testen er å sjekke om opprettelse av sjekklisten returnerer et view, vi har som sagt problemer angående sjekklisten så muligens dette gir svar. Testen gir det forventete resultatet. 

**Bruksanvisning**
1. Navigerer til "logg inn", ved bruk av navigasjonsbaren øverst.
2. Skriv inn email og passord. 
3. Alternativt, trykk på registrer en ny bruker.
4. Skriv deretter inn email og passord.
5. Trykk deretter registrer.
6. Trykk deretter logg inn.
7. Naviger til "lag serviceordre".  
8. Fyll ut serviceordre.
9. Trykk på ferdig.
10. Naviger til "serviceordre oversikt".
11. Trykk på detaljer på den serviceordren du opprettet.
12. Se om detaljene er riktige. 
13. Alternativt, trykk på rediger.
14. Skriv om på detaljene.
15. Trykk deretter på oppdater.
16. Alternativt, trykk på slett.
17. Slett en serviceordre ved å trykke slett.
18. Naviger til "sjekkliste". 
19. Trykk deretter på boksen øverst, og velg en ordre.
20. Fyll deretter ut sjekklisten.
21. Trykk deretter på lagre.
22. Trykk på logg ut øverst til høyre.
