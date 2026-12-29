# Artsoversikt (public)

Nettapp som viser hvor mange fuglearter en observatør har registrert i Artsobservasjoner: per år eller alle år, totalt eller innen fylke, kommune og lokalitet.

## Slik virker den
- Ingen server, konto eller nøkkel. `index.html` henter rett fra GBIFs åpne API (`api.gbif.org`), datasett `b124e1e0-4755-430f-9eab-894f25a9b59c`, klasse Aves.
- Brukeren skriver navnet sitt nøyaktig som i Artsobservasjoner. Navn, sted og funn lagres på enheten (IndexedDB, med navn og sted også i localStorage). På iPhone og iPad ligger navn og sted i tillegg i en informasjonskapsel, slik at de følger med til Hjem-skjermen (iOS 17.2 eller nyere).
- GBIF har ingen ID for observatører. Brukeren ser derfor hvor navnet har funn, og må oppgi sted hvis flere heter det samme. Da telles bare funn på de stedene.
- Ved oppstart sjekkes det for nye funn hvis det er over en time siden sist. Bare år med endret antall hentes på nytt.
- Norske navn og artsinndeling følger Artsdatabankens register Nortaxa (hentet 27.12.2026). Listen ligger som `NO` og `SYN` i `index.html` og oppdateres ikke av seg selv.

## Legge den ut
Legg alle filene i samme mappe på en nettside med https, for eksempel GitHub Pages. Ingen byggesteg.
- iPhone: åpne siden i Safari, trykk Del, så «Legg til på Hjem-skjerm».
- Android: åpne siden i Chrome, trykk menyen, så «Installer app» eller «Legg til på startskjermen».

Ved ny versjon: øk tallet i `V` øverst i `sw.js`.

## Begrensninger
- GBIF oppdateres omtrent ukentlig. De ferskeste funnene hentes derfor fra Artskarts åpne API. Artsdatabanken har varslet nytt API i 2027; hvis det gamle forsvinner, virker appen videre med GBIF alene, men de siste dagene vil mangle til koden er oppdatert.
- Personer med samme navn som registrerer på samme sted, kan ikke skilles.
- Første henting er på omtrent 5 MB per 1000 funn.

## Lisens på data
Artsobservasjoner via GBIF, CC BY 4.0. Kilden må fortsatt stå i appen.
