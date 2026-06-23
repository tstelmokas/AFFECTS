# AFFECTS - apšvietimo, kvapų, HVAC ir kitos įrangos valdymo posistemė.

Konfigūracijos srauto rinkinys, skirtas realaus laiko fiziologinių duomenų pagrindu automatiškai valdyti aplinką – apšvietimą, kvapus ir HVAC. Sistema skaito širdies ritmo bei emocinės būsenos duomenis iš sensorių ir į juos reaguoja keisdama fizinės erdvės parametrus.

---

## Sistemos schema

```
[AFFECTS - lights, HVAC, smells]
        │
        ├──▶ heart-rate-zones/   →  apšvietimas + ventiliatorius + HVAC
        │
        ├──▶ arousal/            →  susijaudinimo zonos + kvapo purkštukai
        │
        └──▶ valence/            →  DMX apšvietimo scenos pagal emocinę valentiką
```

---

## Projekto struktūra

```
📁 AFFECTS - lights, HVAC, smells/
│
├── 📁 heart-rate-zones/
│   ├── flows.json
│   └── README.md
│
├── 📁 arousal/
│   ├── Arousal_flows.json
│   └── README.md
│
├── 📁 valence/
│   ├── Valence_flows.json
│   └── README.md
│
└── README.md  ←  esate čia
```

---

## apžvalga

### 🫀 [Heart Rate Zones](./heart-rate-zones/)
Klasifikuoja širdies ritmo (BPM) reikšmę į **5 konfigūruojamas zonas** ir pagal aktyvią zoną valdo:
- apšvietimo scenas (DMX + Zigbee)
- oro valytuvo ventiliatoriaus greitį (0% / 33% / 66% / 100%)
- HVAC įrenginius

Zonų ribos konfigūruojamos – kodo keisti nereikia.

---

### ⚡ [Arousal](./arousal/)
Stebi susijaudinimo lygį pagal Arousal vidurkį (`sensor.arousal_vidurkis`) ir valdo:
- **3 arousal zonas** – aktyvuoja atitinkamus `input_boolean` kintamuosius
- **4 kvapo purkštukus** – pagal normalizuotą Y sensoriaus poziciją Zonos 1 ribose

Kvapo intensyvumas automatiškai prisitaiko prie susijaudinimo lygio.

---

### 🎨 [Valence](./valence/)
Priima emocinį valentingumą (**−1.0 … +1.0**) ir aktyvuoja atitinkamą iš **20 DMX apšvietimo scenų** (0.1 žingsnio tikslumu). Taip pat stebi duomenų nebuvimo būseną ir automatiškai išjungia apšvietimą.

---

## Reikalavimai

- [Node-RED](https://nodered.org/) 
- Home Assistant (HA OS arba supervised)
- Širdies ritmo, Valnece, Arousal sensoriai
- Įranga palaikanti atitinkamus duomenų taškus
- DMX valdiklis (Valence flow'ui)
- Oro valytuvas su `fan` integracija (Heart Rate Zones flow'ui)
- Kvapo purkštukai su `input_boolean` valdymu (Arousal flow'ui)

---

## Diegimas

Kiekvienas flow'as diegiamas nepriklausomai. Išsamios instrukcijos kiekviename aplanke:

1. Atidarykite norimo flow'o aplanką
2. Perskaitykite `README.md`
3. Importuokite `.json` failą į Node-RED (**☰ → Import**)
4. Sukurkite reikalingus (valdymo ir duomenų šaltinių) objektus
5. Paspauskite **Deploy**

> Visi trys flow'ai gali veikti vienu metu tame pačiame Node-RED projekte.

---

## Licencija

MIT
