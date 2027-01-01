# Lefant M3 Max — Home Assistant

[🇮🇹 Italiano](#-italiano) · [🇬🇧 English](#-english)

[![Validate](https://github.com/Riccardorox/HA-Lefant-M3Max/actions/workflows/validate.yml/badge.svg)](https://github.com/Riccardorox/HA-Lefant-M3Max/actions/workflows/validate.yml)
[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)
[![License](https://img.shields.io/github/license/Riccardorox/HA-Lefant-M3Max.svg)](LICENSE)

Integrazione **locale** per il robot aspirapolvere **Lefant M3 Max** (basato su Tuya) in Home Assistant, con una **scheda grafica in stile app** e, con il cloud Tuya, la **mappa live**.

Local Home Assistant integration for the **Lefant M3 Max** (Tuya-based) robot vacuum, with an **app-style Lovelace card** and, with the Tuya cloud, the **live map**.

<p align="center"><img src="images/card.png" alt="Lefant M3 Max Lovelace card" width="420"></p>

> Fork di / Fork of **[ha-lefant](https://github.com/Paol0B/ha-lefant)** di / by Paolo Bertinetti ([@Paol0B](https://github.com/Paol0B)) — Apache 2.0.
> Modifiche / Changes: dati (DPS) e comandi adattati al **Lefant M3 Max**, protocollo **3.3** di serie, traduzione **italiana**, piccole correzioni.

---

## 🇮🇹 Italiano

### Cos'è
Controlla il **Lefant M3 Max** in locale (nessun cloud obbligatorio): avvio, ritorno alla base, potenza di aspirazione, livello d'acqua, mop, pulizia a stanze/zone, batteria, stato, guasti. In più una scheda Lovelace in stile app (chiara/scura, con intestazione, batteria, comandi e, con il cloud, la mappa).

### In breve: quale app usi?
| La tua app | Come prendi la Local key | Mappa live |
|---|---|---|
| **Lefant** | Dall'app stessa, con emulatore Android + **Frida** (strumento della community) | ❌ No |
| **Smart Life / Tuya Smart** | Dal **cloud Tuya**: opzione *Automatico*, oppure Tuya Local / tinytuya | ✅ Sì |

Dettagli nei due casi sotto («Cosa ti serve»).

### Funzioni
- Entità `vacuum` con avvio / pausa / base / localizza / potenza.
- Sensori: batteria, area e tempo di pulizia, stato stazione, mop, livello acqua, potenziamento tappeto, guasto.
- Pulsanti e selettori per i comandi del robot.
- Scheda grafica `custom:lefant-vacuum-card` (servita dall'integrazione).
- Mappa live **solo con il cloud Tuya** (vedi sotto).

### Crediti e licenza
Questo progetto è un fork di **[ha-lefant](https://github.com/Paol0B/ha-lefant)** di Paolo Bertinetti, distribuito con licenza **Apache 2.0**. Vedi i file [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE). Progetto indipendente: non è fatto, approvato o supportato da Lefant, Tuya o Home Assistant; i marchi citati appartengono ai rispettivi proprietari.

### Cosa ti serve
Tre valori del robot, **sulla tua rete locale**:
1. **Indirizzo IP** del robot (dal router; conviene fissarlo con un IP statico/DHCP riservato).
2. **Device ID** (ID del dispositivo Tuya).
3. **Local key** (chiave locale Tuya).

L'IP lo trovi dal router. **Device ID e Local key** dipendono da **quale app usi** per il robot: segui il tuo caso qui sotto.

> **Una sola app.** Il robot resta abbinato a **una sola app**, la **Lefant** *oppure* **Smart Life / Tuya Smart**, non a tutte e due. Home Assistant lo comanda in locale **senza** buttarti fuori dall'app. Ma la **local key è legata all'abbinamento**: se resetti il robot, lo togli e riaggiungi, o lo **sposti da un'app all'altra**, la **chiave cambia** e va rifatta. Scegli un'app e tienila.

#### Caso A — Usi l'app Lefant
L'app Lefant è un'app Tuya "OEM" e **non collega l'account a un progetto cloud** (niente scansione QR): la key **non** si ricava dal cloud e la **mappa live non è disponibile** (tutto il resto funziona lo stesso).
- La key si legge **dall'app stessa** con lo strumento della community [hectorzin/Lefant-Home-Assistant-LocalTuya](https://github.com/hectorzin/Lefant-Home-Assistant-LocalTuya): un emulatore Android con l'app Lefant (dove accedi tu) e **Frida** leggono Device ID e Local key, senza spostare il robot né toccare l'abbinamento. È il metodo più tecnico, ma è quello che tiene il robot sull'app Lefant.
- Poi configura l'integrazione in modalità **Manuale** (vedi «Configurazione»).
- **Mappa live: ❌ non disponibile** con l'app Lefant (serve il cloud Tuya, che l'app Lefant non collega). Tutto il resto — comandi, sensori, scheda — funziona lo stesso. Per avere la mappa dovresti passare a Smart Life (caso B), ma ri-abbinando **la chiave cambia**.

#### Caso B — Usi Smart Life / Tuya Smart
Il robot è abbinato a **Smart Life** (o Tuya Smart): puoi creare un progetto cloud e avere **anche la mappa live**.
1. Crea un progetto su [Tuya IoT Platform](https://platform.tuya.com) e collega l'account del robot (scansione QR).
2. Prendi **Access ID** e **Access secret** del progetto.
3. Device ID e Local key: l'opzione **Automatico** dell'integrazione li compila **da soli** dal cloud (vedi «Configurazione»). In alternativa li ricavi con **Tuya Local** (HACS: «Rilevato» → «assistita da cloud») o con [tinytuya](https://github.com/jasonacox/tinytuya) (`python -m tinytuya wizard`).
4. **Mappa live: ✅ disponibile** (scaricata dal cloud Tuya con Access ID / secret del progetto). Dettagli in «La mappa live».

⚠️ **La local key è un segreto**: non pubblicarla, non metterla nelle foto e non condividerla.

### Installazione

**Con HACS (consigliato)**
1. HACS → menu in alto a destra → **Custom repositories**.
2. Incolla `https://github.com/Riccardorox/HA-Lefant-M3Max`, categoria **Integration**, **Add**.
3. Cerca **Lefant M3 Max**, installa e **riavvia** Home Assistant.

**Manuale**
1. Copia la cartella `custom_components/lefant` dentro la cartella `config/custom_components/` di Home Assistant.
2. **Riavvia** Home Assistant.

### Configurazione
**Impostazioni → Dispositivi e servizi → Aggiungi integrazione → Lefant.** Puoi scegliere tra due modi:

**Automatico (dal cloud Tuya)** — più comodo: non devi trovare la chiave a mano
1. Scegli **"Automatico — trova la chiave locale dal cloud Tuya"**.
2. Inserisci **data center**, **Access ID** e **Access secret** del progetto cloud (vedi «La mappa live» per come crearlo e collegare l'account).
3. Scegli il robot dall'elenco: **Device ID e Local key vengono compilati da soli**.
4. Aggiungi l'**IP locale** del robot (serve solo quello) e conferma.

**Manuale** — se preferisci inserire tu la chiave
1. Scegli **"Manuale — inserisci la chiave locale a mano"**.
2. Compila:
   - **Host**: l'IP del robot.
   - **Device ID** e **Local key** (vedi «Cosa ti serve»).
   - **Versione protocollo**: lascia **3.3** (predefinito per l'M3 Max); prova 3.4 o 3.5 solo se non si connette.
   - **Regione**: la tua (es. `eu`).
   - **Access ID / Access secret**: **solo** se vuoi la mappa dal cloud; lasciali vuoti per il solo locale.
3. Conferma: compaiono il robot e le sue entità.

### La scheda grafica
L'integrazione **serve** il file della card ma **non registra** la risorsa da sola: va aggiunta a mano una volta.
1. **Impostazioni → Dashboard → tre puntini → Risorse → Aggiungi risorsa**
   - URL: `/lefant_static/lefant-vacuum-card.js`
   - Tipo: **Modulo JavaScript**
2. In una dashboard aggiungi una card manuale:
   ```yaml
   type: custom:lefant-vacuum-card
   entity: vacuum.lefant   # usa l'entità del tuo robot
   ```
3. Ricarica la pagina (su mobile, chiudi e riapri l'app).

### La mappa live (serve il cloud Tuya)
La mappa **non** arriva in locale: l'integrazione la scarica dal **cloud Tuya**. Per averla:
1. Crea un progetto su **[Tuya IoT Platform](https://platform.tuya.com)** (Cloud → crea progetto, data center della tua regione) e prendi **Access ID** e **Access secret**.
2. **Collega l'account** del robot al progetto (Devices → *Link App Account* → scansiona il QR con l'app).
3. Inserisci Access ID / secret nella configurazione dell'integrazione.

> ⚠️ **Attenzione (app di marca):** l'app ufficiale **Lefant** è un'app Tuya "OEM" e spesso **non ha la scansione del QR** né l'OAuth per collegare l'account: in quel caso la mappa **non** è ottenibile. Per avere la mappa potrebbe servire gestire il robot con l'app **Smart Life / Tuya Smart** (che ha la scansione). Senza cloud, **tutto il resto funziona** lo stesso: manca solo l'immagine della mappa.
>
> ⚠️ Spostare il robot su Smart Life lo **ri-abbina e cambia la local key** (vedi la nota «Una sola app» in «Cosa ti serve»): dopo dovrai recuperare la chiave nuova e aggiornarla nell'integrazione.

### Problemi comuni
- **Non si connette:** controlla IP, Device ID e Local key; prova un'altra versione di protocollo (3.3/3.4/3.5); il robot e Home Assistant devono stare sulla stessa rete.
- **La card non compare:** verifica la risorsa `/lefant_static/lefant-vacuum-card.js` (tipo Modulo) e fai un refresh forzato del browser.
- **Mappa vuota:** servono Access ID/secret validi e l'account del robot collegato al progetto cloud (vedi sopra).

---

## 🇬🇧 English

### What it is
Controls the **Lefant M3 Max** locally (no cloud required): start, return to dock, suction power, water level, mop, room/zone cleaning, battery, status, faults. Plus an app-style Lovelace card (light/dark, with header, battery, controls and — with the cloud — the map).

### At a glance: which app do you use?
| Your app | How you get the Local key | Live map |
|---|---|---|
| **Lefant** | From the app itself, with an Android emulator + **Frida** (community tool) | ❌ No |
| **Smart Life / Tuya Smart** | From the **Tuya cloud**: *Automatic* option, or Tuya Local / tinytuya | ✅ Yes |

Details in the two cases below ("What you need").

### Features
- `vacuum` entity with start / pause / dock / locate / fan speed.
- Sensors: battery, cleaning area and time, station status, mop, water level, carpet boost, fault.
- Buttons and selects for robot commands.
- `custom:lefant-vacuum-card` Lovelace card (served by the integration).
- Live map **only with the Tuya cloud** (see below).

### Credits and license
This project is a fork of **[ha-lefant](https://github.com/Paol0B/ha-lefant)** by Paolo Bertinetti, under the **Apache 2.0** license. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). Independent project: not made, endorsed or supported by Lefant, Tuya or Home Assistant; trademarks belong to their owners.

### What you need
Three values from the robot, **on your local network**:
1. The robot's **IP address** (from your router; a static/reserved IP is recommended).
2. The **Device ID** (Tuya device ID).
3. The **Local key** (Tuya local key).

You get the IP from your router. **Device ID and Local key** depend on **which app you use** for the robot: follow your case below.

> **One app only.** The robot stays paired to **one app only**, either **Lefant** *or* **Smart Life / Tuya Smart**, not both. Home Assistant controls it locally **without** kicking you out of the app. But the **local key is tied to the pairing**: if you reset the robot, remove and re-add it, or **move it from one app to the other**, the **key changes** and must be redone. Pick one app and stick with it.

#### Case A — You use the Lefant app
The Lefant app is an "OEM" Tuya app and **doesn't link the account to a cloud project** (no QR scan): the key **can't** be pulled from the cloud and the **live map isn't available** (everything else still works).
- You read the key **from the app itself** with the community tool [hectorzin/Lefant-Home-Assistant-LocalTuya](https://github.com/hectorzin/Lefant-Home-Assistant-LocalTuya): an Android emulator running the Lefant app (where you sign in) plus **Frida** read the Device ID and Local key, without moving the robot or touching the pairing. It's the more technical route, but it keeps the robot on the Lefant app.
- Then set up the integration in **Manual** mode (see "Configuration").
- **Live map: ❌ not available** with the Lefant app (it needs the Tuya cloud, which the Lefant app doesn't link). Everything else — commands, sensors, card — still works. To get the map you'd have to switch to Smart Life (case B), but re-pairing **changes the key**.

#### Case B — You use Smart Life / Tuya Smart
The robot is paired to **Smart Life** (or Tuya Smart): you can create a cloud project and get the **live map** too.
1. Create a project on [Tuya IoT Platform](https://platform.tuya.com) and link the robot's account (QR scan).
2. Get the project's **Access ID** and **Access secret**.
3. Device ID and Local key: the integration's **Automatic** option fills them in **for you** from the cloud (see "Configuration"). Alternatively get them with **Tuya Local** (HACS: "Detected" → "cloud-assisted") or with [tinytuya](https://github.com/jasonacox/tinytuya) (`python -m tinytuya wizard`).
4. **Live map: ✅ available** (downloaded from the Tuya cloud with the project's Access ID / secret). Details in "The live map".

⚠️ **The local key is a secret**: don't publish it, don't put it in screenshots, don't share it.

### Installation

**With HACS (recommended)**
1. HACS → top-right menu → **Custom repositories**.
2. Paste `https://github.com/Riccardorox/HA-Lefant-M3Max`, category **Integration**, **Add**.
3. Search **Lefant M3 Max**, install and **restart** Home Assistant.

**Manual**
1. Copy the `custom_components/lefant` folder into your Home Assistant `config/custom_components/` folder.
2. **Restart** Home Assistant.

### Configuration
**Settings → Devices & Services → Add Integration → Lefant.** You can choose between two ways:

**Automatic (from the Tuya cloud)** — easier: you don't have to find the key by hand
1. Choose **"Automatic — find the local key from the Tuya cloud"**.
2. Enter the cloud project's **data center**, **Access ID** and **Access secret** (see "The live map" for how to create it and link the account).
3. Pick the robot from the list: **Device ID and Local key are filled in for you**.
4. Add the robot's **local IP** (that's all that's left) and submit.

**Manual** — if you prefer to enter the key yourself
1. Choose **"Manual — enter the local key yourself"**.
2. Fill in:
   - **Host**: the robot's IP.
   - **Device ID** and **Local key** (see "What you need").
   - **Protocol version**: keep **3.3** (default for the M3 Max); try 3.4 or 3.5 only if it won't connect.
   - **Region**: yours (e.g. `eu`).
   - **Access ID / Access secret**: **only** if you want the cloud map; leave empty for local-only.
3. Submit: the robot and its entities appear.

### The Lovelace card
The integration **serves** the card file but **does not register** the resource on its own, so add it once:
1. **Settings → Dashboards → three dots → Resources → Add resource**
   - URL: `/lefant_static/lefant-vacuum-card.js`
   - Type: **JavaScript Module**
2. Add a manual card to a dashboard:
   ```yaml
   type: custom:lefant-vacuum-card
   entity: vacuum.lefant   # use your robot's entity
   ```
3. Reload the page (on mobile, close and reopen the app).

### The live map (needs the Tuya cloud)
The map does **not** come over the local connection: the integration downloads it from the **Tuya cloud**. To get it:
1. Create a project on **[Tuya IoT Platform](https://platform.tuya.com)** (Cloud → create a project, data center for your region) and get the **Access ID** and **Access secret**.
2. **Link the robot's account** to the project (Devices → *Link App Account* → scan the QR with the app).
3. Enter the Access ID / secret in the integration's configuration.

> ⚠️ **Note (branded app):** the official **Lefant** app is an "OEM" Tuya app and often **has no QR scan** nor OAuth to link the account — in that case the map **cannot** be obtained. To get the map you may need to manage the robot with the **Smart Life / Tuya Smart** app (which has the scan). Without the cloud, **everything else still works**: only the map image is missing.
>
> ⚠️ Moving the robot to Smart Life **re-pairs it and changes the local key** (see the "One app only" note in "What you need"): afterwards you'll have to fetch the new key and update the integration.

### Troubleshooting
- **Won't connect:** check IP, Device ID and Local key; try a different protocol version (3.3/3.4/3.5); the robot and Home Assistant must be on the same network.
- **Card doesn't show:** verify the `/lefant_static/lefant-vacuum-card.js` resource (type Module) and hard-refresh the browser.
- **Empty map:** you need valid Access ID/secret and the robot's account linked to the cloud project (see above).

---

<sub>Based on [ha-lefant](https://github.com/Paol0B/ha-lefant) by Paolo Bertinetti · Apache License 2.0</sub>
