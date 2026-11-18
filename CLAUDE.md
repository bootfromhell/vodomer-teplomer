# Vodomer-teplomer

Měření teploty (2× DS18B20) a průtoku vodoměru, nízkoenergeticky z baterie,
data na ThingSpeak. **Hlavní je FW 2.7.1 na desce ESP-WROOM-02** (projekt
`c:\workspace\mine\programovani\ESP-WROOM-02\ESP-WROOM-02_temp_meas_v2\`,
jeho `README.md` = platné chování a pole). Tohle repo má: nástěnky `docs/`,
návrh finální desky `PCB-vodomer-reader/` a FW prototypu M5Stack Basic v `main/`
(ESP32, jen vývoj — bez budoucnosti, rozhodnutí 2026-11-16).

- **Zadání a decision log (závazné): `zadani.md`.** Pracovní poznámky a
  výsledky testů: `poznamky.md`.
- **HW, piny, zapojení, COM porty: `hw.md`.** Než sáhneš na piny, napájení
  nebo spánek, přečti si ho. Architektura a zdůvodnění: `navrh-m5stack-fire.md`
  (psáno pro Fire, platí i pro Basic až na napájení/PSRAM).
- **Framework: čisté ESP-IDF 6.1** (od FW 0.4.0, bez Arduina a PlatformIO),
  instalace `C:\Espressif` (EIM). Zdrojáky v `main/`, komponenty z registru
  v `main/idf_component.yml` (M5Unified, onewire_bus).
- Build: `tools\build.ps1` (debug), `-Release`, `-Flash` (COM10), `-Monitor`
  (bez resetu desky). Spouštět z PowerShellu, ne z Git Bash (IDF odmítá MSYS).
  Build, `sdkconfig` i `managed_components` (junction) jsou mimo Google Drive
  v `%LOCALAPPDATA%\idf-build\vodomer-teplomer`.
- Finální deska: **ESP32-C6-WROOM-1 + STM32 (L0/C0/G0) + LDC1612** (zadani.md,
  „Finální deska“). Měří STM32 (DS18B20 i vodoměr), C6 jen komunikuje a je USB
  most k STM32. Nové věci v `main/` psát přenositelně (žádná závislost na
  M5Unified mimo `display.*`/`diag.*`/`power.*`).
- Vodoměr: **indukční čtení** (LDC1612, 1 ot = 1 l) je zatím jen zadání — FW
  neimplementovat bez výslovného pokynu. TMAG5273 se nepoužije.
- `optional.md`: odložené nápady (heslo AP portálu, přesnější hodiny) — **není zadání**,
  neimplementovat bez pokynu, projít před release.
- Jazyk: dokumentace a komentáře česky (bez diakritiky v kódu, displej font
  neumí české znaky), **UI displeje anglicky**.
- Složka se synchronizuje do Google Drive — žádné secrets (API klíče řešit
  soubor mimo repo + `tools/secrets.cmake`, viz zadani.md).
