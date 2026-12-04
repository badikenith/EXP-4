# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Badi kenith | **Reg. No.:** |26013887 |
|---|---|---|---|
| **Date:** |4/12/2026 | **Batch / Section:** |26ODJ166 |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter
<img width="1536" height="797" alt="image" src="https://github.com/user-attachments/assets/a17cbfe0-4c36-4c70-b72f-a405e0d8711f" />



**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1536" height="834" alt="image" src="https://github.com/user-attachments/assets/e7ef8834-259e-42e3-8b71-c9cd8e0217a3" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1487" height="853" alt="image" src="https://github.com/user-attachments/assets/86ddc43a-454e-4a82-bc80-b9acbff12182" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter
<img width="1494" height="965" alt="image" src="https://github.com/user-attachments/assets/424d846d-a6b8-4bf3-b5b9-cead7d1ae93c" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform
<img width="820" height="603" alt="Screenshot 2026-12-04 134643" src="https://github.com/user-attachments/assets/a2e8f75a-f1d6-4217-953f-a4b0b4e6de48" />

<img width="817" height="507" alt="Screenshot 2026-12-04 134716" src="https://github.com/user-attachments/assets/4196e596-f084-4c21-9b0d-da2fd37c18fa" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform
<img width="812" height="637" alt="Screenshot 2026-12-04 134748" src="https://github.com/user-attachments/assets/0e0a3295-8289-4e4e-943e-a98d83abd172" />

<img width="810" height="507" alt="Screenshot 2026-12-04 134807" src="https://github.com/user-attachments/assets/7814ad1f-bc10-4536-b607-e3046a45292f" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform
<img width="812" height="630" alt="Screenshot 2026-12-04 134847" src="https://github.com/user-attachments/assets/01d94f68-e0cf-4772-a7fc-a30f34595f87" />

<img width="818" height="502" alt="Screenshot 2026-12-04 134903" src="https://github.com/user-attachments/assets/1d491120-0814-4ad2-8360-d3db56c13043" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="812" height="608" alt="Screenshot 2026-12-04 134939" src="https://github.com/user-attachments/assets/034cca3a-749d-4a7a-b295-225feb3a3874" />
<img width="815" height="505" alt="Screenshot 2026-12-04 134954" src="https://github.com/user-attachments/assets/c726dac1-14fe-434e-8a6a-8159c3bf21fc" />



**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
