# Hogyan készül a Közérthető Költségvetés?

A Közérthető Költségvetés oldal az önkormányzatok (és lelkes helyi aktivisták) által saját maguk számára is elkészíthető, ugyanakkor a K-Monitornál szívesen nyújtunk segítséget is kérdések, elakadások esetén.

Kapcsolat: [info@k-monitor.hu](mailto:info@k-monitor.hu)

Mintaváros: [kozertheto.k-monitor.hu](https://kozertheto.k-monitor.hu)


## Kapcsolódó információk:

* [Kiadvány a Közérthető Költségvetésről (2021, pdf)](https://drive.google.com/file/d/1cCbrVPv2MqcnR7NOjtTgVA2JwHaBlPir/view?pli=1)
* [Költségvetési ABC (2019, pdf)](https://drive.google.com/file/d/1O1Foap3116uWUj7ZjqAfhi-2UaAUnGCw/view?usp=sharing) - kiadvány az önkormányzati költségvetések működéséről
* Mintaváros költségvetési fájlja: [budget-mintaváros.xlsx](https://docs.google.com/spreadsheets/d/1xhQZehZF5GWwyFmjHLfYW6nlkOw0UazD/edit?usp=sharing&ouid=105812587562925070602&rtpof=true&sd=true)
* Mintaváros konfigurációs fájlja: [config.xlsx](https://docs.google.com/spreadsheets/d/1v8EaUoqa-CvTQ_85UvdQKP6JHg1PquWK/edit?usp=sharing&ouid=105812587562925070602&rtpof=true&sd=true)
* [Közérthető Költségvetés forráskódja](https://github.com/k-monitor/onkormanyzati-koltsegvetes-v2)

## Lépések

**1. KöKö környezet létrehozása**

Ez történhet saját szerveren vagy a K-Monitor által biztosított tesztkörnyezetben. Az előbbihez szükséges információk [itt](https://github.com/k-monitor/onkormanyzati-koltsegvetes-v2/) találhatók, az utóbbihoz a K-Monitor munkatársa tud hozzáférést adni. Mindkét folyamat eredménye, hogy létrejön a KöKö oldal admin felülete.

**2. Config.xlsx és Budget.xlsx kitöltése**

A munka javát a konfigurációs és a költségvetési fájl kitöltése jelenti, ez a két file tartalmaz szinte minden információt, amely megjelenik az oldalon.

**3. Képek és az excel fájlok feltöltése**

Az elkészült excel fájlok feltöltése és az oldalon megjelenő képek feltöltése az admin oldalon keresztül történik. A logók az oldalon megjelenő egyedi vizuális elemek, a Milestone képek a fejlesztési kártyákhoz kapcsolódó képek. Ezek formátuma és további beállításai elérhetők az admin oldalon.

**4. Generálás**

Az oldal létrehozását a Generálás oldalon lehet kezdeményezni. Ez a megadott beállítások mentén elkészíti az oldalt, ami egyrészt publikálódik, másrészt (tesztkörnyezet használata esetén) exportálható és saját szerverre másolható.

## Milyen informatikai kapacitásokra van szükség egy KöKö elkészítéséhez?
A Közérthető Költségvetés egy önálló weboldal, ami egy publikus és egy admin felületből áll. Ezek tárolására (hoszting) két megoldás lehetséges:
1. **Saját hosztolás**: Ezáltal a teljes infrastruktúra (admin és publikus felület) saját szerverre való telepítése történik meg. Az oldal forráskódja és a telepítéshez szükséges információk [itt](https://github.com/k-monitor/onkormanyzati-koltsegvetes-v2/) érhetők el. 
2. **K-Monitor tesztkörnyezet**: Amennyiben az informatikai háttér nem áll készen a teljes rendszer telepítésére, tudunk nyújtani hozzáférést egy tesztkörnyezethez, ami lehetőséget ad a költségvetési adatokkal és az oldal beállításaival való kísérletezésre. A tesztadmin felületről generálható KöKö honlap is, amit saját szerverre másolva a teljes rendszer telepítése nélkül publikálható.