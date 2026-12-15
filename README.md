# VW T5.1 Webasto + OBD-II — Web App per Bluefy (iPhone) & GitHub Pages

Questa cartella contiene la Web App BLE autonoma (zero dipendenze esterne, zero build, zero scadenza Apple 7 giorni) progettata per funzionare su **GitHub Pages (HTTPS)** con il browser gratuito **Bluefy – Web BLE Browser** su iPhone (e con Chrome/Edge su Mac/Android/Windows).

## Protezione Accesso su Link Pubblico
- **Schermata di Login all'avvio** con verifica crittografica **SHA-256 con salt** (la password in chiaro non viene mai salvata dentro `index.html`).
- **Blocco progressivo tentativi multipli** (`3` errori → `30s`, `4°` errore → `2 min`, `5°+` → `15 min`) persistito in `localStorage`.
- **Sicurezza Hardware BLE**: anche conoscendo l'URL pubblico, il controllo fisico del furgone richiede il **Pairing Bluetooth cifrato con Passkey** e il **blocco hardware PIN** sull'ESP32.

## Funzionalità Diagnostiche Incluse
- **Albero Architettura CAN VW T5.1 & Auto-Scan Centraline**: scansione completa di tutte le centraline (01 Motore, 02 DSG, 03 ABS/ESP, 08 Clima, 09 BCM, 10 PDC, 15 Airbag, 17 Quadro, 18 Webasto, 19 Gateway, FF ESP32) o scansione singola mirata con elenco sensori/attuatori per modulo.
- **Descrizione Completa Errori, Risposte CAN (NRC ISO 14229) & Suggerimenti Rapidi** con azioni dirette 1-tap.
- **Tutte le 10 Mode OBD-II CAN (0x01–0x0A)** + **W-Bus Webasto** + **Test Attuatori** + **Parametri NVS (0xFFF3)** + **Aggiornamento Firmware OTA (Wi-Fi AP sbloccato da BLE)** in **Modalità STANDARD** e **Modalità PRO** (attivazione con 1 tap, senza PIN).

## Pubblicazione su GitHub Pages (2 minuti)
1. Configura utente e password personale dal simulatore prima di esportare lo ZIP, così l'hash SHA-256 viene generato con le tue credenziali.
2. Crea un nuovo repository su GitHub (es. `vw-t51-webasto-ble`).
3. Carica `index.html` e `.nojekyll` nella root del ramo `main`.
4. Vai in **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** / `/ (root)` → **Save**.
5. Apri l'URL `https://<tuo-utente>.github.io/vw-t51-webasto-ble/` dentro **Bluefy** su iPhone, sblocca il login iniziale e premi **Connetti BLE** su `VW_T51_WEBASTO`.
