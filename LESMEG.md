# Artsoversikt (public)

Nettapp som viser hvor mange fuglearter en observatør har registrert i Artsobservasjoner: per år eller alle år, totalt eller innen fylke, kommune og lokalitet.

## Slik virker den
- Ingen server, konto eller nøkkel. `index.html` henter rett fra GBIFs åpne API (`api.gbif.org`), datasett `b124e1e0-4755-430f-9eab-894f25a9b59c`, klasse Aves.
- Brukeren skriver navnet sitt nøyaktig som i Artsobservasjoner. Navn og funn lagres bare i nettleseren (IndexedDB).
- Ved oppstart sjekkes det for nye funn hvis det er over en time siden sist. Bare år med endret antall hentes på nytt.

## Legge den ut
Legg alle filene i samme mappe på en nettside med https, for eksempel GitHub Pages. Ingen byggesteg.
- iPhone: åpne siden i Safari, trykk Del, så «Legg til på Hjem-skjerm».
- Android: åpne siden i Chrome, trykk menyen, så «Installer app» eller «Legg til på startskjermen».

Ved ny versjon: øk tallet i `V` øverst i `sw.js`.

## Begrensninger
- GBIF ligger etter Artsobservasjoner, ofte en uke eller mer.
- Personer med samme navn kan ikke skilles.
- Første henting er på omtrent 5 MB per 1000 funn.

## Lisens på data
Artsobservasjoner via GBIF, CC BY 4.0. Kilden må fortsatt stå i appen.
