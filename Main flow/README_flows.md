# Heart Rate Zones – HVAC ir apšvietimas

Konfigūracijos srauto rinkinys, skirtas širdies ritmo zonų stebėjimui ir automatiniam įrenginių valdymui pagal fiziologinę būseną. Flow'as klasifikuoja BPM reikšmę į **5 konfigūruojamas zonas**, valdo apšvietimo scenas, oro valymo įranga, ventiliatorių, HVAC ir kitus įrenginius.

---

## Apžvalga

Šis flow'as yra pagrindinis sistemos valdymo centras, skirtas realaus laiko fiziologiniams duomenims apdoroti. Jis priima širdies ritmo duomenis iš nešiojamo sensoriaus, skirsto BPM į zonas ir atitinkamai keičia aplinkos parametrus – apšvietimą, HVAC ir kitus įrenginius.

---

## Funkcionalumas

### 1. BPM zonų klasifikavimas (5 zonos)

- Stebi `sensor.heart_rate` sensoriaus pasikeitimus realiuoju laiku.
- Zonų ribos konfigūruojamos `input_number` kintamuosius (nereikia keisti kodo).
- Pagrindinė funkcija „BPM diapazonas" skirsto BPM į 6 išėjimus:

| Zona | Min | Max | Entity ID |
|---|---|---|---|
| HRZ 1 | `input_number.hr_zona_1_min` | `input_number.hr_zona_1_max` | `input_boolean.hr_zona_1` |
| HRZ 2 | `input_number.hr_zona_2_min` | `input_number.hr_zona_2_max` | `input_boolean.hr_zona_2` |
| HRZ 3 | `input_number.hr_zona_3_min` | `input_number.hr_zona_3_max` | `input_boolean.hr_zona_3` |
| HRZ 4 | `input_number.hr_zona_4_min` | `input_number.hr_zona_4_max` | `input_boolean.hr_zona_4` |
| HRZ 5 | `input_number.hr_zona_5_min` | `input_number.hr_zona_5_max` | `input_boolean.hr_zona_5` |
| Out of range | – | – | `input_boolean.hr_out_of_range` |

### 2. Zonų ribų stebėjimas

- Kiekviena zona turi atskirus `server-state-changed` mazgus, kurie reaguoja į `input_number` reikšmių pasikeitimus.
- Tai leidžia dinamiškai keisti zonų ribas be flow'o perkrovimo.

### 3. Apšvietimo scenų valdymas

- Kiekvienai širdies ritmo zonai priskirta atskira apšvietimo scena.
- Scenos aktyvuojamos per `api-call-service` mazgus (`scene.turn_on`).
- Apima DMX ir Zigbee apšvietimo valdymą.

### 4. Oro valytuvo ventiliatoriaus valdymas

- Pagal širdies ritmo zoną automatiškai keičiamas ventiliatoriaus greitis (`fan.xfan`):

| Sąlyga | Ventiliatoriaus greitis |
|---|---|
| Maža zona | 0% (išjungtas) + Auto režimas |
| Vidutinė zona | 33% (1 greitis) |
| Aukšta zona | 66% (2 greitis) |
| Labai aukšta zona | 100% (3 greitis) |

- Taip pat valdoma `light.xlight` lempa, signalas (ON/OFF).

### 5. Papildoma logika

- RR intervalų apdorojimas (600–900 ms diapazonai) apšvietimo scenų valdymui.
- Kelis šaltinius suliejanti logika per `join` mazgus.

---

## Reikalavimai

- [Node-RED](https://nodered.org/) 
- Įranga su sukonfigūruotais šiais objektais:

| Tipas | Entity ID | Aprašymas |
|---|---|---|
| `sensor` | `sensor.heart_rate` | Širdies ritmo sensorius (BPM) |
| `input_number` | `hr_zona_1_min` … `hr_zona_5_max` | Zonų ribos (po min/max kiekvienai) |
| `input_boolean` | `hr_zona_1` … `hr_zona_5` | Aktyvios zonos indikatoriai |
| `input_boolean` | `hr_out_of_range` | BPM už zonų ribų |
| `fan` | `fan.xlight` | Oro valytuvas / ventiliatorius |
| `light` | `light.xlight` | Ventiliatoriaus indikatorinė lempa |
| `scene` | Pagal konfigūraciją | Apšvietimo scenos kiekvienai zonai |

---

## Diegimas

1. Atsisiųskite `flows.json` failą.
2. Node-RED sąsajoje eikite į **☰ → Import**.
3. Pasirinkite failą arba įklijuokite JSON turinį.
4. Paspauskite **Import**.
5. Įsitikinkite, kad visi `input_number` ir `input_boolean` objektai egzistuoja Jūsų sistemoje.
6. Paspauskite **Deploy**.

---

## Srauto schema

```
[sensor.heart_rate]
    → [BPM diapazonas funkcija (6 išėjimai)]
        ├─ HRZ 1 → [switch] → apšvietimo scena + ventiliatorius OFF
        ├─ HRZ 2 → [switch] → apšvietimo scena + ventiliatorius 33%
        ├─ HRZ 3 → [switch] → apšvietimo scena + ventiliatorius 66%
        ├─ HRZ 4 → [switch] → apšvietimo scena + ventiliatorius 100%
        ├─ HRZ 5 → [switch] → apšvietimo scena + ventiliatorius 100%
        └─ Out of range → [switch] → out of range boolean

[input_number.hr_zona_X_min/max]
    → stebėjimas → dinaminis zonų ribų atnaujinimas

[RR intervalų sensorius]
    → [600–900ms zonos] → papildomos apšvietimo scenos
```

---

## Ryšys su kitais flow'ais

Ši sistema veikia kartu su **Arousal** ir **Valence** flow'ais kaip integruota emocinės-fiziologinės būsenos stebėjimo sistema:

| Flow'as | Failas | Valdomas parametras | Efektas |
|---|---|---|---|
| **Heart Rate Zones** | `flows.json` | Širdies ritmo zonos (BPM) | Apšvietimas + ventiliatorius |
| **Arousal** | `Arousal_flows.json` | Susijaudinimo lygis (BPM) | Zonų boolean'ai + kvapo purkštukai |
| **Valence** | `Valence_flows.json` | Emocinis valentingumas (−1 … +1) | DMX apšvietimo scenos |

---

## Licencija

MIT
