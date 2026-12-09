# PIVEČKO – kompas za najbližším pivom

Jednoduchá mobilná PWA: jedna obrazovka, jeden kompas, jeden najbližší cieľ. Bez katalógu a bez zoznamu barov.

## Spustenie a nasadenie
1. Nahraj celý obsah priečinka na statický HTTPS hosting (napr. Cloudflare Pages).
2. Otvor HTTPS adresu v Safari na iPhone.
3. Povoľ polohu.
4. Ťukni na **POVOLIŤ KOMPAS** a potvrď prístup k orientácii.
5. Safari → Zdieľať → Pridať na plochu.

## Čo aplikácia robí
- Sleduje polohu zariadenia cez GPS.
- Vyhľadáva najbližší podnik označený v OpenStreetMap ako pub, bar, biergarten alebo brewery.
- Vypočíta priamu vzdialenosť a orientačný čas chôdze.
- Kompas ukazuje smer k vybranému cieľu.
- Navigácia sa otvára v Apple Maps.

## Dôležité obmedzenia
- Vyžaduje internet a HTTPS.
- Verejné Overpass servery môžu byť dočasne preťažené.
- OSM značky nezaručujú, že podnik práve čapuje pivo alebo je otvorený.
- Šípka ukazuje priamy smer, nie presnú pešiu trasu.
- Otestuj kompas na fyzickom iPhone; simulátor nemá magnetický senzor.
- Poloha sa odošle službe OpenStreetMap Overpass pri vyhľadávaní okolia. Aplikácia nemá vlastný analytický server.

## Zdroj mapových údajov
© OpenStreetMap contributors – https://www.openstreetmap.org/copyright
