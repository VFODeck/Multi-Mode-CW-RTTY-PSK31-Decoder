<img width="577" height="335" alt="image" src="https://github.com/user-attachments/assets/5ad5d74b-dd05-4a1c-ac66-84ae22d18347" />


# 📡 VFODeck CW, RTTY & PSK31 Decoder

🌐 **English** | [🇮🇹 Italiano](#-italiano)


A lightweight, single-file, zero-latency **Multi-Mode Amateur Radio Decoder for CW (Morse), RTTY (45.45 Baud), and BPSK31 (31.25 Baud)** built entirely with vanilla HTML5, CSS3, and the Web Audio API. Designed as a clean, dedicated reading aid for shack transceivers and portable field operations (**POTA / SOTA**) on **Windows, Mac, Linux, Android, and iOS/iPadOS** with no installation or external libraries required.

---

## ✨ Key Features

### 1. Three Digital Modes in One Clean Interface
* **CW (Morse Code):**
  * Narrow digital bandpass filter (`400–900 Hz`) with **🎯 Pitch-Test** frequency scanner.
  * **⚡ Auto-Threshold (ON by default):** Asymmetric Peak-Hold dynamic squelch that locks onto CW peaks while decaying smoothly during pauses.
  * **🔄 Auto-WPM (RX) (ON by default):** Median-filtered speed tracker (`8–42 WPM`) with anti-click noise rejection to prevent false spikes during band pauses.
  * **🔊 Local Sidetone (OFF by default):** Optional clean local tone regeneration in your headphones while decoding weak or noisy signals.
* **RTTY (45.45 Baud, 170 Hz Shift, ITA2 Baudot):**
  * Dual-tone energy detector with independent visual **MARK** and **SPACE** tuning bars.
  * Selectable standard tone pairs (**`2125 / 2295 Hz`**, **`1275 / 1445 Hz`**, **`915 / 1085 Hz`**).
  * **⇄ Reverse** toggle to swap Mark/Space between LSB and USB, plus **🔠 UOS (Unshift on Space)** to prevent stuck figures on static crashes.
  * **⚡ Auto-Squelch** with manual override slider (`5–250`).
* **BPSK31 (31.25 Baud, Varicode):**
  * Real-time differential phase demodulator (`500–2500 Hz`, default `1000 Hz`) with **🎯 AFC (Auto-Tracking)** and **⚡ Auto-Squelch**.

### 2. Real-Time QSO Syntax Highlighting
Automatically highlights key QSO elements in the decoded log window as they arrive (while keeping `.txt` exports plain text):
* 🟡 **Gold Yellow:** Amateur radio callsigns (e.g., `I1ABC`, `DL4XYZ`, `W1AW/P`, automatically separated if joined after `CQ` or `DE`).
* 🟠 **Coral Orange:** RST signal reports (e.g., `599`, `5NN`, `579`, `559`).
* 🔵 **Sky Blue:** Q-codes (`QTH`, `QRZ`, `QSL`, `QRM`, `QSB`, etc.) and common prosigns/contest keywords (`CQ`, `TEST`, `DE`, `TU`, `73`, `BK`, etc.).
* 🟢 **Phosphor Green:** General text and punctuation.

### 3. Live Propagation & Spot Integration (`📡 RBN` & `🌍 PSKRep`)
* **Band Selector (`All Bands`, `160m`–`10m`):** Shared across both spot tools.
* **📡 RBN:** Opens a side-by-side window on the **Reverse Beacon Network** pre-filtered for CW spots on your chosen band over the last 15 minutes.
* **🌍 PSKRep:** Opens a side-by-side live reception map on **PSKReporter** for your selected band.

### 4. Persistent Settings & Log Export
* **Auto-Save:** Automatically saves your RX gain, frequencies, WPM, squelch levels, and language preference (`IT / EN`) in browser `localStorage`.
* **Log Export:** Download your decoded QSO log as a clean `.txt` file with one click.

---

## 🚀 How to Use (PC, Mac, Tablet & Smartphone)

### 1. Run Locally (Recommended – Works Offline)
1. Download `index.html` (or grab the latest versioned `.html` file from the **Releases** section on the right).
2. Double-click the file to open it directly in your browser (**Chrome, Edge, Safari, Firefox, Brave**) on **Windows, Mac, Linux, or Android**. No installation or internet connection required.

### 2. Try Online (Instant Live Demo)
Launch the decoder directly in your browser without downloading anything:
👉 **https://vfodeck.github.io/Multi-Mode-CW-RTTY-PSK31-Decoder/**

---

## 🎙️ Quick Setup & Calibration Guide
1. **Transceiver Connection:**
   * **USB Audio Interface:** Connect via USB and set your transceiver filter width to **`250–400 Hz`** for CW or **`300–500 Hz`** (`DATA-U` / `DATA-L`) for RTTY and PSK31.
   * **Radios without USB:** Connect a standard 3.5 mm audio cable from the radio's `Phones` / `Ext Spkr` jack to your PC's `Line-In` (or `Mic-In` via TRRS splitter) with low AF volume.
   * **Portable Field Aid (POTA / SOTA):** Open the HTTPS link on an Android tablet or smartphone (granting microphone permission) and place it ~15–20 cm from your transceiver's speaker—no cables required.
2. **Start Decoding:**
   * Click **🎙️ Start Decoder (ON)** and adjust **RX Gain** so signal peaks drive the level meter cleanly without clipping.
   * In **CW**, check **🎯 Pitch-Test** for 2–3 seconds while a station is transmitting to center the filter, then uncheck it to lock the frequency.

---

## 📄 License
Released under the **MIT License** for the amateur radio community. Free to use, modify, and share. **73!**

---
---

# 🇮🇹 Italiano

Un **Decoder Multi-Modo per Radioamatori per CW (Morse), RTTY (45.45 Baud) e BPSK31 (31.25 Baud)** leggero, a singolo file e a latenza zero, sviluppato interamente in HTML5, CSS3 e Web Audio API. Progettato come supporto visivo pulito e immediato per la stazione radio o per le attivazioni portatili (**POTA / SOTA**) su **Windows, Mac, Linux, Android e iOS/iPadOS** senza alcuna installazione o libreria esterna.

---

## ✨ Caratteristiche Principali

### 1. Tre Modi Digitali in un'Unica Interfaccia Pulita
* **CW (Codice Morse):**
  * Filtro digitale passa-banda stretto (`400–900 Hz`) con scanner di frequenza **🎯 Pitch-Test**.
  * **⚡ Auto-Threshold (ON di default):** Squelch dinamico asimmetrico (*Peak-Hold*) che aggancia i picchi CW e scende dolcemente durante le pause.
  * **🔄 Auto-WPM (RX) (ON di default):** Misuratore di velocità con filtro mediano (`8–42 WPM`) e protezione anti-click per evitare falsi picchi durante le pause di banda.
  * **🔊 Sidetone Locale (OFF di default):** Rigenera opzionalmente un tono pulito in cuffia durante la decodifica di segnali deboli o disturbati.
* **RTTY (45.45 Baud, Shift 170 Hz, Codice Baudot ITA2):**
  * Rilevatore a doppio tono con barre di sintonia indipendenti per **MARK** e **SPACE**.
  * Coppie di toni selezionabili (**`2125 / 2295 Hz`**, **`1275 / 1445 Hz`**, **`915 / 1085 Hz`**).
  * Pulsante **⇄ Reverse** per invertire Mark e Space tra LSB e USB, più **🔠 UOS (Unshift on Space)** per evitare blocchi su cifre e simboli dopo un disturbo statico.
  * **⚡ Auto-Squelch** con regolazione manuale disinseribile (`5–250`).
* **BPSK31 (31.25 Baud, Varicode):**
  * Demodulatore differenziale di fase in tempo reale (`500–2500 Hz`, default `1000 Hz`) con **🎯 AFC (Auto-Tracking)** e **⚡ Auto-Squelch**.

### 2. Evidenziazione Intelligente a Colori in Tempo Reale
Colora automaticamente gli elementi chiave del QSO nella finestra di decodifica mentre scorrono (mantenendo pulito il testo esportato in `.txt`):
* 🟡 **Giallo Oro:** Nominativi radioamatoriali (es. `I1ABC`, `DL4XYZ`, `W1AW/P`, staccati automaticamente se attaccati dopo `CQ` o `DE`).
* 🟠 **Arancione Corallo:** Rapporti RST (es. `599`, `5NN`, `579`, `559`).
* 🔵 **Azzurro Cielo:** Codici Q (`QTH`, `QRZ`, `QSL`, `QRM`, `QSB`, ecc.) e parole chiave/abbreviazioni (`CQ`, `TEST`, `DE`, `TU`, `73`, `BK`, ecc.).
* 🟢 **Verde Fosforo:** Testo normale e interpunzione.

### 3. Integrazione Spot Live (`📡 RBN` & `🌍 PSKRep`)
* **Selettore Banda (`All Bands`, `160m`–`10m`):** Condiviso per entrambi gli strumenti.
* **📡 RBN:** Apre una finestra affiancata sul **Reverse Beacon Network** già filtrata sugli spot CW della banda selezionata negli ultimi 15 minuti.
* **🌍 PSKRep:** Apre una finestra affiancata sulla mappa live di **PSKReporter** per la banda selezionata.

### 4. Salvataggio Automatico ed Esportazione Log
* **Auto-Save:** Salva automaticamente nella memoria del browser (`localStorage`) guadagno RX, frequenze, WPM, livelli di squelch e lingua preferita (`IT / EN`).
* **Esportazione Log:** Scarica il testo decodificato in un file `.txt` pulito con un solo clic.

---

## 🚀 Come Utilizzarlo (PC, Mac, Tablet e Smartphone)

### 1. Uso in Locale (Consigliato – Funziona anche Offline)
1. Scarica il file `index.html` (oppure l'ultima versione numerata dalla sezione **Releases** a destra).
2. Fai doppio clic sul file per aprirlo direttamente nel tuo browser (**Chrome, Edge, Safari, Firefox, Brave**) su **Windows, Mac, Linux o Android**. Non richiede installazione né connessione Internet.

### 2. Prova Online (Demo Immediata)
Avvia il decoder direttamente dal browser senza scaricare nulla:
👉 **https://vfodeck.github.io/Multi-Mode-CW-RTTY-PSK31-Decoder/**

---

## 🎙️ Guida Rapida alla Taratura
1. **Collegamento al Ricetrasmettitore:**
   * **Interfaccia Audio USB:** Collega la radio via USB e imposta la larghezza del filtro (`Width`) intorno a **`250–400 Hz`** per il CW oppure **`300–500 Hz`** (`DATA-U` / `DATA-L`) per RTTY e PSK31.
   * **Radio senza porta USB:** Collega un normale cavo audio da 3,5 mm dall'uscita `Phones` / `Ext Spkr` della radio all'ingresso `Line-In` del PC (o `Mic-In` tramite sdoppiatore TRRS) mantenendo basso il volume AF della radio.
   * **Uso Portatile sul Campo (POTA / SOTA):** Apri il link HTTPS su un tablet o smartphone Android (consentendo l'accesso al microfono) e posizionalo a ~15–20 cm dall'altoparlante della radio—senza alcun cavo.
2. **Avvio Decodifica:**
   * Clicca su **🎙️ Avvia Decoder (ON)** e regola il **Guadagno RX** affinché i picchi del segnale muovano la barra senza saturare.
   * In **CW**, spunta **🎯 Pitch-Test** per 2–3 secondi mentre una stazione trasmette per centrare il filtro, poi togli la spunta per bloccare la frequenza.

---

## 📄 Licenza
Rilasciato sotto **Licenza MIT** per la comunità radioamatoriale. Libero da usare, modificare e condividere. **73!**
