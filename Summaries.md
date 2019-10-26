# 1: Basics

Symbol | Quantity | Unit
-------|---|-----
Q | charge | Coulomb (C)
I | current | Ampere (A)
V or e | voltage | Volt (v)
w | energy | Joule (J)
P | power | Watt (W)
R | Resistance | Ohm

One coulomb is equal to a number of charged electrons.

I = dQ/dt (Current is flow of electrons over time)

V = dW/dQ (Voltage is the amount of energy per amount of electrons)
 
P = dW/dt = dW/dQ * dQ/dt = V * I (power is energy over time)

R = V/I or P = VI = V^2/R = RI^2 (Resistance limits voltage per current)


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
Sum(I_node) = 0A
For every unknown node:
(V1-V2)/R1 + (V1-V3)/R3 + ... = 0
Solve for unknowns.

