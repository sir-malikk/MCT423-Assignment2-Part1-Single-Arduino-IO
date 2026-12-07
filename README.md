# MCT 423 — Single-Arduino Digital I/O Control System (Part 1)

**Author:** Abdulhaleem Muawiya (`U23MTE1009`)  
**Course:** MCT 423 — Input/Output Control  
**Institution:** Air Force Institute of Technology (AFIT), Kaduna  

## Overview
A single-microcontroller digital I/O control system built around the **Arduino Uno R3 (ATmega328P)** and verified in **Proteus 8 Professional**. Four active-low tactile push-buttons (`INPUT_PULLUP` on D6–D9) control four current-limited indicator LEDs (220 Ω series resistors on D2–D5).

## Control Logic
| Input Trigger | Pin | Active LEDs | Mode |
| :--- | :--- | :--- | :--- |
| `btnM == LOW` | D6 | D1, D2, D3, D4 | Master All-ON Override |
| `btnL == LOW` | D7 | D2 (Yellow), D4 (White) | Alternating Bank A |
| `btnR == LOW` | D8 | D1 (Blue), D3 (Red) | Alternating Bank B |
| `btnS == LOW` / Idle | D9 | None | System Reset / All-OFF |
