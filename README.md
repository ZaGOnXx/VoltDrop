<div align="center">

<img src="icon-v3.svg" width="100" alt="VoltDrop logo">

# VoltDrop

**Marin el · DC-kalkylator · Offline-first**

Dimensionera kablar med koll på spänningsfall, effektförlust och temperatur.

[![Öppna appen](https://img.shields.io/badge/ÖPPNA_VOLTDROP-64e8c0?style=for-the-badge&logo=lightning&logoColor=0b1019)](https://zagonxx.github.io/VoltDrop/)

![Version](https://img.shields.io/badge/version-2.4-64e8c0?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-offline-193b3b?style=flat-square)
![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20Android%20%7C%20Web-334155?style=flat-square)
![Backend](https://img.shields.io/badge/backend-none-334155?style=flat-square)

</div>

---

## ⚡ Funktioner

| Beräkningar | Inställningar |
| :--- | :--- |
| Spänningsfall i volt och procent | Valfri DC-spänning, snabbval 12/24/48/96 V |
| Spänning vid lasten | Ström och total ledarlängd |
| Effektförlust och kabelresistans | Koppararea 0,5–240 mm² |
| Teoretisk minsta area och nästa standardarea | Temperatur −40 till +150 °C |
| Färgindikator för valt mål | Spänningsfallsmål 1–10 % |

Mobilanpassat mörkt gränssnitt, inbyggd guide till spänningsfallsmål, lokalt sparade inställningar och offlinefunktion. Inget konto krävs.

## 📱 Installation

**iPhone:** Öppna [VoltDrop](https://zagonxx.github.io/VoltDrop/) i Safari → Dela → Lägg till på hemskärmen.

**Android:** Öppna appen i Chrome → menyn → Installera app eller Lägg till på startskärmen.

Öppna appen online första gången och invänta att offlinefunktionen är redo.

## 🔧 Beräkningsmodell

Kopparledarens resistans temperaturkompenseras med referens vid 20 °C:

```text
R = 0,0175 × (1 + 0,00393 × (T − 20)) × L / A
ΔU = I × R
Spänningsfall (%) = 100 × ΔU / U
Effektförlust = I² × R
```

L är total ledarlängd (plus + minus) i meter, A är kabelarea i mm² och T är ledartemperatur i °C.

### Räkneexempel

12 V, 20 A, 10 m total ledarlängd, 10 mm² koppar, 20 °C:

| Resultat | Värde |
| :--- | ---: |
| Spänningsfall | 0,350 V |
| Spänningsfall i procent | 2,92 % |
| Spänning vid last | 11,65 V |
| Effektförlust | 7,00 W |
| Minsta teoretiska area vid 3 % | 9,72 mm² |

## 🛠 Teknik

```text
VoltDrop/
├── index.html            # Gränssnitt och beräkningslogik
├── manifest.webmanifest  # PWA-installation
├── sw.js                 # Offlinecache
├── icon-v3.svg           # Appikon
└── README.md             # Dokumentation
```

Vanilla HTML, CSS och JavaScript. Publiceras via GitHub Pages. Ingen byggprocess eller backend behövs.

## Säkerhet

VoltDrop är ett beräkningshjälpmedel, inte ett godkännande av en elinstallation. Kontrollera alltid strömtålighet, säkring, anslutningar, utrustningens krav och tillämpliga standarder.

## Feedback

[Rapportera ett problem eller föreslå en funktion](https://github.com/ZaGOnXx/VoltDrop/issues/new).

---

<div align="center">

**VoltDrop** · Utvecklad för praktiskt arbete med DC-system.

</div>
