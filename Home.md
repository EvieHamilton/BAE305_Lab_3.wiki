# Lab 3 – For Good Measure: Basic Circuits

By: Evie Hamilton and Cami Morgan

Submitted February 16th, 2026

# Introduction

The goal of this lab is to

# Materials


# Methods

Task: Measure and verify the resistance of various resistors

Assembly: 

Tests: 

# Results

Task: Learn soldering techniques by building simple soldered circuit

Measured resistance of the soldered series circuit = 8.17 kΩ 

**Table 1. Voltage Drops Across Resistors in Series Circuit**
| Resistor | Voltage |
| -- | -- |
| 1 kΩ Resistor | 1.22 V |
| 2.2 kΩ Resistor | 2.66 V |
| 5.1 kΩ Resistor | 6.11 V |

**Table 2. Current of Series Circuit**
| Current | 1.23 mA |
| -- | -- |

Task: Verifying Kirchhoff's Current Law

**Table 3. Measured Currents**
| Current Label | Measured Value |
| -- | -- |
| I<sub>1 | 1.78 mA |
| I<sub>2/3 | 0.17 mA |
| I<sub>4 | 0.01 mA |
| I<sub>5</sub>/I<sub>L | 1.7 mA |

Task: Verifying Kirchhoff's Voltage Law

**Table 4. Voltage Comparison**
| Voltage | Measured Magnitude | Calculated Voltages |
| -- | -- | -- |
| V<sub>1 | 8.50 V | (1.78 mA)(4.7 kΩ) =8.366 V |
| V<sub>2 | 3.504 V | (0.17 mA)(21.8 kΩ) =3.706 V |
| V<sub>3 | 3.506 V | (0.017 mA)(220 kΩ) =3.74 V |
| V<sub>4 | 3.505 V | (1.7 mA)(2.2 kΩ) =3.74 V |

Task: Verify Thevenin and Norton Theorems 

**Table 5. Thevenin-Norton Equivalents**
Variable | Measured | Calculated
-- | -- | --
V<sub>TH | 9.69 V | 12 V – 2.3 V =9.7 V
I<sub>N | 2.51 mA | (12 V)/( 4.7 kΩ) =2.55 mA
R<sub>TH</sub>/R<sub>N | 25.11 kΩ | (((6.8 kΩ +15 kΩ)(220 kΩ)) / (6.8 kΩ +15 kΩ +220 kΩ)) + 4.7 kΩ =24.53 kΩ

# Discussion

Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law?

Yes. Kirchhoff's Current Law tells us that the sum of currents going into a node equals the sum of currents coming out of that node. Using this, we find that I<sub>1</sub> = I<sub>2/3</sub> + I<sub>4</sub> + I<sub>5</sub>/I<sub>L</sub>. Plugging in our measured current values from Table 3, we get that 1.78mA = 1.88mA which is fairly close. The values of our measurements could be slightly off which may have caused the slight variation. 

Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law?



Discussion Question 3:

Discussion Question 4:

# Conclusion



