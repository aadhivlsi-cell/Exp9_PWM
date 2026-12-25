23EVC31    /    EXPERIMENT 9    /    MINI PROJECT
PWM LED DIMMER

Open in eSim on Windows

1. Use Extract All and keep the folder name Exp9_PWM.
2. In eSim, choose Open Project. Select the folder containing Exp9_PWM.proj.
   Click Exp9_PWM in the project list.
3. Click Simulation below KiNg. Skip KiNg on this first run. The project
   already includes the converted circuit and the three device models.
4. Plot ctrl and tri together. Plot pwm and sense separately using the
   same 0 to 5 ms time axis. Use a 0 to 0.10 V vertical scale for sense.
   The sense voltage reaches about 89 mV when the LED is on.
5. Compare the plots with Exp9_Results.pdf. It shows the current in mA
   on the last plot. Multiply the sense voltage in volts by 100.

Aim

Control the mean current of an LED by changing the duty cycle of a
1 kHz pulse train. The manual lists Experiment 9 as a mini project and
leaves the topic open. The PWM circuit and values are a proposed design.

What to show in the lab

V1 (ctrl) steps through 0.5, 1.5, 2.5, 3.5 and 4.5 V. Each level lasts
one 1 ms cycle, with a 1 us transition to the next level. V2 (tri)
generates a 0 to 5 V triangle. V3 provides the 5 V supply.

U1 compares the inputs. If ctrl exceeds tri, the PWM signal is high,
turning Q1 on. Current then flows from the supply through R1 (330 ohms),
D1, Q1 and R3 (10 ohms) to ground. R2 (100 ohms) is in series with
the gate. R4 (100 kilohms) pulls the gate down.

Read a pulse width between the two crossings of 2.5 V on pwm.
The period of the triangle is 1 ms, or 1000 microseconds.

  Duty cycle (%) = 100 x on-time / period
  Ideal duty (%) = 100 x control voltage / 5 V
  LED current (mA) = 1000 x sense voltage (V) / 10

At 2.5 V, the central pulse is high for 500 us. The duty cycle is 50%.
The on-state current is about 8.91 mA and the cycle mean is 4.46 mA.
Mean current increases as the pulses widen. The models cover electrical
behavior only. The simulation does not measure luminous intensity.

The PDF and Observations.csv use trapezoidal integration over each
complete 1 ms period, accounting for nonuniform simulation time steps.
Waveforms.csv includes the underlying samples and calculated LED current.
These are saved results of this run. They stay unchanged after edits.

Only if editing the design or converting it again

  KiNg > Analysis > Transient
    Start Time       0   sec
    Step Time        1   us
    Stop Time        5   ms

  Check the units and values above if TSTEP appears. The time step
  must be positive. The source details should load from the saved XML.
  If needed, paste the following time and voltage pairs into the two
  PWL fields. Use one line per source.

  V1 (ctrl)
  0 0.5 999u 0.5 1m 1.5 1999u 1.5 2m 2.5 2999u 2.5 3m 3.5 3999u 3.5 4m 4.5 5m 4.5

  V2 (tri)
  0 5 0.5m 0 1m 5 1.5m 0 2m 5 2.5m 0 3m 5 3.5m 0 4m 5 4.5m 0 5m 5

  V3 is fixed at 5 V.

  If prompted, select these subcircuit folders inside Exp9_PWM.
    xu1    pwm_cmp     5-pin comparator
    xd1    led_red     generic red LED
    xq1    led_fet     Level 1 NMOS

  Select Convert, then Simulation. Conversion can reset the prepared
  solver options. A new extraction restores the supplied design.

Files

  Exp9_PWM.kicad_sch         Editable schematic
  DimmerLib.kicad_sym        Local symbol library
  Exp9_PWM.cir               eSim netlist
  Exp9_PWM.cir.out           Ready-to-run Ngspice circuit
  Exp9_PWM_Previous_Values.xml   Conversion settings
  Exp9_Results.pdf           A4 diagram, waveforms and observations
  Observations.csv           Five measured operating points
  Waveforms.csv              Time, voltage and LED current samples

Verification

KiCad electrical checks, the eSim netlister and the eSim plot reader
were run in the project workspace. Source and timing settings were
checked with eSim's converter modules using PyQt5 compatibility imports.
Ngspice 44.2 ran the transient simulation. The models are generic
teaching models. The Windows desktop was not accessed.
