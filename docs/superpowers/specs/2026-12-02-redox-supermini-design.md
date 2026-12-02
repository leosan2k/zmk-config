# Redox SuperMini — design della config ZMK

## Intento

Prima configurazione ZMK per una split custom stile Redox (35 tasti per metà, 70 totali) con due Pro Micro nRF52840 "SuperMini", wireless, a batteria. Obiettivo: firmware che compila su GitHub Actions e una keymap base funzionante, modificabile in futuro con il Keymap Editor di Nick Coutsos.

## Obiettivi / non obiettivi

- **Obiettivi:** shield con le due metà, matrice e trasformazione corrette, layout fisico, keymap base, build CI di left, right e settings_reset.
- **Non obiettivi (per ora):** nice!view (non ancora collegato), ZMK Studio, dongle, encoder.
- **Anti-obiettivo:** una keymap che il Keymap Editor non riesce a leggere o che rompe al salvataggio.

## Hardware (dato)

- Board: SuperMini nRF52840 = clone nice!nano v2 → board ZMK `nice_nano_v2`.
- Diodi COL2ROW (catodo verso la riga).
- Righe: R0 P0.31, R1 P0.29, R2 P0.02, R3 P1.15, R4 P1.13.
- Colonne: C0 P0.22 (mignolo esterno), C1 P0.24, C2 P1.00, C3 P0.11, C4 P1.04, C5 P1.06, C6 P0.09 (interna).
- Metà destra cablata a specchio sugli stessi pin (C0 = mignolo esterno anche a destra).
- Pollici: T1 = R4·C4, T2 = R4·C5, T3 = R4·C6, T4 = R3·C6 (dallo schema di cablaggio).
- Matrice 5×7 piena per lato: righe 0–2 da 7 tasti (C6 = colonna interna), riga 3 = C0–C5 + T4, riga 4 = C0–C3 + T1 T2 T3.
- Il lato da cui escono i fili delle righe non conta per il firmware.

### Geometria (metà destra vista dall'alto; la sinistra è speculare)

Coordinate approssimate in unità tasto, ricavate dal disegno; x da 0 = C6 (interna) verso l'esterno, y = bordo alto del tasto in R0, poi +1 per ogni riga.

| Colonna | x | y di R0 (stagger) |
|---|---|---|
| C6 | 0 | 0.75 (solo R0–R2) |
| C5 | 1 | 0.25 |
| C4 | 2 | 0.05 |
| C3 | 3 | 0 |
| C2 | 4 | 0.25 |
| C1 | 5 | 0.4 |
| C0 | 6 | 0.4 |

Pollici (x, y): T1 ≈ (1.8, 4.2), T2 ≈ (0.4, 4.6), T3 ≈ (−0.55, 5.1), T4 ≈ (−1.2, 3.65). Non è la geometria della Redox originale: è column-stagger con un cluster pollice di 4 tasti a ventaglio.
- Batteria su B+/B− con interruttore e protezione: nessuna config necessaria.

## Approcci considerati

- **A. Keymap statica, layout fisico già definito** — scelto. Più semplice e stabile; Studio attivabile in futuro senza toccare lo shield.
- B. Keymap statica + ZMK Studio da subito — scartato per ora: beta in v0.3, solo lato centrale, build più complessa.
- C. Dongle — scartato: hardware aggiuntivo non previsto.

## Design

- **Shield `redox_supermini`** in `boards/shields/redox_supermini/`: `Kconfig.shield`, `Kconfig.defconfig` (nome tastiera, split, left = central), `.dtsi` comune (kscan COL2ROW con le righe, matrix transform 5×14, physical layout), `_left.overlay` (colonne C0→C6), `_right.overlay` (colonne in ordine inverso C6→C0 + `col-offset = <7>`, così la keymap si legge da sinistra a destra), `.zmk.yml`.
- **P0.09 (NFC):** abilitato come GPIO (`&uicr { nfct-pins-as-gpios; };` nel `.dtsi`: in Zephyr 3.5 il Kconfig è deprecato e la `.conf` dello shield non viene caricata per le metà split), altrimenti C6 non funziona.
- **Keymap in `config/redox_supermini.keymap`**, scritta in modo compatibile col Keymap Editor: niente `#define` per i layer (indici numerici), niente macro del preprocessore, solo gli include standard (`behaviors.dtsi`, `keys.h`, `bt.h`).
- **Layer:** 0 base QWERTY; 1 simboli e numeri; 2 F-key, navigazione, Bluetooth (`&bt BT_SEL n`, `BT_CLR`) e `&bootloader`.
- **Layout host italiano (per ora).** ZMK invia codici posizionali con nomi US, quindi i simboli vanno espressi come il tasto fisico del layout IT: `@` = `RA(SEMI)`, `#` = `RA(SQT)`, `[` = `RA(LBKT)`, `{` = `RA(LS(LBKT))`, ecc. Si usa `RA()` (Right Option / AltGr) così funziona sia su macOS "Italiano" sia su Windows/Linux. Niente header di localizzazione (`keys_it.h`): sono macro del preprocessore che il Keymap Editor non legge. Le lettere accentate restano sui tasti fisici del layout IT (`SEMI` = ò, `SQT` = à, `LBKT` = è, `BSLH` = ù, `RBKT` = +). Mappatura da verificare su Mac in fase di test.
- **`config/info.json`** con il layout in formato QMK (`layouts` → chiavi con `row`/`col`/`x`/`y`), perché l'editor non legge il physical layout devicetree e lo shield sta fuori da `config/boards`.
- **`build.yaml`:** `nice_nano_v2` × `redox_supermini_left`, `redox_supermini_right`, più `settings_reset`.

## Nota sul Keymap Editor

L'integrazione GitHub dell'editor è in dismissione (l'autore parla di spegnere il server a fine 2026). Il fallback è la modalità FileSystem (Chrome) su un clone locale, con commit manuale. In alternativa ZMK Studio resta attivabile grazie al layout fisico già definito.

## Lasciato a chi implementa

- Rifinitura delle coordinate x/y (eventuale rotazione dei pollici) a partire dalla tabella sopra.
- Riferimento ai pin via `&gpio0/1` o `&pro_micro`.
- Contenuto preciso dei layer 1 e 2.
- Verifica della build in locale o in CI.

## Futuro

- nice!view: collegarlo come lo standard (CS 006, **SCK 020, MOSI 017**, VCC su VCC) e aggiungere `nice_view_adapter nice_view` agli shield in `build.yaml`.
