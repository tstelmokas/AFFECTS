# Arousal – šviesų ir kvapų valdymas pagal Arousal

Konfigūracijos srauto rinkinys, skirtas stebėti fiziologinį susijaudinimo (arousal) lygį pagal širdies ritmo duomenis ir valdyti įrenginius priklausomai nuo aktyvios zonos.

---

## Apžvalga

Šis flow'as gauna širdies ritmo (BPM) duomenis iš sensoriaus, priskiria juos vienai iš trijų konfigūruojamų zonų ir atitinkamai įjungia/išjungia `input_boolean` kintamuosius. Be to, yra atskira logika kvapo valdymui pagal arousal lygį ir Y sensoriaus reikšmę.

---

## Funkcionalumas

### 1. BPM zonų klasifikavimas

- Stebi `sensor.arousal_vidurkis` būsenos pasikeitimus.
- Gautą BPM reikšmę filtruoja per `delay` mazgą (3 žinutės per 5 sekundes).
- Pagrindinė funkcija lygina BPM su trimis konfigūruojamomis zonomis:
  - **Zona 1** – `input_number.ar_1_min` … `input_number.ar_1_max`
  - **Zona 2** – `input_number.ar_2_min` … `input_number.ar_2_max`
  - **Zona 3** – `input_number.ar_3_min` … `input_number.ar_3_max`
  - **Out of range** – jei BPM nepatenka į nė vieną zoną
- Kiekvienam išėjimui priskiria `true`/`false` reikšmę, kurią switch mazgas paverčia `input_boolean` įjungimo/išjungimo komandomis:
  - `input_boolean.arousal_zona_1_in`
  - `input_boolean.arousal_zona_2_in`
  - `input_boolean.arousal_zona_3_in`
  - `input_boolean.arousal_out_of_range_in`

### 2. Kvapo valdymas (Arousal Zone 1 + Y sensorius)

- Stebi `input_number.y_sensorius` reikšmės pasikeitimus.
- Skaičiuoja normalizuotą `AR1US1` reikšmę (Y sensoriaus pozicija Zona 1 ribose).
- Patikrina, ar įjungtas `input_boolean.kvapas_valdymas` (kvapo valdymo leidimas).
- Pagal `AR1US1` reikšmę ir kvapo valdymo būseną aktyvuoja vieną iš 4 purkštukų:
  - **1P** (`input_boolean.1_purkstuko_aktyvacija`) – AR1US1 < 0.25
  - **2P** (`input_boolean.2_purkstuko_aktyvacija`) – AR1US1 0.25–0.49
  - **3P** (`input_boolean.3_purkstuko_aktyvacija`) – AR1US1 0.50–0.69
  - **4P** (`input_boolean.4_purkstuko_aktyvacija`) – AR1US1 0.70–1.00
  - **Joks purkštukas** – jei kvapo valdymas išjungtas arba reikšmė už ribų

---

## Reikalavimai

- [Node-RED](https://nodered.org/) 
- Įranga su sukonfigūruotais šiais objektais:

| Tipas | Entity ID | Aprašymas |
|---|---|---|
| `input_number` | `ar_1_min`, `ar_1_max` | Zona 1 ribos (BPM) |
| `input_number` | `ar_2_min`, `ar_2_max` | Zona 2 ribos (BPM) |
| `input_number` | `ar_3_min`, `ar_3_max` | Zona 3 ribos (BPM) |
| `input_number` | `y_sensorius` | Y sensoriaus reikšmė |
| `sensor` | `arousal_vidurkis` | Vidutinis širdies ritmas |
| `input_boolean` | `arousal_zona_1_in` | Zona 1 aktyvumo būsena |
| `input_boolean` | `arousal_zona_2_in` | Zona 2 aktyvumo būsena |
| `input_boolean` | `arousal_zona_3_in` | Zona 3 aktyvumo būsena |
| `input_boolean` | `arousal_out_of_range_in` | BPM už zonų ribų |
| `input_boolean` | `kvapas_valdymas` | Kvapo valdymo leidimas |
| `input_boolean` | `1_purkstuko_aktyvacija` … `4_purkstuko_aktyvacija` | Purkštukų valdymas |

---

## Diegimas

1. Atsisiųskite `Arousal_flows.json` failą.
2. Node-RED sąsajoje eikite į **☰ → Import**.
3. Pasirinkite failą arba įklijuokite JSON turinį.
4. Paspauskite **Import**.
5. Įsitikinkite, kad visi `input_number` ir `input_boolean` objektai egzistuoja Jūsų sistemoje.
6. Paspauskite **Deploy**.

---

## Srauto schema

```
[sensor.arousal_vidurkis] 
    → [delay: 3/5s] 
    → [Zona funkcija] 
        ├─ Zona 1 → [switch] → input_boolean.arousal_zona_1_in ON/OFF
        ├─ Zona 2 → [switch] → input_boolean.arousal_zona_2_in ON/OFF
        ├─ Zona 3 → [switch] → input_boolean.arousal_zona_3_in ON/OFF
        └─ Out of range → [switch] → input_boolean.arousal_out_of_range_in ON/OFF

[input_number.y_sensorius]
    → [AR1US1 skaičiavimas + kvapas_valdymas]
        ├─ AR1US1 < 0.25 → 1P ON, 2-4P OFF
        ├─ AR1US1 0.25–0.49 → 2P ON, kiti OFF
        ├─ AR1US1 0.50–0.69 → 3P ON, kiti OFF
        ├─ AR1US1 0.70–1.00 + kvapas ON → 4P ON, kiti OFF
        └─ Kita → visi purkštukai OFF
```

---

## Licencija

MIT
