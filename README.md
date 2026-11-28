# WALL-E 60 — Firmware ZMK (`ITA ISO` per Windows)

Firmware ZMK personalizzato per la tastiera meccanica wireless unibody cablata a mano **WALL-E 60** (66 tasti, layout **Italiano ISO**), basato su microcontrollore **`nice_nano_v2` / SuperMini nRF52840** e **ZMK `v0.3`**.

> ⚠️ **Compatibilità:** Questa configurazione è progettata e ottimizzata **esclusivamente per Windows** con layout di sistema impostato su **Italiano (`ITA ISO`)**.

---

## Modulo richiesto: Caps Lock Accentate + LED Caps Lock

Questa tastiera utilizza il modulo personalizzato **[`zmk-behavior-CAPS-LOKS-ACCENTATE`](https://github.com/GITTWA/zmk-behavior-CAPS-LOKS-ACCENTATE)** per:
1. Ottenere le **vocali accentate maiuscole automatiche** quando il Caps Lock è attivo su Windows (`&it_e`, `&it_a`, `&it_o`, `&it_u`, `&it_i`).
2. Pilotare il **LED fisico indicatore di Caps Lock** (`zmk,caps-acc-led`) a bassissimo consumo sul pin **`P1.02`**.

👉 **Per dettagli tecnici, compatibilità, riassociazione Bluetooth iniziale e uso su altri layout, consulta la [documentazione ufficiale del modulo](https://github.com/GITTWA/zmk-behavior-CAPS-LOKS-ACCENTATE/blob/main/README.md).**

---

## Funzioni Extra e Differenze rispetto a una normale tastiera Windows

Essendo una tastiera compatta **60% con frecce e `Canc` dedicati (66 tasti)**, integra diverse funzioni personalizzate:

### 1. Vocali accentate maiuscole automatiche con Caps Lock *(via modulo)*
Su una normale tastiera Windows italiana, premere `è`, `à`, `ò`, `ù`, `ì` con il Caps Lock acceso produce comunque lettere minuscole. Sulla **WALL-E 60**, leggendo lo stato reale del Caps Lock dal PC:
- **Caps Lock ON:** `è` → **`È`**, `à` → **`À`**, `ò` → **`Ò`**, `ù` → **`Ù`**, `ì` → **`Ì`**
- **Caps Lock ON + Shift:** `è` → **`É`** *(mentre sulle altre restano i simboli normali `°`, `ç`, `§`, `^`)*

### 2. LED indicatore Caps Lock a bassissimo consumo (`P1.02`) *(via modulo)*
Un LED esterno collegato tra il pin centrale **`P1.02`** (tramite resistenza da `1 kΩ – 2.2 kΩ`) e `GND` (`GPIO_ACTIVE_HIGH`) riflette lo stato reale del Caps Lock di Windows.
Per preservare la batteria, il LED si spegne automaticamente (`0 µA`) in caso di:
- **Idle:** dopo 30 secondi di inattività (si riaccende istantaneamente alla pressione di un tasto);
- **Deep Sleep:** prima dell'ingresso in sonno profondo;
- **Disconnessione / cambio profilo BT:** quando nessun host è attivo o sul profilo selezionato il Caps Lock è spento.

### 3. Tasto `< > \ |` unificato (`iso_slash`)
Nei formati 60% manca il tasto dedicato a `\` e `|` (che su una tastiera Windows standard si trova sotto `ESC`). I quattro simboli sono riuniti sul tasto **`< >`** accanto a `Shift SX`:
- **Da solo:** `<`
- **`Shift + <`:** `>`
- **`AltGr + <`:** **`\`** *(barra rovesciata)*
- **`AltGr + Shift + <`:** **`|`** *(pipe)*

### 4. Layout 60% a 66 tasti (con `Super` e `Canc` dedicati)
- **`Super` (`LGUI` / tasto Windows):** presente in basso a sinistra tra `FN` e `Alt`.
- **`Canc` (`Delete`):** posizionato all'estrema destra della Fila 3 (sotto `Invio` e sopra `→`), affiancando `↑` e uno `Shift DX` compatto (`1u`).
- **Tasto `FN` unico:** posizionato in basso a sinistra tra `Ctrl SX` e `Super`.

### 5. Layer `FN` (Livello 1 — tasto `FN` in basso a sinistra)
Tenendo premuto il tasto **`FN`**:
- **Tasti Funzione `F1` – `F11`:** sui tasti numerici da `1` a `'` (il tasto dopo lo `0`).
- **Tasto `ì` con doppio comportamento (*Tap-Dance*, finestra 250 ms):**
  - **`FN` + 1 tocco su `ì`** → **`Ì`** (`Alt+0204`)
  - **`FN` + 2 tocchi rapidi su `ì`** → **`F12`**
- **Vocali accentate maiuscole rapide (anche con Caps Lock spento):**
  - `FN + è` → **`È`**, `FN + ò` → **`Ò`**, `FN + à` → **`À`**, `FN + ù` → **`Ù`**, `FN + ì` (1 tocco) → **`Ì`**
- **Tasti mancanti e controlli multimediali:**
  - `FN + I` → **`Ins`** (`Insert`)
  - `FN + P` → **`Pausa`** (`Pause / Break`)
  - `FN + S` → **`Stamp`** (`Print Screen`)
  - `FN + M` → **`Muto`** (`Mute` toggle)
  - `FN + N` → **`Volume -`**
  - `FN + ,` → **`Volume +`**
- **Navigazione sulle frecce:**
  - `FN + ↑` → **`Pag↑`** (`Page Up`)
  - `FN + ↓` → **`Pag↓`** (`Page Down`)
  - `FN + ←` → **`Home`** (inizio riga)
  - `FN + →` → **`Fine`** (`End`, fine riga)

### 6. "Cassaforte" di Amministrazione e Bluetooth (Livello 2 — Combo a 4 tasti)
Per evitare pressioni accidentali di reset o cambio profilo Bluetooth, le funzioni di sistema sono protette dietro una combinazione a 4 tasti sul lato sinistro (*Sticky Layer*, finestra 150 ms):

1. Premi contemporaneamente **`Shift SX` + `Ctrl SX` + `FN` + `Alt SX`** e poi rilasciali (il livello resta attivo per il comando successivo e poi si chiude da solo).
2. Premi il comando desiderato:
   - **`1` – `5`** → Seleziona il profilo Bluetooth **`0` – `4`** (`BT_SEL 0..4`)
   - **`Tab`** → Commuta l'uscita attiva tra **Cavo USB ⇄ Bluetooth** (`OUT_TOG`)
   - **`P`** → Riavvia in **modalità Bootloader** (`&bootloader`) per caricare un nuovo file `.uf2` senza dover aprire la tastiera
   - **`Canc`** *(estrema destra Fila 3)* → Cancella l'associazione del profilo Bluetooth attivo (`BT_CLR`)

### 7. Funzioni firmware e hardware integrate
- **Bluetooth potenziato e a bassa latenza:** potenza TX a `+8 dBm` e intervallo di connessione `7.5–15 ms`.
- **Deep Sleep automatico:** spegnimento profondo dopo **10 minuti** (`600.000 ms`) di inattività per preservare la batteria.
- **Livello Batteria + ZMK Studio:** reporting batteria attivo e **ZMK Studio** sbloccato (via USB) per ispezioni o regolazioni rapide.
- **Compatibilità SuperMini nRF52840:** regolatori DCDC disabilitati via firmware (`CONFIG_BOARD_ENABLE_DCDC=n` e `CONFIG_BOARD_ENABLE_DCDC_HV=n`) per prevenire blocchi/crash sui cloni `nice_nano_v2`.

---

## Hardware e Cablaggio (`5 × 14` + LED su `P1.02`)

- **Direzione diodi (`col2row`):** su ogni interruttore la **fascetta nera del diodo (`1N4148`)** è rivolta verso il filo di **Riga** (rosso), l'altro lato verso il filo di **Colonna** (verde).
- **Eccezioni di instradamento della matrice:**
  - **`Canc`** (estrema destra della Fila 3 fisica) è collegato elettricamente alla **Riga 2** (`ù`) e alla **Colonna 13** (`RC(2,13)`).
  - **`DX`** (estrema destra della Fila 4 fisica) è collegato elettricamente alla **Riga 4** e alla **Colonna 9** (`RC(4,9)`).

| Funzione | Linea matrice | Pin SuperMini / `nice_nano_v2` | Posizione sulla scheda |
| :--- | :--- | :--- | :--- |
| **Fila 0** (`Esc..Backspace`) | `Row 0` | **`P0.06`** | Lato SX — 1° GPIO |
| **Fila 1** (`Tab..Invio`) | `Row 1` | **`P0.08`** | Lato SX — 2° GPIO |
| **Fila 2** (`Caps..ù + Canc`) | `Row 2` | **`P0.17`** | Lato SX — 3° GPIO |
| **Fila 3** (`Shift SX..SU`) | `Row 3` | **`P0.20`** | Lato SX — 4° GPIO |
| **Fila 4** (`Ctrl SX..DX`) | `Row 4` | **`P0.22`** | Lato SX — 5° GPIO |
| **Colonna 0** (`Esc`) | `Col 0` | **`P0.24`** | Lato SX — 6° GPIO |
| **Colonna 1** (`1`) | `Col 1` | **`P1.00`** | Lato SX — 7° GPIO |
| **Colonna 2** (`2`) | `Col 2` | **`P0.11`** | Lato SX — 8° GPIO |
| **Colonna 3** (`3`) | `Col 3` | **`P1.04`** | Lato SX — 9° GPIO |
| **Colonna 4** (`4`) | `Col 4` | **`P1.06`** | Lato SX — 10° GPIO |
| **Colonna 5** (`5`) | `Col 5` | **`P0.31`** | Lato DX — 1° GPIO |
| **Colonna 6** (`6`) | `Col 6` | **`P0.29`** | Lato DX — 2° GPIO |
| **Colonna 7** (`7`) | `Col 7` | **`P0.02`** | Lato DX — 3° GPIO |
| **Colonna 8** (`8`) | `Col 8` | **`P1.15`** | Lato DX — 4° GPIO |
| **Colonna 9** (`9 .. , + DX`) | `Col 9` | **`P1.13`** | Lato DX — 5° GPIO |
| **Colonna 10** (`0`) | `Col 10` | **`P1.11`** | Lato DX — 6° GPIO |
| **Colonna 11** (`'`) | `Col 11` | **`P0.10`** | Lato DX — 7° GPIO |
| **Colonna 12** (`ì`) | `Col 12` | **`P0.09`** | Lato DX — 8° GPIO |
| **Colonna 13** (`Backspace..GIÙ`) | `Col 13` | **`P1.01`** | Pad centrale — 1° extra |
| **LED Caps Lock** | `caps_lock_led` | **`P1.02`** | Pad centrale — 2° extra |

---

## Struttura del repository

```text
.
├── .github/workflows/
│   └── build.yml                           # Compilazione automatica GitHub Actions (ZMK v0.3)
├── boards/shields/wall_e/
│   ├── Kconfig.defconfig                   # Nome Bluetooth/USB ("WALL-E 60")
│   ├── Kconfig.shield                      # Definizione shield wall_e
│   ├── wall_e.conf                         # Opzioni hardware, BT, sleep, batteria, ZMK Studio
│   ├── wall_e.keymap                       # Mappa 66 tasti, macro, combo Cassaforte e layer
│   └── wall_e.overlay                      # Matrice 5x14, LED Caps Lock (P1.02), pinout e layout fisico
├── config/
│   └── west.yml                            # Dipendenze ZMK v0.3 e modulo CAPS-LOKS-ACCENTATE
├── zephyr/
│   └── module.yml                          # Espone la cartella boards/shields al build system
├── build.yaml                              # Target di compilazione (nice_nano_v2 + wall_e + studio)
└── README.md
