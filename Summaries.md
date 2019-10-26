# Basics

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

# Kirchhoffs Voltage and Current laws

Voltage law: Sum(V_loop) = 0 (The sum of voltages in a loop is 0. Parallel elements have identical voltage)

Current law: Sum(i_node) = 0 (The sum of current entering a node is 0. Series elements have identical current)

Series resistors: R_total = R_1 + R_2 in series

Parallel resistors: R_total = 1/Sum(1/R_x) in parallel = R_1*R_2/(R_1+R_2)
 
Voltage divider formula (series): v_n = (V_total * R_n) / Sum(R_n) (Voltage drops based on resistance ratios)

Current divider formula (parallel): i_n = I_total * Sum(R_total) / R_n (Current drops based on resistance ratios)