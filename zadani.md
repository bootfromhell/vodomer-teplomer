# Zadání: Vodomer-teplomer

Měření teploty teplé vody (DS18B20, 2 čidla) a průtoku přes vodoměr (indukční
čtení), nízkoenergeticky z baterie, data na ThingSpeak. Projekt má tři větve
HW, **hlavní je FW 2.7.1 na desce ESP-WROOM-02** (rozhodnutí 2026-11-16).
Požadavky uživatele vlastními slovy: `zadani-human.md` (tento soubor je jejich
závazný, rozepsaný tvar; při rozporu se ptát, ne hádat).

## Přehled zařízení

| zařízení | FW | kanál ThingSpeak | role |
|---|---|---|---|
| **ESP-WROOM-02 v2** (FDM-MK4-WiFi rev 06, ESP8266, 2× DS18B20) | **2.7.1**, v provozu od 2026-11-02 | **3529108** | **hlavní** — referenční chování pro vše další |
| M5Stack Basic (ESP32, ESP-IDF 6.1) | 0.6.x (`main/`) | „deska 2“, klíče `vodomer-teplomer-2.env` (3551603) | jen vývoj a testy, **bez budoucnosti** |
| finální deska (ESP32-C6 + STM32 + LDC1612), `PCB-vodomer-reader/` | zatím žádný | 3529108 (viz „Kanál a pole“) | cíl projektu: teploměr 2.7.1 + vodoměr |

Projekt FW 2.7.1: `c:\workspace\mine\programovani\ESP-WROOM-02\ESP-WROOM-02_temp_meas_v2\`
(`README.md` = platná specifikace chování a polí; jeho `zadani.md` je stará
v1, 2 min a jedno čidlo — neřídit se jím). Nástěnka pro 2.7.1 je v tomto repu:
`docs/treti/index.html` → https://barkingbunny.github.io/vodomer-teplomer/treti/.

## Hlavní FW 2.7.1 — referenční chování

Shrnutí toho, co má finální deska převzít. Podrobnosti, konstanty a stav
ověření jsou v README v2 (oddíly „Co je jinak než v v1“, „Pole ThingSpeak“,
verze 2.5.0–2.7.1). Při rozporu platí README v2.

- **Měření po 60 s** (mono čas, mřížka), 10 bit DS18B20, převod běží během
  spánku, chybná měření se vynechávají (`err`).
- **Dvě čidla na jedné sběrnici:** kanál 0 → field1 („Recirkulace“), kanál 1 →
  field8 („Měřák TUV“). Přiřazení ROM → kanál ve flash, přežije výměnu baterie;
  nové čidlo dostane první volný kanál, po studeném startu nahradí to, které se
  neozvalo. Třetí čidlo se ignoruje.
- **Rychlé měření po 10 s**, když platí aspoň jedna podmínka (kterékoli čidlo):
  (1) hystereze — zapne ≥ 41 °C, vypne až všechna platná čidla < 39 °C;
  (2) růst > 2 °C za 60 s — rychle 3 min, další růst odpočet prodlouží.
  Chyba čtení známého čidla stav nemění (bere se poslední platná hodnota).
- **Mimořádné odeslání** na konci rychlého měření a po každých 10 min rychlého
  měření; nejvýš 2 mezi řádnými okny, odstup ≥ 30 min, ne 30 min před řádným
  oknem. Status `extra`.
- **Řádná okna** 2 / 6 / 10 / 14 / 18 / 22 h místního času (po 4 h), 4 pokusy
  v okně; Wi-Fi 15 s, NTP 10 s.
- **Čas:** vlastní SNTP (UDP, korekce obehu), mapování mono → UTC s driftem,
  bez `settimeofday`; časy vzorků se dopočítávají lineárně mezi syncy, i zpětně
  před prvním syncem epochy. Drift ve flash, výchozí −3000 ppm (režie bootu).
- **Úložiště:** RTC paměť → flash (LittleFS) každou hodinu, **kruhový buffer
  30 dní, odeslané vzorky se nemažou**, jen značka odeslaného (server vrací 202
  i když data nezpracuje). Bloky nesou periodu měření a epochu.
- **Baterie:** VDD před každým zapnutím Wi-Fi → field6 rezerva [%], field7 [mV],
  status `batt-low`; při kritickém napětí bez Wi-Fi i portálu (`baterie.md` v2).
- **Portál** `TempMeas-XXXX` (otevřená AP, česky) po zapnutí napájení nebo při
  studeném startu bez uložených údajů; 3 / 3 / 20 min, měří se dál.
- **Odesílání:** ThingSpeak `bulk_update` po dávkách, každý vzorek jeden řádek,
  diagnostika jen u posledního záznamu dávky, úspěch = HTTP 202.

### Pole ThingSpeak (kanál 3529108, stav 2.7.1)

| pole | obsah |
|---|---|
| field1 | teplota čidla kanál 0 [°C] |
| field2–4 | prázdné (do 2.6.0 RSSI, neúspěšná okna, chybná měření) |
| field5 | text `rssi R drift D` [dBm, s/den] |
| field6 | rezerva baterie [%] |
| field7 | VDD [mV] |
| field8 | teplota čidla kanál 1 [°C]; hodnoty před 2026-10-26 ignorovat (byla tam „doba čerpání“) |
| status | `FW 2.7.1 <reset> samples N win W err E [batt-low] [extra] [id0 <ROM> id1 <ROM>]` |

Starší nástěnka `docs/index.html` čte jen field1 a rozložení do 2.6.0.

## Finální deska — zadání

### Požadavky (z `zadani-human.md`, stav 2026-11-16)

| požadavek | stav |
|---|---|
| Wi-Fi modul | **závazné** → ESP32-C6-WROOM-1 (níže) |
| DS18B20 1-Wire (2 čidla jako 2.7.1) | **závazné**, měří STM32 |
| řídicí procesor STM32 | **závazné**, řada **L0 / C0 / G0** — pravděpodobně L0 (ve schématu STM32L072KBUx), zatím nerozhodnuto |
| měření indukce — cívky pro vodoměr | **závazné** → LDC1612, sekce „Vodoměr“ |
| ESP32 jako USB most k STM32 (programování, log) | **závazné** (architektura níže) |
| Zigbee / Bluetooth | wish (C6 umí, bez práce ve FW) |
| NTC termistor | wish |
| 1× ovládání ventilu (napájeno ze sítě) | wish — síťové napětí by bylo mimo tuto desku |
| 2× digitální vstup (endstop) | wish |
| reset tlačítko, open/close tlačítka, LED pro ruční ovládání, LED alive | wish |
| Hall senzor TMAG5273 | **zamítnuto** (2026-10-23) |

Wish list není závazný: do zadání přejde až výslovným rozhodnutím. Při návrhu
desky ale nebránit (volné piny, místo).

### Architektura

```
2× DS18B20 --1-Wire--> STM32 (L0/C0/G0)  <--I2C-- LDC1612 <- 2 cívky <~~ terč vodoměru
                          |  měří teplotu (60 s / 10 s), čítá litry (8–10 Hz),
                          |  drží vzorky a mono čas, mezi vzorky Stop
                          |  rozhraní: otevřeno (UART / I2C), + signál „vzbuď C6“
                          v
                      ESP32-C6-WROOM-1 (deep sleep; budí ho okno syncu nebo STM32)
                          |  Wi-Fi, NTP, mapování mono→UTC, ThingSpeak, portál,
                          |  kruhový buffer 30 dní v LittleFS
                          v
                      USB-C: USB-Serial/JTAG v C6 = nahrávání C6 + most PC <-> STM32
                          (UART k bootloaderu STM32, C6 ovládá BOOT0/NRST → FW STM32 bez programátoru)
```

- **STM32 je měřicí jednotka.** Dělá vše, co ve 2.7.1 běží každých 60 s:
  převod a čtení obou DS18B20, rychlé měření s hysterezí, vzorkování LDC1612
  a čítání litrů, časové značky v mono čase (vlastní RTC/LPTIM). Mezi vzorky
  Stop (~1 µA). Buffer vzorků v RAM (4 h po 60 s × 2 čidla ≈ 1 kB; při 10 s
  ≈ 6 kB) — stačí i L072 (20 kB).
- **ESP32-C6 je komunikační jednotka.** Spí v deep sleep (7 µA) a **nebudí se
  každou minutu** — jen v oknech syncu (po 4 h), na žádost STM32 (mimořádné
  odeslání, plný buffer → „ulož data do flash“ bez rádia) a po připojení USB
  (most). Převezme vzorky, přepočítá časy přes NTP a drift jako 2.7.1, uloží
  do kruhového bufferu 30 dní, pošle.
- **Proč měří STM32 a ne C6 (otázka 2026-11-16):** samotné čtení DS18B20 je
  v obou případech zanedbatelné; rozdíl dělá to, že C6 pak nemusí 1440× denně
  bootovat (~0,1–0,15 s × 20–30 mA ≈ 1 mAh/den) a STM32 pro LDC stejně běží.
  Odhad: STM32 Stop + vzorkování + DS18B20 ≈ 0,05–0,1 mAh/den, C6 jen v oknech
  < 0,2 mAh/den, LDC1612 0,6–1,4 mAh/den (dominuje, viz „Vodoměr“).
- Velká flash C6 slouží jako sklad dat (30 dní), STM32 nic trvale neukládá —
  výjimka: přiřazení čidel ke kanálům a stav čítače litrů (v EEPROM/flash
  STM32, aby přežily reset C6).

**Programování a USB (rozhodnutí 2026-11-16).**

- **C6 se programuje přímo přes USB-C** (USB-Serial/JTAG v čipu, GPIO12 = D−,
  GPIO13 = D+, bez sériových rezistorů, ESD ochrana). `idf.py flash` / esptool
  přepnou chip do download módu samy — žádné tlačítko ani auto-reset obvod.
  Stejný port = log (konzole) a JTAG. PC vidí **jeden COM port**.
- **Detekce VBUS:** dělič 5 V → 3,3 V na LP GPIO (GPIO0–7). Připojení USB C6
  probudí (ext1) a dokud je kabel zapojený, C6 nespí (USB v deep sleepu zmizí
  a flashovat jde jen bdící chip).
- **Nouze:** plošky/tlačítka **BOOT (GPIO9 → GND při resetu) a RESET (EN)**
  pro FW, které spadne dřív, než naběhne USB. GPIO8 pull-up (download boot
  vyžaduje GPIO8 = 1). Strapy GPIO8/9/15 nepoužívat pro nic, co je při startu
  táhne.
- **STM32 se programuje přes C6** (systémový bootloader STM32 po USART,
  AN2606), signály C6 → STM32: **UART TX/RX, BOOT0, NRST**. Postup:
  1. v konzoli C6 příkaz (např. `stm32 flash`);
  2. C6 dá BOOT0 = HIGH, pulz NRST → STM32 startuje v bootloaderu;
  3. C6 přejde do průchozího režimu USB ↔ UART STM32, konzole se zavře;
  4. na tentýž COM port `stm32flash` nebo STM32CubeProgrammer (UART) nahraje FW;
  5. po timeoutu / dalším příkazu C6 dá BOOT0 = LOW, pulz NRST, zpět ke
     konzoli.
  **DTR/RTS z PC se nepoužívají** (esptool jimi resetuje samotné C6; v
  CubeProgrammeru vypnout, `stm32flash` je bez parametru nepoužívá).
  SWD konektor STM32 na desce ponechat pro oživení.
- Zamítnuto: druhý USB-UART převodník jen pro STM32 (čip navíc, přepínání
  příkazem stačí).

**Vzájemný watchdog (rozhodnutí 2026-11-16).** STM32 a C6 běží nezávisle,
každý hlídá druhého:

- STM32 → C6: linka **WAKE** na LP GPIO C6 (probuzení v oknech a na žádost,
  LP SRAM a čas přežijí) + open-drain na **EN** C6 pro tvrdý reset, když C6
  do timeoutu neodpoví po UART (studený start, jen poslední možnost).
- C6 → STM32: pulz **NRST** (už je kvůli bootloaderu), když STM32 neodpoví.
  Čítač litrů a přiřazení čidel proto v EEPROM STM32.
- Každý má vlastní HW watchdog: STM32 IWDG běží i ve Stop (option byte),
  C6 RTC WDT + task WDT během bdění.
- Záloha oken: C6 si při usínání nastaví LP timer na „další okno + 10 min“;
  když ho STM32 nevzbudí, vzbudí se sám, zkusí STM32 a případně ho resetuje.
- Návrh (nepotvrzeno): krystal 32,768 kHz jen na STM32 (LSE: RTC, Stop, mono
  čas vzorků). C6 jede na interním RC ~136 kHz (chyba přes 4 h spánku
  jednotky až desítky s, jako záloha stačí).

Otevřené body architektury jsou v „Otevřené body“ dole.

### Modul ESP32-C6-WROOM-1 (rozhodnutí 2026-10-12)

PCB anténa, 25,5 × 18 mm, flash 4 nebo 8 MB (stačí obojí). Priority:
snadné programování > spotřeba > cena. Nákup řeší uživatel.

- Stejné ESP-IDF a API jako prototyp (NVS, LittleFS, Wi-Fi, HTTP, SNTP) →
  logika syncu, portálu a úložiště se přenese z `main/` změnou
  `IDF_TARGET=esp32c6`, odpadne M5Unified/displej/IP5306; měření přejde do
  STM32. **USB-Serial/JTAG v čipu** — nahrávání a log bez převodníku.
- Deep sleep 7 µA; LP jádro se nevyužije (měří STM32).
- Rádia navíc: BLE 5, Zigbee/Thread (802.15.4), Wi-Fi 6 (TWT); 2× TWAI (CAN
  2.0B, transceiver externě).
- WROOM-1, ne MINI-1 (plošky jen po obvodu → ruční pájení).
- Zamítnuto: C2 (bez USB, málo paměti), C3 (bez Zigbee/LP), C61, C5 (5 GHz,
  dražší), WROOM-32E/U (bez USB v čipu), nRF52840 (bez Wi-Fi), ESP8266.

### Vodoměr — indukční čtení (rozhodnutí 2026-10-23)

Vodoměr Itron Aquadis+ DN15 (Q3 = 2,5 m³/h). Podrobnosti o terči a dosahu
cívek: `c:\workspace\mine\Vodomer\README-indukcni.md` a `pcb-indukcni/README.md`
(referenční návrh LDC1612, 2 cívky Ø 8 mm, `gen_kicad.py`, výchozí registry).

**Princip.** Na litrové ručičce je kovový terč Cyble (výseč ~130°, R ~7,9 mm,
nálepka `HF 1L`). Dvě cívky v PCB, každá na jednom kanálu LDC1612, pootočené
o **90°** kolem osy ručičky → kvadratura, 4 stavy na otáčku, směr. Práh
z plovoucího min/max každého kanálu s hysterezí ~10 % rozkmitu — bez
absolutní kalibrace, teplotní drift nevadí. **1 otáčka = 1 l** (+1 za 4
přechody vpřed, zpětný chod odečítá, kmitání na hraně se vyruší).

- **Vzorkování:** při Q4 = 3,125 m³/h je 0,87 ot/s; mezi vzorky < 90°
  pootočení → minimum ~3,5 Hz, **cíl 8–10 Hz s pevnou periodou**. Adaptivní
  zpomalení při nulovém průtoku možné, náběh nesmí přeskočit stav.
- **LDC1612 mezi vzorky** v sleep (registry drží, ~35 µA) nebo shutdown
  (~0,2 µA, re-init). Jeden vzorek = probuzení + settle + převod obou kanálů,
  řádově 1 ms, aktivně ~2 mA. Hodnoty z datasheetu ověřit.
- **Čítač:** 32bit monotónní stav litrů ve STM32; ztráta napájení STM32 =
  ztráta stavu (absolutní stav vodoměru se nečte, jde o spotřebu). Do vzorků
  jdou rozdíly.
- **Odhad spotřeby** (hrubý): STM32 Stop ~1 µA + 10 Hz × ~1 ms × ~2 mA ≈ 20 µA
  + LDC sleep 35 µA → **~25–60 µA ≈ 0,6–1,4 mAh/den**.
- HW kreslí uživatel (`PCB-vodomer-reader/`). FW vodoměru se píše až na
  výslovný pokyn.

### Kanál ThingSpeak a pole

- **Kanál zůstává 3529108** (stejný jako deska ESP, rozhodnutí 2026-11-16),
  aby teplotní log navazoval na historii. Rozložení polí je dnes plné (viz
  tabulka 2.7.1); pro vodoměr se buď přeskládají pole, nebo založí nový kanál
  a stará data se do něj nahrají — **rozhodne se, až bude co posílat**.
- Klíče: `%USERPROFILE%\.thingspeak\vodomer-teplomer.env` (`THINGSPEAK_CHANNEL_ID`,
  `THINGSPEAK_WRITE_API_KEY`, `THINGSPEAK_READ_API_KEY`), mimo repozitář (Google
  Drive). Do buildu jdou jako hlavička v build adresáři, nikdy jako `-D`:
  v2 přes `tools/secrets.py`, zde přes `tools/secrets.cmake` (soubor volí
  `CONFIG_VT_TS_ENV`). Chybí soubor → build selže, FW nikdy nezapíše do cizího
  kanálu. Únik Write key → nový klíč v UI, přepsat `.env`, přeflashovat.
- `thingspeak.env` ve stejné složce patří v1 (kanál 3517634), nepoužívá se.

### Otevřené body (finální deska)

- Řada STM32: L0 (L072 ve schématu) / C0 / G0 — podle dostupnosti a Stop
  proudu; L0 má EEPROM (přiřazení čidel, čítač), C0/G0 by musely do flash.
- Datové rozhraní STM32 ↔ C6: UART je na desce kvůli bootloaderu STM32 tak
  jako tak, nabízí se použít ho i pro data (I²C slave už nepotřeba?).
  Protokol: vyzvednutí vzorků s mono časem, heartbeat pro watchdog, příkaz
  pro přepnutí do bootloaderu. Linky WAKE (STM32 → LP GPIO C6) a EN.
- Zdroj mono času pro vzorky (návrh: LSE krystal 32 kHz na STM32) a jak se
  měří drift, když C6 vidí čas STM32 jen v oknech.
- Přiřazení LP GPIO C6 (GPIO0–7): WAKE od STM32, VBUS detekce; GPIO0/1 volné,
  pokud C6 nemá krystal 32 kHz.
- Timeouty vzájemného watchdogu (kdy C6 resetuje STM32 a naopak) a co se
  loguje / posílá ve statusu.
- Měření baterie (VDD) — ADC STM32 nebo C6; prahy `batt-low` podle LDO.
- Hodiny LDC1612: interní 43 MHz, nebo CLKIN ze STM32.
- Hloubka terče pod krytem → průměr cívek (dosah ≈ ½ Ø); pod cívkami žádná
  měď na žádné vrstvě.
- Pole ThingSpeak pro litry a případně nový kanál (viz výše).
- Finální deska nemá displej: stav jen přes log na USB a ThingSpeak. Název AP
  portálu `Vodomer-XXXX` nebo `TempMeas-XXXX` — sjednotit.

## Prototyp M5Stack Basic (ukončeno 2026-11-16)

FW 0.2–0.6.x v `main/` (ESP-IDF 6.1, M5Unified): port v1 na ESP32, deep
sleep, displej na stisk BtnA (graf 8 h, 20 s), IP5306 keep-on, portál
`Vodomer-XXXX`, fáze 3 (Wi-Fi/NTP/ThingSpeak/LittleFS) hotová a ověřená
(noční test GO 2026-10-10, 1745 vzorků bez mezery 9.–12. 10.). Zjištění, která
odtud přešla do 2.7.1: vlastní SNTP, kruhový buffer 30 dní bez mazání,
klíče jako hlavička v build adresáři, field6 = baterie %, počet vzorků ve
statusu, okna po 4 h, měření 60 s.

- Od 2026-10-28 měří po 60 s a okna má v Kconfig (`VT_SAMPLE_PERIOD_S`,
  `VT_SYNC_HOURS` 4/10/16/22, na USB stejná okna); „deska 2“ = tentýž HW
  s vlastním kanálem (`sdkconfig.board2`, `build.ps1 -Board board2`).
- Na kanál 3529108 už neposílá (patří 2.7.1). Výdrž na IP5306 ~2,5–3 dny —
  pro provoz nepoužitelné, proto nemá budoucnost.
- HW, piny, vypnutí A+C, zapnutí POWER+A: `hw.md`. Testy: `poznamky.md`.
  Architektura: `navrh-m5stack-fire.md`. Odložené nápady: `optional.md`.
- Co se z `main/` přenese na C6: `net.*`, `upload.*`, `store.*`, `persist.*`,
  `timebase.*`, `portal.*`, `tools/secrets.cmake`. Nepřenáší se: `display.*`,
  `diag.*`, `power.*` (IP5306), `ds18b20.*` (měří STM32), tlačítka.
- Fire čeká na obnovu továrního FW (postup v `hw.md`).

## Rozhodnutí (decision log)

| datum | rozhodnutí |
|---|---|
| 2026-10-08 | Cíl: port v1 na M5Stack Fire; návrh v `navrh-m5stack-fire.md`. |
| 2026-10-08 | Deep sleep zachován (ne light sleep) — minimální odchylka od ověřeného FW. |
| 2026-10-08 | IP5306 keep-on (SYS_CTL0 bit 1, I2C 0x75) povinný při každém bootu, s ověřením zápisu — bez něj se deska ve spánku vypne. |
| 2026-10-08 | Budí jen **BtnA** (GPIO39, ext0 LOW); ext1 neumí „libovolné z více aktivních-LOW tlačítek“. |
| 2026-10-08 | Mono čas = `gettimeofday()` — ESP32 drží systémový čas přes deep sleep; odpadla dioda GPIO16→RST i RF/settle mašinérie ESP8266. |
| 2026-10-09 | Displej: timeout **20 s**, graf **8 h**, UI anglicky. Slot mřížky během zobrazení se změří a překreslí. |
| 2026-10-09 | DS18B20 pull-up 4k7 **na 3,3 V, nikdy na 5 V**. GPIO36 nelze (input-only), Port C (16/17) na Fire = PSRAM. Interní pull-up místo rezistoru neimplementován. |
| 2026-10-09 | **Cílová deska změněna na M5Stack Basic** (4 MB flash). Fire zpět do UIFlow. |
| 2026-10-09 | Battery modul ~700 mAh mezi core a bottom; článek bottomu mrtvý, odpojen (`hw.md`). |
| 2026-10-09 | RTC buffer 720 vzorků; LittleFS ve fázi 3. |
| 2026-10-09 | FW 0.2.1: lupnutí repra — `speakerOff()` první v `setup()`, LOW + pull-down před `gpio_hold_dis()`. |
| 2026-10-09 | FW 0.3.0: odhad času z času buildu (`~HH:MM`) do prvního NTP; diagnostika pull-upů držením BtnC (`main/diag.*`). |
| 2026-10-09 | Vlastní kanál ThingSpeak 3529108 (ne testovací 3517634), klíče `vodomer-teplomer.env`, build přes `tools/secrets.cmake`. |
| 2026-10-09 | **FW 0.4.0: čisté ESP-IDF 6.1** (z Arduino/PlatformIO): RMT 1-Wire, nativní Wi-Fi/HTTP/SNTP, vlastní ovladač DS18B20 (registrová komponenta při převodu čeká). Build `tools/build.ps1`. Partition app 2 MB + LittleFS 1,9 MB. |
| 2026-10-09 | DS18B20 na **GPIO5** (FW 0.4.1); G2 a G0 zamítnuty (strapy). |
| 2026-10-09 | Fáze 3 schválena: pole jako v1 + baterie; RTC → LittleFS každé 4 h, 30 dní; NTP při každém syncu, mapování mono→UTC s driftem bez `settimeofday`; 4 pokusy v okně, Wi-Fi 15 s, NTP 10 s; bulk_update, úspěch 202. Okna: USB každé 2 h, baterie 6/14/22. |
| 2026-10-09 | Portál jako v1 (3/3/20 min, měří se dál), navíc BtnB, displej ukáže AP a čas, AP `Vodomer-XXXX` otevřená (heslo → `optional.md`), stránka česky. |
| 2026-10-09 | ~~Portál i po neúspěšném okně~~ a ~~po 24 h bez Wi-Fi~~ (FW 0.5.1) — zrušeno FW 0.5.2: **portál jen po zapnutí napájení a BtnB + BtnA**; neúspěšný sync nezapisuje do flash. |
| 2026-10-09 | FW 0.6.2 pole: field1 teplota, field2 RSSI, field3 neúspěšná okna, field4 chybná měření, field5 drift, field6 baterie %, field7/8 volné; počet vzorků ve statusu. (Rozložení později změnilo 2.7.0, viz 2026-11-02.) |
| 2026-10-09 | Vypnutí dvojhmatem **A + C 3 s** (FW 0.6.3): flush, keep-on pryč, prodleva 8 s, deep sleep → IP5306 odpojí. |
| 2026-10-09 | FW 0.6.5: podsvícení GPIO32 držet LOW přes spánek i `M5.begin()` (probliknutí). |
| 2026-10-09 | FW 0.6.6 revize spotřeby: `M5.begin()` jen při potřebě displeje, IP5306 přes vlastní instanci `m5::In_I2C`, flash 80 MHz DIO, GPIO15 LOW při Wi-Fi. Úspora okrajová vedle IP5306 (3–15 mA trvale). |
| 2026-10-09 | RC 150 kHz jako zdroj hodin ve spánku stačí (NTP korekce); přesnější varianta v `optional.md`. |
| 2026-10-09 | Stav Wi-Fi na displeji (SSID, výsledek posledního okna); ladění tlačítkem „sync teď“ místo UART příkazů. |
| 2026-10-09 | Nástěnka: hlavní místo `docs/index.html` v tomto repu (https://barkingbunny.github.io/vodomer-teplomer/); kopie v `home-temperature/vodomer/` dočasná. |
| 2026-10-09 | 1-Wire: interní pull-up vedle externího 4k7 — bez čidla jinak RMT čeká 1 s. |
| 2026-10-12 | **Finální deska: modul ESP32-C6-WROOM-1** (sekce výše); zamítnuty C2, C3, C61, C5, WROOM-32E/U, nRF52840, ESP8266. |
| 2026-10-16 | Prototyp M5Stack měří 1745 vzorků bez mezery (9.–12. 10.), výdrž ~2,5–3 dny na IP5306 (`poznamky.md`). Vylepšení se přenášejí zpět na ESP8266 jako projekt `ESP-WROOM-02_temp_meas_v2`. |
| 2026-10-17 | FW 0.6.7: po vypnutí A+C zůstat vypnutý (příznak `off` v NVS, IP5306 zkouší zátěž); zapnutí = POWER a do 8 s A. |
| 2026-10-23 | **Vodoměr: indukční čtení** LDC1612 + koprocesor STM32, 1 ot = 1 l, kvadratura 2 cívek (sekce výše). TMAG5273 se nepoužije. HW kreslí uživatel, FW až na pokyn. |
| 2026-10-26 | ~~Nástěnka dva senzory (`docs/dva_senzory/`, kanály 3529108 + 3551603)~~ — zrušena 2026-11-03: druhé čidlo posílá 2.7.x do field8 kanálu 3529108, zobrazuje `docs/treti/`. |
| 2026-10-28 | M5Stack: měření **60 s** a okna **4/10/16/22** v Kconfig (`VT_SAMPLE_PERIOD_S`, `VT_SYNC_HOURS`), na USB stejná okna; **deska 2** = vlastní kanál přes `sdkconfig.board2` (`vodomer-teplomer-2.env`), build `-Board board2`. FW 0.6.8-test. |
| 2026-11-02 | **FW 2.7.1 (ESP-WROOM-02 v2) nasazen na kanál 3529108**: 2 čidla (field1/field8), rychlé měření 10 s, mimořádné odeslání, okna po 4 h, field5 text `rssi drift`, field2–4 prázdná, `win`/`err` ve statusu. Nástěnka `docs/treti/`. |
| 2026-11-16 | **Hlavní FW je 2.7.1 na desce ESP-WROOM-02; M5Stack byl jen testovací a nemá budoucnost** (jen vývoj). Kanál finální desky = 3529108 (stejný jako deska ESP); přeskládání polí nebo nový kanál s nahranou historií se rozhodne později — teplotní log musí mít historii. |
| 2026-11-16 | **Finální deska: chování = 2.7.1 beze změny** (60 s / 10 s, 2 čidla, okna po 4 h, 30 dní, status). **DS18B20 i LDC1612 měří STM32** (řada L0 / C0 / G0, nerozhodnuto; L072 ve schématu), C6 spí a budí se jen v oknech, na žádost STM32 a po připojení USB. **C6 je USB most k STM32** (programování přes bootloader, log). Wish list z `zadani-human.md` není závazný. |
| 2026-11-16 | **Programování:** C6 přímo přes USB-C (USB-Serial/JTAG, bez tlačítek), VBUS detekce C6 probudí a drží vzhůru, plošky BOOT (GPIO9) a RESET (EN) jen pro nouzi. **STM32 přes C6**: příkaz v konzoli C6 → BOOT0 + NRST z GPIO C6 → průchozí režim USB ↔ UART → `stm32flash` / CubeProgrammer na tentýž COM port, DTR/RTS z PC se nepoužívají. Druhý USB-UART převodník zamítnut. SWD konektor STM32 zůstává. |
| 2026-11-16 | **Vzájemný watchdog STM32 ↔ C6:** STM32 budí C6 linkou WAKE a v nouzi resetuje přes EN, C6 resetuje STM32 přes NRST; oba mají vlastní HW WDT, C6 má záložní LP timer na „okno + 10 min“. |
