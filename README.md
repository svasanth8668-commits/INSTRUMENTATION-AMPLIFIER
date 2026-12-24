# INSTRUMENTATION-AMPLIFIER
# AIM:
To construct and test the CMRR of an instrumentation amplifier using op-amp IC741.
# APPARATUS REQUIRED:
| S.No | Name of the Apparatus        | Range        | Quantity   |
|------|-----------------------------|-------------|------------|
| 1    | Function Generator          | 3 MHz       | 1          |
| 2    | DSO                         | 30 MHz      | 1          |
| 3    | Dual RPS                    | (0 – 30) V  | 2          |
| 4    | Op-Amp (µA741)              | —           | 3          |
| 5    | Bread Board                 | —           | 1          |
| 6    | Resistors (1K, 10K, 2.2K)   | —           | 1, 4, 2    |
| 7    | Connecting wires and probes | As required | —          |

# THEORY:

An instrumentation amplifier is the intermediate stage of a instrumentation system. The signal source of the instrumentation amplifier is the output of the transducer. Many transducers output do not have the ability or sufficient strength to drive the next following stages. Therefore, instrumentation amplifiers are used to amplify the low-level output signal of the transducer so that it can drive the following stages such as indicator or displays.
The major requirements of a instrumentation amplifier are precise, low-level signal amplification where low-noise, low thermal and time drifts, high input resistance & accurate closed-loop gain, low power consumption, high CMRR & high slew rate for superior performance.
The output of Instumentation amplifier is given by
Vo = RF/R1[1+ 2R’/R][V2-V1]

# CIRCUIT DIAGRAM :
<img width="1006" height="688" alt="image" src="https://github.com/user-attachments/assets/2e2a1028-ab0b-48d9-b679-362c29486953" />

# TABULATION:
| S.No | V1 (Volts) | V2 (Volts) | Vo = (Rf/R1)[1 + (2R’/R)] (V2 − V1) (Theoretical) | Vo (Practical) |
|------|------------|------------|---------------------------------------------------|----------------|
| 1    |     1      |    0.5     |                       2.70                        |     2.63       |
| 2    |     2      |     1      |                       5.24                        |     5.01       |
| 3    |     3      |    1.5     |                       8.10                        |     7.60       |
# MODEL GRAPH:

<img width="678" height="334" alt="image" src="https://github.com/user-attachments/assets/137f0429-9132-4da7-8832-c19c000f1db8" />

# PRACTICAL GRAPH:
<img width="1352" height="1600" alt="image" src="https://github.com/user-attachments/assets/60ca8745-2ba1-4583-8598-ef8864cedbe0" />


# PROCEDURE:

1.	Select the entire resistor with the same value. Let R be the gain varying resistor with different values of resistance for simplicity let R be a constant value.
2.	Connect the circuit as shown in the circuit diagram.
3.  + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
4.	Give the input V1 and V2 to the non-inverting terminals of first & second op-amp respectively.
5.	By varying the value of RG, measure the output voltage for common mode and differential mode operation. Since RG is selected as constant value, provide different input value of V1 and V2.
6.	Check the theoretical value with the experimental value.
7.	The output voltage is obtained in the Multimeter and the input and output voltage waveforms are plotted in a graph sheet.

## SIMULATED OUTPUT ##
<img width="1600" height="848" alt="image" src="https://github.com/user-attachments/assets/f83fdad9-2071-4787-82c6-b97dfeb9c974" />


  # RESULT:
Thus an instrumentation amplifier was constructed and  tested using op-amp IC 741.


