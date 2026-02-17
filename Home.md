# Laboratory Report for Lab 3 of BAE305 Spring 2026

# Lab 3 – For Good Measure: Basic Circuits

By: Evie Hamilton and Cami Morgan

Submitted February 16th, 2026

# Introduction

The goal of this lab is to compare known circuits equations to real world circuit examples to test each equation's validity. Evaluated equations were Kirchoff's Current Law, Kirchoff's Voltage Law, and Ohm's Law. We first soldered a series circuit on a solder protoboard. Then, we connected the circuit to a voltage source and measured the voltage drop across each resistor and measured the current in the circuit. Next, we built a parallel circuit on a regular breadboard. We once again measured the voltage drop across each resistor and the current in the circuit. Throughout the lab, we verified whether or not our measured values were in agreement with calculations for values from using the laws stated above (KCL and KVL). Finally, we removed one of the resistors and used the new circuit to measure the Thevenin Voltage, the Norton Current, and the equivalent resistance. We then compared these measured these values to values we calculated using Ohm's Law.

# Materials

A digital multimeter

A DC power supply

A soldering station

A small piece of solder

Solder protoboard

Multiple resistors: 1 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ

# Methods

Task: Learn soldering techniques by building simple soldered circuit

Assembly: We used the DMM to verify the resistor values. We first put together the circuit, then once we checked its validity, we took turns using the soldering each component to the breadboard. We wore the proper PPE and made sure to be cautious as to not burn ourselves or any other materials. Then, we set the DC Power Supply to 10VDC and connected it to the circuit. 

![IMG_1](https://github.com/user-attachments/assets/fec64da6-a210-4052-b2db-ad8acefc919a)

_Figure 1. Protoboard prior to soldering each component of the series circuit_

![IMG_2](https://github.com/user-attachments/assets/c5381902-4d1b-48f4-9cbb-fea6459e9180)

_Figure 2. Soldering the resistors to the solder protoboard_

Tests: Before soldering the circuit to the protoboard, we made sure the circuit was correct. After soldering, we used the DMM to measure the voltage drop across each resistor in the circuit after connecting it to the power supply.

Task: Verifying Kirchhoff's Current Law

Assembly: We used the DMM to verify the resistor values. Then, we used a regular prototyping breadboard to create the circuit depicted in the lab report after verifying each resistor's resistance values. We then connected the circuit to the power supply, with the voltage set to 12V.

![IMG_3](https://github.com/user-attachments/assets/a89e5bfd-0509-40b6-a1a1-2cc2e6af74fb)

_Figure 3. The parallel circuit on a regular prototyping breadboard_

![IMG_4](https://github.com/user-attachments/assets/6e12440c-72ae-44d5-aa67-650db905ffe1)

_Figure 4. Setting the voltage value to 12V_

![IMG_5](https://github.com/user-attachments/assets/df60afa1-f188-4e5b-8876-31d3dabba20d)

_Figure 5. Using the DMM to measure the current values across each resistor_ 

Tests: We measured and recorded the currents through all of the resistors in the circuit. We then compared it to the expected values gained from using Kirchoff's Current Law.

Task: Verifying Kirchhoff's Voltage Law

Assembly: We had the same setup as the previous task; the circuit was identical for this part of the lab. 

Tests: We measured and recorded the voltage values across each of the resistors in the circuit. Then, we calculated the expected voltage drop for each resistor using Ohm's law, and recorded those values also. We then compared the measured values and calculated values to determine if they were in agreement with Kirchoff's Voltage Law.

Task: Verify Thevenin and Norton Theorems 

Assembly: We once again had the same setup as the previous tasks, however this time we removed one of the resistors (the fifth resistor, R5). After measuring the voltage across R4, we then replaced the DCPS leads and replaced them with a wire joining R1 to R3 and R4. 

![IMG_6](https://github.com/user-attachments/assets/da92b149-afa5-4706-b28d-f86818750b62)

_Figure 6. Using the DMM to measure the equivalent resistance in the passive circuit_

Tests: We measured the voltage across R4, which allowed us to measure the Norton Current. Then, after disconnecting the circuit from the power supply, we measured the equivalent resistance in the now passive circuit. We then calculated values for Thevenin Voltage, the Norton Current, and the equivalent resistance to compare to the measured values we recorded. This allowed us to verify the validity of Thevenin and Norton Theorems. 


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

Our measured values and calculated values in Table 4 were pretty much the same. They are also in agreement with Kirchhoff's Voltage Law. Kirchhoff's Voltage Law states that the sum of all voltages in a closed loop circuit equal zero. Therefore, the voltage drops across the resistors should equal the voltage of the source, which is 12V. Looking at the circuit, we see that R<sub>1</sub> is in series with the rest of the resistors. For resistors in series, the voltage is split among the resistors. Using Ohm's law and the current from Table 3, we get that the voltage drop across R<sub>1</sub> = (1.78mA)(4.7kΩ) = 8.366V. This is fairly close to our measured voltage drop of 8.5 V. Also, resistors in parallel share the same voltage drop. To find the remaining voltage drop of the resistors in parallel, we can take the voltage source (12V) minus the voltage drop across R<sub>1</sub> (8.5V) which gives us 3.5V. This is the voltage we got across the remaining resistors in parallel. Checking KVL, we get that 12V = 8.5V + 3.5V, which is true. 

Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated? 

The equation for power is current*voltage. We can use the currents we measured from Table 3 and the voltages we measured from Table 4. The power delivered by the power supply is (1.78mA)(12V) = 21.36mW. The power dissipated by R<sub>1</sub> is (1.78mA)(8.5V) = 15.13mW. The power dissipated by R<sub>2/3</sub> is (0.17mA)(3.504V) = 0.595mW. The power dissipated by R<sub>4</sub> is (0.01mA)(3.506V) = 0.035mW. The power dissipated by R<sub>5</sub>/R<sub>L</sub> is (1.7mA)(3.505V) = 5.95mW. Adding up the power dissipated we get 21.7mW which is close to the 21.36mW delivered by the power supply. 

Discussion Question 4: Using circuit analysis, calculate R<sub>TH</sub>, I<sub>N</sub>, and V<sub>TH</sub>, and compare them with the measured values. Are the calculated values in agreement with the measured values?

<img width="1640" height="920" alt="image" src="https://github.com/user-attachments/assets/c6f3c4e4-f6d4-47e1-ade8-9146d9e5631d" />

_Figure 7. Using the DMM to measure the equivalent resistance in the passive circuit_

<img width="1616" height="765" alt="image" src="https://github.com/user-attachments/assets/fd118370-aee1-4f7c-9603-c6646077f359" />

_Figure 8. Using the DMM to measure the equivalent resistance in the passive circuit_

<img width="1592" height="348" alt="image" src="https://github.com/user-attachments/assets/43c6e0fe-efca-4971-8c6b-506e49598ef6" />

_Figure 9. Using the DMM to measure the equivalent resistance in the passive circuit_

Comparing these answers with the values we got in Table 5, we got the same V<sub>TH</sub> and I<sub>N</sub>, but I think we measured and calculated the wrong values of R<sub>TH</sub> in lab. 

# Conclusion

The most important take aways from this lab are how to do basic soldering, measuring elements in a circuit and applying Kirchhoff's Current Law and Kirchhoff's Voltage Law, and applying Thevenin, Norton, and superposition theorems. Although there were slight differences in our measurements compared to the theoretical values found in the laws and theorems, the differences were not that great, so we assumed that our measurements proved that all laws and theorems we tested to hold true. 


