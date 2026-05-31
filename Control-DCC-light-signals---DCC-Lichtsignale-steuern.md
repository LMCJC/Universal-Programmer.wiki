7.1 [Configure light-signals / Lichtsignale einstellen](https://github.com/LMCJC/Universal-Programmer/wiki/Configure-light-signals---Lichtsignale-einstellen)<br>

# 7 Use of the tool functions / Verwendung der Funktionen

## 7.1.1 Control DCC light-signals / DCC Lichtsignale steuern

**(EN)**<br>
Signal control using with DCC Licht-Signaldecoder 2.6.2 !<br>
We recommend exporting the signals in Rocrail so that no manual configuration is required.

**(DE)**<br>
Ansteuerung der Signale mit DCC Licht-Signaldecoder 2.6.2 !<br>
Es wird empfholen die Signale in Rocrail zu exportieren, damit keine manuelle Konfiguration erforderlich ist.

<img src="https://github.com/user-attachments/assets/935e8d95-6206-4d2f-bd88-afef4ae70c3d" alt="2signals_adr10_example" width="500"/>

| Position | Address 10 |
|----------|----------|
| red (Hp0) | 0 |
| green (Hp1) | 1 |

<br>
<img src="https://github.com/user-attachments/assets/2f845a6b-2e57-4fda-94f3-b7359f5e2874" alt="3signals_adr11_12_example" width="500"/>

| Position | Address 11 | Address 12 |
|----------|----------|----------|
| red (Hp0) | 0 | 0 | 
| green (Hp1) | 1 | 0 |
| yellow (Hp2) | 1 | 1 |

<br>
<img src="https://github.com/user-attachments/assets/8f97a468-2f58-4078-8d3a-927198929d89" alt="4signals_adr13_14_example" width="500"/>

| Position | Address 13 | Address 14 |
|----------|----------|----------|
| red (Hp0) | 0 | 0 | 
| green (Hp1) | 1 | 0 |
| yellow (Hp2) | 1 | 1 |
| white (Hp0+Sh1) | 0 | 1 |

<br>
<img src="https://github.com/user-attachments/assets/b326aef4-a0db-4e0a-9757-56ebf0d27984" alt="distant_signal_example" width="500"/>

| Position | Address 15 | Address 16 |
|----------|----------|----------|
| Vr0 (Hp0) | 0 | 0 | 
| Vr1 (Hp1) | 1 | 1 |
| Vr2 (Hp2) | 1 | 0 |
