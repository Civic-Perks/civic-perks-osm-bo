# Bolivia — OpenStreetMap places and cities

The named places and the cities of **Bolivia** (BO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 60,302 places in 6 part(s) of this repository
- 25,705 cities, towns, villages and hamlets in 3 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **50 cities**, **70 towns** and 25,585 smaller settlements, 25,705 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Achocalla | city | -16.5681 | -68.1710 |
| Ascensión de Guarayos | city | -15.8966 | -63.1877 |
| Bermejo | city | -22.7327 | -64.3428 |
| Camiri | city | -20.0391 | -63.5204 |
| Caranavi | city | -15.8340 | -67.5659 |
| Challapata | city | -18.9022 | -66.7750 |
| Cliza | city | -17.5918 | -65.9342 |
| Cobija | city | -11.0185 | -68.7538 |
| Cochabamba | city | -17.3936 | -66.1569 |
| Colcapirhua | city | -17.3885 | -66.2408 |
| Cotoca | city | -17.7545 | -62.9962 |
| El Alto | city | -16.5048 | -68.1624 |
| Guayaramerín | city | -10.8189 | -65.3551 |
| Huanuni | city | -18.2858 | -66.8347 |
| La Guardia | city | -17.8919 | -63.3311 |
| La Paz | city | -16.4956 | -68.1336 |
| Llallagua | city | -18.4227 | -66.5852 |
| Mineros | city | -17.1176 | -63.2333 |
| Oruro | city | -17.9698 | -67.1148 |
| Pailón | city | -17.6597 | -62.7197 |
| Patacamaya | city | -17.2327 | -67.9202 |
| Porongo | city | -17.8529 | -63.3083 |
| Portachuelo | city | -17.3546 | -63.3946 |
| Potosí | city | -19.5893 | -65.7535 |
| Puerto Quijarro | city | -19.0044 | -57.7157 |
| Puerto Suárez | city | -18.9632 | -57.7975 |
| Punata | city | -17.5452 | -65.8364 |
| Quillacollo | city | -17.3977 | -66.2815 |
| Riberalta | city | -10.9973 | -66.0751 |
| Roboré | city | -18.3306 | -59.7562 |
| Sacaba | city | -17.4038 | -66.0403 |
| San Borja | city | -14.8582 | -66.7475 |
| San Ignacio de Velasco | city | -16.3739 | -60.9599 |
| San Julián | city | -16.9105 | -62.6154 |
| Santa Ana del Yacuma | city | -13.7455 | -65.4279 |
| Santa Cruz de la Sierra | city | -17.7834 | -63.1821 |
| Sipe Sipe | city | -17.4535 | -66.3575 |
| Sucre | city | -19.0477 | -65.2594 |
| Tarija | city | -21.5339 | -64.7344 |
| Tiquipaya | city | -17.3382 | -66.2189 |
| Trinidad | city | -14.8349 | -64.9045 |
| Tupiza | city | -21.4438 | -65.7208 |
| Uyuni | city | -20.4628 | -66.8239 |
| Viacha | city | -16.6533 | -68.3015 |
| Villa Montes | city | -21.2589 | -63.4723 |
| Villazón | city | -22.0907 | -65.5957 |
| Vinto | city | -17.3968 | -66.3136 |
| Warnes | city | -17.5101 | -63.1647 |
| Yacuiba | city | -22.0137 | -63.6781 |
| Yapacaní | city | -17.4023 | -63.8812 |
| Achacachi | town | -16.0454 | -68.6850 |
| Achacachi | town | -16.0439 | -68.6850 |
| Aiquile | town | -18.2002 | -65.1806 |
| Apolo | town | -14.7154 | -68.4177 |
| Arroyo Concepción | town | -19.0229 | -57.7096 |
| Assis Brasil | town | -10.9409 | -69.5672 |
| Betanzos | town | -19.5533 | -65.4537 |
| Camargo | town | -20.6413 | -65.2088 |
| Capinota | town | -17.7146 | -66.2628 |
| Capinota | town | -17.7116 | -66.2638 |

The other 60 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
