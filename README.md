# PWM LED dimmer in eSim

**23EVC31 · Mixed Signal IC Laboratory · Experiment 9** · [All 7 eSim projects and results](https://github.com/aadhivlsi-cell/Exp3_ADC/blob/main/eSim-Mixed-Signal-IC-Lab.md)

A comparator converts a control voltage and a 1 kHz triangular carrier into pulses that switch an NMOS LED driver.

[Download project ZIP](https://github.com/aadhivlsi-cell/Exp9_PWM/archive/refs/heads/main.zip) · [Circuit, waveforms and results](Exp9_Results.pdf) · [Simulation data](Waveforms.csv)

## Run the simulation

1. Extract the ZIP. Rename the folder containing `Exp9_PWM.proj` to `Exp9_PWM` so the folder and project names match.
2. In FOSSEE eSim, choose **Open Project** and select that folder.
3. Select the project in the sidebar and click **Simulation**. The Ngspice netlist is ready, so skip KiNg for the first run.
4. Select `ctrl`, `tri`, `pwm`, `sense` and click **Plot**.

Multiply the sense voltage in volts by 100 to obtain LED current in mA. The duty cycle increases from 10% to 90%.

[Editable KiCad schematic](Exp9_PWM.kicad_sch) · [Ngspice netlist](Exp9_PWM.cir.out) · [Setup and model notes](README.txt)

## More eSim experiments

- 3 · [2-bit flash ADC](https://github.com/aadhivlsi-cell/Exp3_ADC)
- 4 · [4-bit binary-weighted DAC](https://github.com/aadhivlsi-cell/Exp4_DAC)
- 5 · [LM741 voltage follower](https://github.com/aadhivlsi-cell/Exp5_LM741)
- 6 · [Non-inverting Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt)
- 7 · [Sample and hold circuit](https://github.com/aadhivlsi-cell/Exp7_SampleHold)
- 8 · [Waveform sampling and reconstruction](https://github.com/aadhivlsi-cell/Exp8_Sampling)
