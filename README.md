# Standalone ABS – Bosch MK60 / MK60E1 / MK60E5 (BMW)

## 📘 Översikt
Bosch MK60-serien har blivit den moderna standarden för **race-ABS** i amatör- och trackdaybyggen.  
Systemet ger betydligt bättre bromsmodulation och stabilitet vid trailbraking jämfört med äldre 3-kanals ABS-system (t.ex. E36).  

Det finns flera generationer, men de som är intressanta för retrofit är:

| Modell | Ursprung | Benämning | Kommentar |
|--------|-----------|------------|------------|
| **MK60 (E46 M3)** | E46 M3 2001–2006 | Bosch 5.7 | Kräver externa trycksensorer och YAW-sensor. Dyr och föråldrad. |
| **MK60E1 (E90 4-cyl)** | E90 318i / 320i | Bosch E1 | Inbyggd input-trycksensor, stödjer vanliga VR-hjulgivare. Rekommenderad för retrofit. |
| **MK60E5 (E90 6-cyl)** | E90 325i / 330i / Z4 | Bosch E5 | Inbyggda input- och output-sensorer. Kräver digitala hjulgivare. Mer avancerad, men krångligare. |

---

## ⚙️ Fördelar med MK60-systemet
- 4-kanals ABS med oberoende reglering per hjul.  
- Elektronisk bromsbalans (EBD) och tryckmodellering.  
- Möjlighet att logga hjulhastigheter, bromstryck, g-krafter och ABS-status via CAN.  
- Robust, tillgängligt och billigt jämfört med Bosch Motorsport M4/M5 ABS.  

---

## 🧠 Rekommenderad lösning för retrofit (E36, E30, kitcar, etc.)

| Komponent | Rekommendation |
|------------|----------------|
| **ABS-enhet** | Bosch MK60E1 från E90 4-cyl (t.ex. 318i, 320i) |
| **Yaw-sensor** | E90 4-pin eller 6-pin (valfri, kan hoppas över vid Conti-flash) |
| **Kablage** | Tulay Wire Werks MK60-connector kit |
| **Trycksensorer** | Inbyggda i MK60E1, externa ej nödvändiga |
| **Hjulgivare** | Vanliga BMW VR-givare (induktiva metalltandringsgivare) |
| **Matning** | +12V konstant, +12V tändning, jord, bromsswitch, ev. CAN-utgång |
| **Diagnostik** | OBD via CAN (500 kbit/s), fungerar med BMW INPA/NCS/WINFKP |
| **Fel-lampa** | Kan läggas till via CAN eller mini-board (ABS-state signal) |

---

## 🔧 Kodning och konfigurering
MK60E1 och E5 kan kodas via BMW:s verktyg (NCSExpert, Tool32, WinKFP) eller via specialister som **MK-Rennsporttechnik** (Mario).  

Parametrar som kan ställas in:
- Hjulbas  
- Vikt  
- Däckdimension / hjulomkrets  
- Däckstyvhet (främre/bakre)  
- Aero-downforce  
- Trösklar för under-/överstyrning  
- Bias mellan axlar  
- Yaw-centrering  

En **“Continental Race Flash”** kan läggas in i både E1 och E5, vilket:
- Aktiverar alla kodningsparametrar.  
- Tar bort krav på yaw-sensor.  
- Ger motorsportbeteende i ABS-regleringen.  
- Kostar ca 1000 € hos MK-Rennsporttechnik.  

---

## 🔌 CAN-data
Både MK60E1 och MK60E5 använder 500 kbit/s CAN (E90-protokoll).  
De sänder kontinuerligt följande data:

- Individuella hjulhastigheter  
- Bromstryck (input + per hjul)  
- ABS-status (aktiv/fel/intervention)  
- Yaw-rate och acceleration  
- Bromspedalstatus  

DBC-fil finns här:  
[`mck1117/abs-docs/MK60e5_CAN.dbc`](https://github.com/mck1117/abs-docs)

---

## ⚖️ Skillnader mellan E1 och E5

| Funktion | **MK60E1** | **MK60E5** |
|-----------|-------------|-------------|
| Ursprung | E90 4-cyl (316i–320i) | E90 6-cyl (325i–330i, vissa Z4) |
| Sensorer | VR (induktiva metallringar) | Hall (digitala, riktning + puls) |
| Trycksensorer | Endast inre *input* | Inre *input + output* |
| Firmware | Kodningsbar, fullt stöd | Kodningsbar, men mer låst |
| CAN | 500 kbit, auto-broadcast | 500 kbit, auto-broadcast |
| Yaw-sensor | Extern (valfri) | Extern (valfri) |
| Driftsäkerhet | Mycket hög | Hög, men känsligare |
| Prestanda | Race-grade med Conti-flash | Samma logik – **ingen praktisk skillnad** för banbruk |
| Kompatibilitet med E36-hjulgivare | ✅ | ❌ (kräver signal-omvandlare, t.ex. Happy Cactus Box) |

💬 **Kort sagt:**  
E5 är hårdvarumässigt modernare men ger **ingen faktisk prestandafördel** i ett retrofitbygge.  
E1 är lättare att installera, billigare, och fullt tillräcklig även för banbil i GT3-nivå.  

---

## 🔩 Tips vid installation
- Systemet har tre separata 12 V-matningar (två stora 20 A + en mindre 5 A).  
- Bromsbrytaren måste ge **jord när pedalen inte trycks** och öppen krets när den trycks (inverterad logik).  
- Pumpen kan placeras var som helst – använd vibrationsdämpade fästen.  
- Lufta systemet via OBD: välj “replace control unit” i INPA eller Autel/Schwaben-scanverktyg.  
- Se till att hjulbas, vikt och däckdiameter kodas efter ditt fordon.  

---

## 🧰 Sammanfattning

| Val | Fördel | Nackdel |
|------|--------|---------|
| **E46 MK60 (Bosch 5.7)** | Dokumenterat, många guider | Dyr, kräver externa sensorer |
| **E90 MK60E1 (4-cyl)** | Billig, lättinstallerad, använder standardgivare | Inga större – bästa valet |
| **E90 MK60E5 (6-cyl)** | Full sensorintegration | Kräver digitala hjulgivare / omvandlare |
| **CSL/Z4M (MK60E5 CSL)** | Plug-and-play, no-CAN | Dyr och sällsynt |
| **Bosch Motorsport M4/M5** | Professionellt race-ABS | Kostar >100 000 kr |

---

## 🏁 Slutsats

För ett trackbygge (t.ex. E36, E30, eller UTV) är **MK60E1** från en 4-cyl E90 den överlägset bästa lösningen:

- Billig (<500 kr på eBay)  
- Lätt att flasha till motorsportnivå  
- Kompatibel med befintliga givare  
- Kodningsbar för din bils geometri  
- Kräver inte längre CAN-emulator  

Efter **Conti-flash** får du ett system som presterar nära Bosch Motorsport ABS, men till **1/10 av kostnaden**.

---

## 📎 Resurser och länkar
- [Mototechniq: How to install a standalone MK60 ABS system](https://mototechniq.com/how-to-install-a-standalone-mk60-abs-system-and-ap-racing-brakes-quick-and-dirty-series/)
- [R3VLimited MK60E5 discussion](https://www.r3vlimited.com/board/forum/general-forums/track-autox/10098576-mk60e5-abs)
- [Grassroots Motorsports “Standalone ABS installs”](https://grassrootsmotorsports.com/forum/grm/standalone-abs-installs-mk60-and-more/248099/)
- [MK-Rennsporttechnik – Continental ABS Flash Service](https://www.mk-rennsporttechnik.de)
- [mck1117/abs-docs GitHub DBC files](https://github.com/mck1117/abs-docs)
- [Tulay Wire Werks MK60 Connector Kit](https://tulayswirewerks.com/products/teves-mk60-abs-connector-kit)

---

## 📦 Rekommenderad shoppinglista
| Del | Artikelnummer / Notering |
|------|---------------------------|
| ABS-enhet | MK60E1 (Bosch) från E90 318i / 320i |
| Kontaktkit | Tulay Wire Werks MK60 ABS Connector Kit |
| Yaw-sensor | BMW 34 52 6 764 018 (valfri, 4- eller 6-pin) |
| Bromsswitchrelä | BMW 12 63 1 742 690 |
| Scanverktyg | Schwaben / Foxwell NT510 eller INPA via K+DCAN |
| Bromsledning | NiCop 3/16” + M10/M12-bubbeladapter |
| Vibrationsisolatorer | McMaster-Carr standard typ |
| Datalogger | AIM, Haltech, Motec via CAN 500 kbit/s |

---

## 🧭 Rekommenderad strategi
1. Köp en **E90 4-cyl MK60E1**-pump.  
2. Bygg kabelhärva med Tulay-kit.  
3. Lägg in **Continental Race Flash**.  
4. Koda hjulbas, vikt och däckstorlek.  
5. Lufta systemet via OBD.  
6. Testa på lågfriktionsyta – justera mekanisk bias om nödvändigt.  
7. Njut av stabil trailbraking utan att betala Bosch Motorsport-pris.

---

© 2025 – Sammanställt av tekniska källor: Mototechniq, Grassroots Motorsports, R3VLimited, MK-Rennsporttechnik, mck1117/abs-docs och BMW TIS.
