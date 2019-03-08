Vi har en byggeserver!

## Hva er en bygge-server?
En bygge-server en en server som bygger koden vår etter ønske, men kan også utføre alleslags andre jobber som;
* Batch script
* Kjøre tester
* Analysere kode

Den kan utføre ønsket rutine bassert på manuel start, tidsinterval, og som i vårt tilfelle; samarbeide med en VCS (her Github) og starte når det forekommer endringer i kodebasen.

## Hvorfor gjør vi dette?
Vi ønsker å alltid ha fungerende kode i produksjon, desverre glipper problemer noen hanger igjenom ved manuell kontroll. Noe som kan føre til plagsomme problemer og at vi oppdager feilen sent.

Vi kan da heller la en maskin analysere arbeidet vi har gjort, kontrollere at alle tester passerer og at koden kompilerer. I tillegg lar bygge-serveren vår oss gjøre flere ting som å gjøre analysere koden etter typiske feil og forbedringspotensialer.

Bygge-serveren kan også integreres i pull-request regimet og advare dersom det vil oppstå problemer etter merge.

## Hva bruker vi nå?
Bygge-serveren kjører Jenkins og er integrert med GitHub. Den vil laste ned kildekoden og kjøre "pipeline"en hver gang det oppstår en endring i master branchen. Den vil også laste ned kildekode og merge inn master på alle pull requests.

Her kan du finne flere detaljer om selve pipeline prosessen vår. [Pipeline](https://github.com/inf112-v19/YellowBots/wiki/JenkinsPipeline)

I tillegg lar eksterne verktøy som [Shields.io](http://shields.io) oss lage såkalte "badges" ([![Build Status](https://img.shields.io/jenkins/s/http/build.raknoel.no/job/RoboRally.svg?style=flat-square&logo=buffer)](http://build.raknoel.no/job/RoboRally/)[![Tests](https://img.shields.io/jenkins/t/http/build.raknoel.no/job/RoboRally.svg?style=flat-square&logo=jekyll)](http://build.raknoel.no/job/RoboRally/lastCompletedBuild/testReport/)) opp mot vårt eget Jenkins-API. Dette gir oss mulighet til å vise viktig informasjon om den nåværende, alltid oppdaterte statusen til vår master/produksjon.

## Pris på tjenesten
Tjenesten er et open-source produkt som må kjøre på en dedikert server. Det kjører per nå på en RaspberryPi 3B+, uten andre tjenester.