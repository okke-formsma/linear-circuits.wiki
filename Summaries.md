# 1: Basics

Symbol | Quantity | Unit
-------|---|-----
Q | charge | Coulomb (C)
I | current | Ampere (A)
V or e | voltage | Volt (v)
w | energy | Joule (J)
P | power | Watt (W)
R | resistance | Ohm
C | capacitance | Farad (F)
L | inductance | Henry (H)

One coulomb is equal to a number of charged electrons.

Volt/Amperage/Power/Resistors
* I = dQ/dt = V/R (Current is flow of electrons over time)
* V = dW/dQ = RI (Voltage is the amount of energy per amount of electrons)
* P = dW/dt = dW/dQ * dQ/dt = V * I =  V^2/R = RI^2 (power is energy over time)
* R = V/I (Resistance is measured in voltage per current)

Capacitors
* C = Q/V (Charge in Farad is measured in coulomb per volt)
* I = C*(dV/dt) 

Inductors
* V = L(di/dt)
* I = 1/2 integral_t0^t v(k) + v(t0)

Power in reactive elements
* P_absorbed = dw/dt = vi
* P_supplied = -P_absorbed
* w(t) = integral_-oo^t P_absorbed(k)dk
* w(t) = 1/2*(Cv^2) for constant v (capacitors)
* w(t) = 1/2*(Li^2) for constant i (inductors)


# 2: Kirchhoffs Voltage and Current laws

Kirchhoffs voltage law (KVL): Sum(V_loop) = 0 (The sum of voltages in a loop is 0. Parallel elements have identical voltage)

Kirchhoffs current law (KCL): Sum(i_node) = 0 (The sum of current entering a node is 0. Series elements have identical current)

Series resistors: R_total = R_1 + R_2 in series

Parallel resistors: R_total = 1/Sum(1/R_x) in parallel = R_1*R_2/(R_1+R_2)
 
Voltage divider formula (series): v_n = (V_total * R_n) / Sum(R_n) (Voltage drops based on resistance ratios)

Current divider formula (parallel): i_n = I_total * Sum(R_total) / R_n (Current drops based on resistance ratios)

# 3: Mesh and Node analysis

## Mesh analysis 
Apply KVL on every loop in the to set up formulas in the form { R_1(I_1 - I_2) + R_2(I_1 - I_3) = 0v } and solve for unknowns. 

## Node analysis
1. Select ground node (if possible on - side of voltage source)
2. Assign node voltages to known nodes, variables to unknowns (V_1... V_n)
3. Do KCL for nodes with unknown voltages
4. Solve for unknowns

Formula when considering KCL with outgoing voltages is simpler than ingoing:

(V1-V2)/R1 + (V1-V3)/R3 + ... = 0

Create N formulas and solve for N unknowns.

# 4: Circuit transformations
## Thevenin equivalent circuits
Simplify unknown circuit to a circuit with 1 voltage source + 1 resistor in series
V_th = R_th + I_sc

V_th | Thevenin voltage | Open circuit across a-b and find V_ab = V_th
I_sc | Short-circuit current | short circuit across a-b and find current across ab.
R_th | Circuit resistance | short voltage sources, open circuit current sources, find Rth. No dependent sources allowed!

## Norton equivalent circuit
A circuit with a voltage source and series resistor is equivalent to a circuit with a current source and parallel resistor (use V=RI)

Use this to simplify circuits with multiple types of sources. Any linear circuit can be simplified to a Thevenin equivalent or Norton equivalent circuit.

## Linearity and superposition
* Linearity allows us to scale all voltage/current sources and measurements linearly (V'_anywhere = V_anywhere * a)
* Superposition allows to sum voltage/current sources:
 1. Zero all sources but one (open current sources, short-circuit voltage sources). Find output V_unknown_1.
 2. Repeat 1 for each source.
 3. V_unknown = Sum(V_unknown_n)

## Wye-delta transform
* Transform a /_\ configuration of resistors to a Y config. Formulas like R1 = (Rb*Rc)/(Ra+Rb+Rc)

## Wheatstone bridge
* Can be used to measure resistance (in e.g. soil or water) using very little power.
* Can be used to measure bending but canceling out lengthening by measuring on two sides.

# 5: Capacitors and Inductors
## Capacitors

* Capacitors store electric charge. The higher the voltage applied across the capacitor, the higher the stored charge. Take heed of maximum voltage for a capacitor. If a capacitor is stored to full capacity it will not allow more current through.
* Compare a capacitor with a membrane in a pipe that can only move so far, when the pressure (voltage) stops the stored water (charge) moves in the opposite direction.
* Capacitors are used e.g. as a filter to reduce electrical noise, or to only allow AC through

symbol | Quantity | Unit
-|-|-
C | capacitance | Farad (F)
Q | charge | Coulomb
V | voltage | volt

C = Q/V (Capacitance in Farad is measured in coulomb per volt)

Q = CV (Charge is equal to Capacitance times Voltage)

I = C*(dV/dt) 

v(t) = 1/C integral_t0^t i(t)dt + v(t0)


Capacitors in parallel: C_total = Sum(C_n) (similar to resistors in series).

Capacitors in series: C_total = 1/Sum(1/C_n) (similar to resistors in parallel)


# 6: Inductors
* Compare an inductor to a flywheel in the water analogy. https://www.youtube.com/watch?v=0e03xw_GVyE
* Inductors store energy in an electric field when current flows through. 
* They block AC and allow DC through (inv. of capacitor). 
* Used with capacitors to make tuned circuits for radio/tv

symbol | Quantity | Unit
-|-|-
L | inductance | Henry (H)
I | Current | Ampere (A)
V | Voltage | Volt (V)

V = L(di/dt)

I = 1/2 integral_t0^t v(k) + v(t0)

Inductors combine like resistors in series and parallel.

## Energy in reactive elements

* P_absorbed = vi
* P_supplied = -P_absorbed
* w(t) = integral_-oo^t P_absorbed(k)dk
* w(t) = 1/2*(Cv^2) for constant v
* w(t) = 1/2*(Li^2) for constant i

# 6.1: DC behavior of reactive elements
In steady state:
* Inductors behave like short circuits: voltage drop 0, current as normal
* Capacitors behave like open circuits: current 0, voltage drop as normal

Which is which? Look at the symbol in the schematic, the capacitor is already almost an open circuit.