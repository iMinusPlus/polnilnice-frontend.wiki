# Funkcionalnosti

Funkcionalnosti čelnega dela obsegajo prikazovanje in sortiranje pridobljenih podatkov zalednega dela.

## Način uporabe

Domača stran nam prikazuje zemljevid, kjer so prav tako prikazane lokacije polnilnic. Za zemljevid uporabljamo ponudnika [mapbox](https://www.mapbox.com/), s katerim lahko zelo enostavno dodamo posamezne "markerje" za lokacije polnilnic. Za lokacije polnilnic se kliče API z našega [zalednega dela](https://github.com/iMinusPlus/elektropolnilnice-backend). To je vidno na sliki spodaj.

![Domača stran](https://github.com/iMinusPlus/polnilnice-frontend/blob/master/Screenshot%202024-06-20%20211632.png)

Za prijavo in registracijo se prav tako uporabljajo storitve zalednega dela kjer se podatki tudi obdelajo. Obdelani podatki se nato pošljejo nazaj na čelni del (preko REST-a), ki čaka na odziv. Primer obdelave podatkov je prijava uporabnika, kjer se more preverit ujemanje gesla z uporabniškim imenom.

![prijava uporabnika](https://github.com/iMinusPlus/polnilnice-frontend/blob/master/Screenshot%202024-06-20%20211743.png)


