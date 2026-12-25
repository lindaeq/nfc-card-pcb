# nfc business card pcb
<img width="413" height="364" alt="image" src="https://github.com/user-attachments/assets/129ae936-44a8-461b-a9b4-37288c4c5eac" />
<img width="447" height="405" alt="image" src="https://github.com/user-attachments/assets/bb38ec3f-3bc0-44dd-ad4f-8f5c152568ad" />
<img width="347" height="275" alt="image" src="https://github.com/user-attachments/assets/f7a7684c-aec5-4f96-a74e-c0a349f58365" />

## overview
this is a custom pcb interactive NFC business card that powers an onboard LED (`D1`) wirelessly when tapped against an NFC-enabled smartphone or reader. i placed the NFC transceiver IC (`U1`), LED (`D1`), current-limiting resistor (`R1`), and tuning capacitor (`C1`) outside the main spiral antenna loop (`AE1`) so the components would not interfere with the magnetic field or detune the antenna. i also added a custom cat graphic on the silkscreen layer to personalize the card and used a two-layer routing strategy with vias so signal traces could cross cleanly without disrupting the antenna coil.

## bom & manufacturing cost
* **pcb fabrication (JLCPCB):** $2.00 USD for 5 boards (excluding shipping)
* **components:**
  * `U1` — NFC Transceiver IC
  * `D1` — SMD LED
  * `R1` — 47 Ω Resistor
  * `C1` — 220 nF Capacitor
  * `AE1` — Onboard PCB Spiral NFC Antenna

*(full component details are included in [`bom.csv`](./production/bom.csv)).*
