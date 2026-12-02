# Redox SuperMini Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Shield ZMK `redox_supermini` (split 2×35 tasti su SuperMini nRF52840) con keymap base per layout host italiano, compilabile in CI e leggibile dal Keymap Editor.

**Architecture:** Shield custom in `boards/shields/redox_supermini/` (modulo Zephyr già dichiarato da `zephyr/module.yml`), board `nice_nano_v2`. Keymap e `info.json` in `config/`, dove li cercano sia il build CI sia il Keymap Editor.

**Tech Stack:** ZMK v0.3 (Zephyr 3.5), devicetree, Kconfig, GitHub Actions `build-user-config.yml@v0.3`, Docker `zmkfirmware/zmk-build-arm:3.5` per la verifica locale.

**Spec:** `docs/superpowers/specs/2026-12-02-redox-supermini-design.md`

## Global Constraints

- Board `nice_nano_v2`; ZMK `v0.3` (non toccare `config/west.yml` né il workflow).
- Nome shield `redox_supermini`, metà `redox_supermini_left` (central) e `redox_supermini_right`.
- Diodi COL2ROW. Righe R0 P0.31, R1 P0.29, R2 P0.02, R3 P1.15, R4 P1.13. Colonne C0 P0.22, C1 P0.24, C2 P1.00, C3 P0.11, C4 P1.04, C5 P1.06, C6 P0.09.
- Destra: colonne in ordine inverso C6→C0 e `col-offset = <7>`.
- `&uicr { nfct-pins-as-gpios; };` nel `.dtsi` (C6 su P0.09).
- Keymap senza `#define`, senza macro del preprocessore, layer referenziati per indice; include solo `behaviors.dtsi`, `dt-bindings/zmk/keys.h`, `dt-bindings/zmk/bt.h`.
- Simboli per layout host IT via `RA(...)` sui tasti fisici IT; niente `keys_it.h`.
- Nessun commit: per regola dell'utente le modifiche restano nel working tree; l'utente committa quando lo chiede.

## Review Focus

- Metà destra: un tasto premuto produce il carattere della colonna speculare sbagliata → l'ordine colonne inverso + `col-offset` deve far leggere la keymap da sinistra a destra (verifica: Task 1 step 5, controllo trasformazione).
- Colonna C6 morta per P0.09 lasciato a NFC → la `.conf` deve contenere `CONFIG_NFCT_PINS_AS_GPIOS=y` e finire nel `.config` generato (Task 1 step 4).
- Conteggio binding ≠ 70 in un layer → ZMK compila ma sposta i tasti; ogni layer deve avere esattamente 70 binding (Task 2 step 3).
- Keymap Editor che non riconosce il layout → `info.json` deve avere 70 chiavi con coppie `row`/`col` uniche e coincidenti con la matrix transform (Task 3 step 2).
- Metà destra che non si accoppia → solo la sinistra è central (`ZMK_SPLIT_ROLE_CENTRAL` nel defconfig solo per `SHIELD_REDOX_SUPERMINI_LEFT`); i file `settings_reset` servono a ripulire i bond (Task 1 build.yaml).

---

### Task 1: Shield, matrice e build

**Files:**
- Create: `boards/shields/redox_supermini/Kconfig.shield`
- Create: `boards/shields/redox_supermini/Kconfig.defconfig`
- Create: `boards/shields/redox_supermini/redox_supermini.dtsi`
- Create: `boards/shields/redox_supermini/redox_supermini_left.overlay`
- Create: `boards/shields/redox_supermini/redox_supermini_right.overlay`
- Create: `boards/shields/redox_supermini/redox_supermini.conf`
- Create: `boards/shields/redox_supermini/redox_supermini.zmk.yml`
- Create: `config/redox_supermini.keymap` (solo layer 0 in questo task)
- Modify: `build.yaml`
- Delete: `boards/shields/.gitkeep`

**Interfaces:**
- Produces: nodo `default_transform` (`zmk,matrix-transform`, `rows = <5>`, `columns = <14>`), nodo `kscan0`, nodo `default_layout` (`zmk,physical-layout`, 70 chiavi, `transform = <&default_transform>`), chosen `zmk,kscan` e `zmk,physical-layout`. Ordine delle 70 posizioni (riga per riga, sinistra→destra sull'intera tastiera vista dall'alto):
  - riga 0–2: L C0..C6 = `RC(r,0)..RC(r,6)`, R C6..C0 = `RC(r,7)..RC(r,13)` (14 per riga)
  - riga 3: `RC(3,0)..RC(3,5)`, `RC(3,6)` (T4 sx), `RC(3,7)` (T4 dx), `RC(3,8)..RC(3,13)`
  - riga 4: `RC(4,0)..RC(4,3)`, T1 sx `RC(4,4)`, T2 sx `RC(4,5)`, T3 sx `RC(4,6)`, T3 dx `RC(4,7)`, T2 dx `RC(4,8)`, T1 dx `RC(4,9)`, `RC(4,10)..RC(4,13)`
- Le coordinate `x`/`y` del physical layout vengono dalla tabella geometria dello spec (unità ×100, sinistra speculare della destra; destra spostata di ~2u oltre la colonna più esterna dei pollici sinistri).

- [ ] **Step 1:** Scrivere `Kconfig.shield` (`SHIELD_REDOX_SUPERMINI_LEFT`/`_RIGHT` via `def_bool $(shields_list_contains,...)`) e `Kconfig.defconfig` (`ZMK_KEYBOARD_NAME` = `"Redox SuperMini"` sotto LEFT, `ZMK_SPLIT_ROLE_CENTRAL` sotto LEFT, `ZMK_SPLIT` per entrambi). Riferimento di forma: `.zmk/zmk/app/boards/shields/corne/Kconfig.*`.
- [ ] **Step 2:** Scrivere `redox_supermini.dtsi` (kscan `zmk,kscan-gpio-matrix`, `diode-direction = "col2row"`, `row-gpios` con `GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN`; transform e physical layout come sopra), gli overlay left/right con le `col-gpios` (`GPIO_ACTIVE_HIGH`) nell'ordine dei Global Constraints, `.conf` con `CONFIG_NFCT_PINS_AS_GPIOS=y`, `.zmk.yml` (`id: redox_supermini`, `type: shield`, `siblings` left/right, `features: [keys]`).
- [ ] **Step 3:** `config/redox_supermini.keymap` con il solo layer 0 QWERTY (70 binding; `&kp` sui tasti fisici IT per ò à è ù +; pollici: T1 `&kp SPACE`/`&kp ENTER`, T2 `&mo 1`, T3 `&mo 2`, T4 `&kp LGUI`/`&kp RALT`). `build.yaml` con `include:` `nice_nano_v2` × `redox_supermini_left`, `redox_supermini_right`, `settings_reset`.
- [ ] **Step 4: Verifica build locale**

```bash
docker run --rm -v "$PWD":/zmk-config -v zmk-west:/ws zmkfirmware/zmk-build-arm:3.5 sh -c '
  set -e; mkdir -p /ws/config; cp /zmk-config/config/west.yml /ws/config/
  cd /ws; [ -d .west ] || west init -l config; west update -n; west zephyr-export
  for s in left right; do
    west build -p -s zmk/app -d build/$s -b nice_nano_v2 -- \
      -DSHIELD=redox_supermini_$s -DZMK_CONFIG=/zmk-config/config -DZMK_EXTRA_MODULES=/zmk-config
    grep -q "CONFIG_NFCT_PINS_AS_GPIOS=y" build/$s/zephyr/.config
  done'
```
Expected: entrambe le build terminano con `zmk.uf2` generato, nessun errore, `grep` ok.

- [ ] **Step 5: Verifica trasformazione** — nel `zephyr.dts` generato (`build/right/zephyr/zephyr.dts`) le `col-gpios` della destra partono da `gpio0 9` e finiscono con `gpio0 22`, `col-offset = <7>`; il `map` del transform ha 70 voci. Expected: tutto corrisponde.
- [ ] **Step 6:** Nessun commit (vedi Global Constraints).

### Task 2: Layer simboli/numeri e funzioni/Bluetooth

**Files:**
- Modify: `config/redox_supermini.keymap`

**Interfaces:**
- Consumes: ordine delle 70 posizioni del Task 1; `&mo 1` e `&mo 2` del layer 0.

- [ ] **Step 1:** Layer 1: numeri 1–0 sulla riga 0, simboli IT con `RA()`: `@` `RA(SEMI)`, `#` `RA(SQT)`, `[` `RA(LBKT)`, `]` `RA(RBKT)`, `{` `RA(LS(LBKT))`, `}` `RA(LS(RBKT))`; gli altri simboli (`! " £ $ % & / ( ) = ? ^ * - _ < >`) sui tasti fisici IT con `LS()` dove serve. Tasti non usati `&trans`.
- [ ] **Step 2:** Layer 2: F1–F12, frecce, Home/End/PgUp/PgDn, `&bt BT_SEL 0..4`, `&bt BT_CLR`, `&bootloader` (un tasto per metà, per flashare entrambe), `&sys_reset`.
- [ ] **Step 3: Verifica conteggio** — script ad hoc (nello scratchpad, non nel repo) che conta i binding (`&...`) in ciascun blocco `bindings = < ... >`. Expected: 70, 70, 70.
- [ ] **Step 4:** Rieseguire il comando di build del Task 1 step 4. Expected: build ok.

### Task 3: `config/info.json` per il Keymap Editor

**Files:**
- Create: `config/info.json`

**Interfaces:**
- Consumes: ordine posizioni e coordinate del physical layout del Task 1.

- [ ] **Step 1:** `{"id": "redox_supermini", "name": "Redox SuperMini", "layouts": {"LAYOUT": {"layout": [ ... ]}}}` con 70 oggetti `{"row", "col", "x", "y"}` (+ `"r"`/`"rx"`/`"ry"` solo se si ruotano i pollici), stesso ordine e stesse coordinate (in unità, non ×100) del physical layout.
- [ ] **Step 2: Verifica** — script ad hoc nello scratchpad: 70 voci, coppie `(row,col)` uniche, e la sequenza `(row,col)` coincide con quella del `map` del transform nel `zephyr.dts` del Task 1. Expected: tutto ok.
- [ ] **Step 3:** Nessun commit.

### Dopo l'implementazione (utente)

- Push su GitHub → la CI produce `redox_supermini_left`, `_right`, `settings_reset` come artifact.
- Flash: doppio tap su RST, copiare l'UF2 sulla SuperMini. Prima `settings_reset` su entrambe se erano già state usate.
- Test tasto per tasto (es. con un key tester online) per confermare matrice e simboli IT su Mac.
