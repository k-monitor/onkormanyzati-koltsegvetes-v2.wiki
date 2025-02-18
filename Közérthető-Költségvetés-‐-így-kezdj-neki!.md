# Hogyan készül a Közérthető Költségvetés?

A Közérthető Költségvetés oldal az önkormányzatok (és lelkes helyi aktivisták) által saját maguk számára is elkészíthető, ugyanakkor a K-Monitornál szívesen nyújtunk segítséget is kérdések, elakadások esetén.

Kapcsolat: [info@k-monitor.hu](mailto:info@k-monitor.hu)

Mintaváros: [kozertheto.k-monitor.hu](https://kozertheto.k-monitor.hu)


## Kapcsolódó információk:

* [Kiadvány a Közérthető Költségvetésről (2021, pdf)](https://drive.google.com/file/d/1cCbrVPv2MqcnR7NOjtTgVA2JwHaBlPir/view?pli=1)
* [Költségvetési ABC (2019, pdf)](https://drive.google.com/file/d/1O1Foap3116uWUj7ZjqAfhi-2UaAUnGCw/view?usp=sharing) - kiadvány az önkormányzati költségvetések működéséről
* Mintaváros költségvetési fájlja: [budget-mintaváros.xlsx](https://docs.google.com/spreadsheets/d/1xhQZehZF5GWwyFmjHLfYW6nlkOw0UazD/edit?usp=sharing&ouid=105812587562925070602&rtpof=true&sd=true)
* Mintaváros konfigurációs fájlja: [config.xlsx](https://docs.google.com/spreadsheets/d/1v8EaUoqa-CvTQ_85UvdQKP6JHg1PquWK/edit?usp=sharing&ouid=105812587562925070602&rtpof=true&sd=true)
* [KöKö budget.xlsx kiadás kódoló](https://docs.google.com/spreadsheets/d/1fDiSH7U10SIncqcogxGHJuc8YPOBwTBwKPFlB9Gn7ow/edit?usp=sharing)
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

## budget.xlsx - Milyen formátumban kerül bele a költségvetés?

A költségvetési táblázatokból egyetlen excel fájlt (budget.xlsx) kell összeállítani (ami hasonlít arra is, amelyet a kincstár felé jelent az önkormányzat). A fájl adatait az admin környezetben feltöltve tudjuk az oldalhoz kapcsolni.

A fájlnak követnie kell a megadott formátumot ahhoz, hogy a program értelmezni tudja. Egy nagyon alapszintű minta [itt](https://docs.google.com/spreadsheets/d/1xhQZehZF5GWwyFmjHLfYW6nlkOw0UazD/edit?usp=sharing&ouid=105812587562925070602&rtpof=true&sd=true) elérhető, egy valós önkormányzat (Terézváros) által alaposan kidolgozott fájl pedig [itt](https://docs.google.com/spreadsheets/d/1g8yCGx6UnDYQyuMMShJNVVB9eZQedmxC/edit?usp=drive_link&ouid=105812587562925070602&rtpof=true&sd=true).

A budget.xlsx felépítése:
* Az excel fájl füleit és az A1-es cellákat évszám plusz bevétel/kiadás (pl. 2024 BEVÉTEL) formában kell elnevezni.
* A # (1.) oszlopnak egy legalább kétjegyű számot kell tartalmaznia ahhoz, hogy a program az adott sort adatsornak vegye és feldolgozza, noha e cella értéke nem lesz másra használva
* A Megnevezés (2.) oszlop tartalmazza a költségvetési tétel megnevezését és a tétel pozícióját (azonosítóját) a közgazdasági nézetben.
  * Az azonosító formátuma: bevétel esetén (B123) vagy kiadás esetén (K123). Ezek az azonosítók egymással hierarchiában vannak: egy Bx azonosító gyermekei a Bx prefixű, eggyel több számjegyű azonosítók, ÉS a Bx azonosítójú, "ebből:" kezdetű kategóriák. Előfordul, hogy a szintek között nem egy, hanem két számjegy különbség van.
  * Engedélyezett az FH és FT prefix is, amelyek 1 számjegyes szintje a Mérleg ábrán fog megjelenni, középen, zöld színnel.
* Az Összesen (3. oszlop) az adott közgazdasági kategóriához tartozó összeget tartalmazza.
* Funkcionális nézet (csak kiadások esetében) a 2. sorban a 4. (D) oszloptól kezdve jelennek meg a funkcionális kategóriák <AZONOSÍTÓSZÁM> <ELNEVEZÉS> formában. Az elnevezés lényegtelen. A programnak csak az azonosítószám kell, amit szóközzel kell elválasztani a többi adattól, pl.: "042120 Mezőgazdasági támogatások".
A kiadások (és bevételek) Megnevezés oszlopának kódolásához készítettünk egy segéd táblázatot, amely előre beképletezve képes a budget.xlsx számára megfelelő formátumba kódolni az egyes tételeket. Ez itt érhető el: [KöKö budget.xlsx kiadás kódoló](https://docs.google.com/spreadsheets/d/1fDiSH7U10SIncqcogxGHJuc8YPOBwTBwKPFlB9Gn7ow/edit?usp=sharing)

## config.xlsx - Hogyan szabható testre a honlap környezete?

A budget.xlsx-hez hasonlóan az oldal környezetét is egy excel fájlból tudjuk meghatározni, ez a config.xlsx.Ez a rendszer számára segít értelmezni a költségvetést és meghatározza az oldal további vizuális és szöveges elemeit.


