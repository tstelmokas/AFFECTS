# Valence – apšvietimo valdymas pagal Valence ir širdies ritmą

Konfigūracijos srauto rinkinys, skirtas valdyti DMX apšvietimo scenas pagal emocinės valentingumo (Valence) reikšmę. Valence reikšmė svyruoja nuo **-1.0** (labai neigiama) iki **+1.0** (labai teigiama) ir susieja emocinę būseną su konkrečia apšvietimo scena.

---

## Apžvalga

Flow'as priima valentingumo reikšmę iš sensoriaus, klasifikuoja ją į vieną iš **11 žingsnių** (po 0.1 žingsnį) neigiamoje srityje ir teigiamoje srityje bei aktyvuoja atitinkamą DMX apšvietimo sceną. Taip pat stebi „idle / no data" būseną ir išjungia visus šviesos efektus, kai nėra duomenų.

---

## Funkcionalumas

### 1. Valentingumo zonų klasifikavimas (VAL1–VAL11)

- Priima valentingumo reikšmę iš srauto (per `delay` mazgą – 3 žinutės per 3 sekundes).
- Pagrindinė funkcija skirsto reikšmę į 11 intervalų:

| Intervalas | Scena | Entity ID |
|---|---|---|
| −1.0 ≤ VAL < −0.9 | VAL1 | `scene.dmx2_val1_0_10_0_9` |
| −0.9 ≤ VAL < −0.8 | VAL2 | `scene.dmx2_val1_0_9_0_8` |
| −0.8 ≤ VAL < −0.7 | VAL3 | `scene.dmx2_val1_0_8_0_7` |
| −0.7 ≤ VAL < −0.6 | VAL4 | `scene.dmx2_val1_0_7_0_6` |
| −0.6 ≤ VAL < −0.5 | VAL5 | `scene.dmx2_val1_0_6_0_5` |
| −0.5 ≤ VAL < −0.4 | VAL6 | `scene.dmx2_val1_0_5_0_4` |
| −0.4 ≤ VAL < −0.3 | VAL7 | `scene.dmx2_val1_0_4_0_3` |
| −0.3 ≤ VAL < −0.2 | VAL8 | `scene.dmx2_val1_0_3_0_2` |
| −0.2 ≤ VAL < −0.1 | VAL9 | `scene.dmx2_val1_0_2_0_1` |
| −0.1 ≤ VAL ≤  0.0 | VAL10 | `scene.dmx2_val1_0_1_0_0` |
| VAL > 0.0 | VAL11 | `scene.dmx2_val1_0_0_0_1` |

Teigiamos reikšmės aktyvuoja VAL11–VAL20 scenas (`scene.dmx2_val1_0_0_0_1` … `scene.dmx2_val1_0_9_1_0`), sudarydamos pilną 0.1 žingsnio gradientą per visą −1.0 … +1.0 diapazoną.

### 2. Idle / No Data stebėjimas

- Stebi `sensor.arousal_2_idle_no_data` sensoriaus būseną.
- Kai sensorius grąžina `1` (nėra duomenų) → aktyvuojama scena `scene.dmx2_val1_all_off` (visas apšvietimas išjungiamas).
- Kai sensorius grąžina `0` → nesiimama jokių veiksmų.

---

## Reikalavimai

- [Node-RED](https://nodered.org/) 
- Įranga su sukonfigūruotais šiais objektais:

| Tipas | Entity ID | Aprašymas |
|---|---|---|
| `sensor` | `arousal_2_idle_no_data` | Duomenų nebuvimo indikatorius (0/1) |
| `scene` | `scene.dmx2_val1_0_10_0_9` … `scene.dmx2_val1_0_9_1_0` | DMX apšvietimo scenos kiekvienam valentingumo žingsniui |
| `scene` | `scene.dmx2_val1_all_off` | Visų šviesos efektų išjungimas |

> **Pastaba:** Valentingumo reikšmė į flow'ą turi patekti kaip skaitinė (`msg.payload`) reikšmė diapazone nuo −1.0 iki +1.0. Šaltinis (sensorius ar kitas flow'as) turi būti prijungtas prie `delay` mazgo įėjimo.

---

## Diegimas

1. Atsisiųskite `Valence_flows.json` failą.
2. Node-RED sąsajoje eikite į **☰ → Import**.
3. Pasirinkite failą arba įklijuokite JSON turinį.
4. Paspauskite **Import**.
5. Įsitikinkite, kad visos DMX scenos sukurtos Jūsų sistemoje.
7. Prijunkite valentingumo reikšmės šaltinį prie `delay` mazgo įėjimo.
8. Paspauskite **Deploy**.

---

## Srauto schema

```
[Valentingumo šaltinis (−1.0 … +1.0)]
    → [delay: 3/3s]
        ├─ [Zonų funkcija (11 išėjimų)]
        │       ├─ VAL1  (−1.0 … −0.9) → scene.dmx2_val1_0_10_0_9
        │       ├─ VAL2  (−0.9 … −0.8) → scene.dmx2_val1_0_9_0_8
        │       ├─ VAL3  (−0.8 … −0.7) → scene.dmx2_val1_0_8_0_7
        │       ├─ ...
        │       ├─ VAL10 (−0.1 …  0.0) → scene.dmx2_val1_0_1_0_0
        │       └─ VAL11 (> 0.0)        → scene.dmx2_val1_0_0_0_1 … VAL20
        └─ [Teigiamos reikšmės funkcija]
                └─ VAL11–VAL20 → scene.dmx2_val1_0_0_0_1 … scene.dmx2_val1_0_9_1_0

[sensor.arousal_2_idle_no_data]
    → [switch: = "1"] → scene.dmx2_val1_all_off
```

---

## Ryšys su Arousal flow'u

Šis flow'as veikia kartu su **Arousal** flow'u. Rekomenduojama abu įkelti į tą patį Node-RED projektą:

| Flow'as | Valdomas parametras | Efektas |
|---|---|---|
| Arousal | Širdies ritmas (BPM) | Zonų boolean'ai + kvapo purkštukai |
| Valence | Emocinis valentingumas (−1 … +1) | DMX apšvietimo scenos |

---

## Licencija

MIT
