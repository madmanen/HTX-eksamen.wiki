Logbog 24/02/2026 - projekt start

Emnet for dette projekt er "at leje", hvor vi selv må velge hvad vi vil lave af program deraf.
Vi har valgt at arbejde mest af alt med software, og dermed undgå arduino og den hardware fokus det medfølger.

Spørgsmålet er så hvad vi vil lave, om det skal være et videospil af en art eller måske et stykke støtte software 
til et alderede eksisterende spil.
En ide kunne være et browser-baseret spil i form af en brower extension der bruger hjemmesider som et grundlag for minigames.
Wikipidea 20 questions hvor en algorithm finder en wikipidea side og spilleren skal så spørge om hints indtil de kan finde siden.


03/03/2026 - udarbejdning af funktions design

I dag skal vi arbejde på at fremstillet et flowdiagram til de forskellige funktioner som vores chrome extension skal have.
Vores funktioner er:
Identificering af overskrift tekst elementer i html filer 
Relaterer overskriften til billedet dertil 
Scramble tekst 
Erstatning af tekst i browser clienten  
Indtag tekst input fra spilleren som svar 
Giver hints ved forkert svar 

07/04/2026 - programmering af background service worker
I dag skal jeg arbejde med at lære og designe en background service worker der skal finde sidens url
Jeg startede med at forsøge at udføre denne opgave i content scriptet, men opdagede store problemer, som jeg tror er skyld i at content scriptet ikke har de samme tilladelser og aktiverings betingelser som en background service worker.
Jeg fik lavet et fundament for en background service worker via hjælp af ai, som jeg skal omprogrammerer og teste igennem næste gang

28/04/2026
I dag skal jeg færdiggøre vores background service worker, som vi skal bruge til at finde url'en af siden, så de rigtige title conditions kan bliver fundet, hvis jeg har tid vil jeg også arbejde med at få startet på vores title scramble function og måske for kigget på hvordan vi erstattede tekst på en hjemmeside i vores sidste projekt.
Jeg fik færdiggjordt background service workeren, og brugte noget tid til at finpusse content.js scriptet, så næste gang skal vi i gang med en helt masse bugfixing

02/05/2026 
I dag skal vi i gang med at bugfixe hele systemet.
Jeg kom et stykke men opdagede store problemer med span nodes og datatransport mellem de forskellige scripts, jeg tviler på om vi kan nå det

05/05/2026
Jeg skal starte på min synopse i dag mens Laurids arbejder på at fikse data transport mellem popup.js og content.js
Vi bliver ikke færdige, men har fået ekstra tid, så hvis vi arbejder hårdt kan vi nok godt nå det til på torsdag.



