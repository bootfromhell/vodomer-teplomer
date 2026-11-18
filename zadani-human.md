# Zadání: Vodomer-teplomer 
 ## obecne
 Tento projekt obsahuje skrizeni vice projektu. Jak Vodomer, tak teplomer.
 Deska PCB bude delana na miru, tedy bude se vytvaret. Hlavni cast desky bude procesor ktery ma wifi. 
 Doporucene jsou procesory jako ESP32, nebo rpi pico W, pripadne jiny procesor s wifi.  
 
 Deska ma umet merit prutok vody pomoci vodomeru, dle fotek a PN ve slozce doc. Mereni teploty se bude provadet dotykove na trubce teple vody, kde je odhalena nezaizolovana cast.



## Chování 
- 

## pozadavky
---- Mandatory ----
* wifi modul
* pripojeni ds18B20 - one wire
* ridici procesor typu stm32 c0 / G0 / L0
* meric indukce - civka pro sledovani vodomeru
* USB pripojeni.
* mereni napeti baterie 

------wish list-------
* zigbee / bluetooth
* pripojeni NTC termistoru
* 1x rizeni zavirani / otevirani ventilu (napajeno ze site)
* 2x vstup digitalni - endstop
* reset tlacitko
* Open / close tlacitka (prikaz pro elektronicke zavreni a otevreni)
* LED indikace pro manualni ovladani
* LED - alive detection

## Architektura 

### ESP32
 je zde jako komunikujici clanek, tedy vysila pres wifi data, nebo programuje STM32 cip. Jinak drtivou vetsinu doby spi.
Pri pripojeni USB kabelu se ESP probudi a je jako most mezi stm32 a pocitacem.
ESP32 diky sve velke pameti se muze pouzit i pro ukladani namerenych dat. Tedy muze byt probuzen a pozadan o ulozeni dat, bez pritomnosti radia. Tedy nizsi spotreba.


### STM32
 je zde low power verze, aby se uplatnil pri low power rezimu. Ma za ukol merit teploty pomoci one wire teplomeru DS18B20, Merit otaceni kolecka (indukce) pomoci LDC1612. 
 optional funkce je: Sledovat stav proudici vody, a v pripade potreby, kdy tece vice vody nez je mozne, tak pohnout servo motorem. 




