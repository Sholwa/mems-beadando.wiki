# Felhasználói dokumentáció, használati utasítás az MP3 lejátszóhoz

Az áramellátásához szükséges adapter csatlakoztatása után bekapcsol az eszköz.
Az eszközhöz csatlakoztatható perifétriák: billentyűzet, egér, monitor, fejhallgató stb.
A zenelejátszó program automatikusan elindul, nekünk már csak a kívánt zenéket szükségeltetik feltölteni. Ehhez szükség lesz a fent említett perifériákra.

A további használathoz csak a táp ellátás és a hangszóró, fejhallgató szükséges.

### Követelmények
A programnak  működéséhez léteznie kell a programfájl mappájában a music illetve a log könyvtárnak.

## Zenék feltöltése
A kívánt .mp3 fájlformátumú zenéket a /home/pi/Documents/rPI_music_box/music mappába kell másolni. A Zenéket USB porton keresztül célszerű feltölteni, de mivel az eszköz képes WIFI kapcsolattal csatlakozni az internetre, ezért a hivatalos forrásból letöltött zenék is bemásolhatóak a fentebb említett mappába.

### Kezelés
A zene fájlok felmásolása után a Raspberry PI újraindításával a program már betölti a zenéket. A kijelző megjelenő smile jelzi amikor használatra kész. Joystick megnyomásával elindíthatjuk és szüneteltethetjük a zenét. A zene váltásához a Joystick jobbra illetve balra történő döntése szolgál. A hangerőt a Joystick fel és le funkciója szabályozza.
Ha megrázza az eszközt, akkor a program random össze keveri az alapból abc sorrendbe rendezett lejátszási lista tartalmát és az így kapott playlist első számát játsza. Tovább léptetésnél már az új lejátszási listával dolgozik.
Ha a lejátszási listát újra abc sorrendben szeretnénk hallgatni, újra kell indítani az eszközt.
Minden egyes funkció használatakor a LED kijelző jelzi az állapotot.

### Loggolás
A program rögzíti az eseményeket a log könyvtárba egy program futtatásonként külön időbélyegzett fájlba.
