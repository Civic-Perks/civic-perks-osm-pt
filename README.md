# Portugal — OpenStreetMap places and cities

The named places and the cities of **Portugal** (PT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 654,300 places in 52 part(s) of this repository
- 40,939 cities, towns, villages and hamlets in 4 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **159 cities**, **606 towns** and 40,174 smaller settlements, 40,939 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Abrantes | city | 39.4630 | -8.1975 |
| Agualva-Cacém | city | 38.7703 | -9.3007 |
| Albergaria-a-Velha | city | 40.6907 | -8.4792 |
| Albufeira | city | 37.0882 | -8.2526 |
| Alcobaça | city | 39.5519 | -8.9763 |
| Alcácer do Sal | city | 38.3730 | -8.5123 |
| Alfena | city | 41.2376 | -8.5277 |
| Almada | city | 38.6831 | -9.1576 |
| Almancil | city | 37.0871 | -8.0298 |
| Almeirim | city | 39.2092 | -8.6291 |
| Alverca do Ribatejo | city | 38.8935 | -9.0396 |
| Amadora | city | 38.7590 | -9.2365 |
| Amarante | city | 41.2699 | -8.0805 |
| Amora | city | 38.6297 | -9.1160 |
| Anadia | city | 40.4427 | -8.4360 |
| Angra do Heroísmo | city | 38.6593 | -27.2196 |
| Aveiro | city | 40.6405 | -8.6538 |
| Barcelos | city | 41.5314 | -8.6192 |
| Barreiro | city | 38.6642 | -9.0765 |
| Beja | city | 38.0155 | -7.8650 |
| Borba | city | 38.8058 | -7.4542 |
| Braga | city | 41.5511 | -8.4280 |
| Bragança | city | 41.8071 | -6.7590 |
| Caldas da Rainha | city | 39.4072 | -9.1346 |
| Caniço | city | 32.6524 | -16.8410 |
| Cantanhede | city | 40.3462 | -8.5940 |
| Cartaxo | city | 39.1619 | -8.7863 |
| Castelo Branco | city | 39.8266 | -7.4919 |
| Chaves | city | 41.7399 | -7.4715 |
| Coimbra | city | 40.2112 | -8.4291 |
| Costa da Caparica | city | 38.6445 | -9.2336 |
| Covilhã | city | 40.2804 | -7.5042 |
| Câmara de Lobos | city | 32.6486 | -16.9752 |
| Elvas | city | 38.8806 | -7.1637 |
| Entroncamento | city | 39.4652 | -8.4682 |
| Ermesinde | city | 41.2171 | -8.5516 |
| Esmoriz | city | 40.9603 | -8.6228 |
| Espinho | city | 41.0084 | -8.6394 |
| Esposende | city | 41.5315 | -8.7792 |
| Estarreja | city | 40.7523 | -8.5703 |
| Estremoz | city | 38.8433 | -7.5869 |
| Fafe | city | 41.4514 | -8.1708 |
| Faro | city | 37.0163 | -7.9352 |
| Felgueiras | city | 41.3649 | -8.1989 |
| Figueira da Foz | city | 40.1486 | -8.8557 |
| Fiães | city | 40.9946 | -8.5247 |
| Freamunde | city | 41.2886 | -8.3402 |
| Funchal | city | 32.6497 | -16.9087 |
| Fundão | city | 40.1408 | -7.5018 |
| Fátima | city | 39.6255 | -8.6659 |
| Gafanha da Nazaré | city | 40.6376 | -8.7137 |
| Gandra | city | 41.1963 | -8.4360 |
| Gondomar | city | 41.1398 | -8.5326 |
| Gouveia | city | 40.4940 | -7.5918 |
| Guarda | city | 40.5378 | -7.2663 |
| Guimarães | city | 41.4418 | -8.2956 |
| Horta | city | 38.5368 | -28.6301 |
| Lagoa | city | 37.1363 | -8.4541 |
| Lagoa | city | 37.7470 | -25.5784 |
| Lagos | city | 37.1028 | -8.6729 |

The other 705 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
